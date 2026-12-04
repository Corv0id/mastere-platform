# Backend

Django REST API for the Mastère platform: authentication, role-based access control, candidate
profiles, applications, document review, eligibility & ranking, notifications, and the RAG
**knowledge assistant**.

## Stack

Python 3.11 · Django 5.2 · Django REST Framework · PostgreSQL 16 + pgvector · Redis ·
Channels/Daphne (WebSockets) · JWT · Pydantic DTOs · pytest · Poetry · Ollama (local LLMs)

## Apps (`src/apps/`)

| App | Purpose |
|---|---|
| `authentication` | Register, login (email / ID number / phone + OTP), token refresh, password reset, account activation |
| `authorization` | RBAC: roles, permissions, user-role assignment (`AUTH_*` tables are the source of truth) |
| `users` | User identity (`MST_USERS`) and provisioning |
| `candidate_profile` | Candidate profile, academic record (licence years, diplomas) |
| `masters` | Master's programs and their admission criteria |
| `applications` | Applications, eligibility checks and ranking |
| `eligibility`, `scoring` | Eligibility rules and score computation |
| `coordinator` | Coordinator review: approve a file or request a revision |
| `administrator`, `dashboard_stats` | Admin tools and statistics |
| `documents` | Document upload and review workflow (versions + audit trail; files stored by `storage_key`, never in the DB) |
| `notifications` | In-app and email notifications |
| `websocket_events` | Real-time notifications over WebSockets |
| `reference_data` | Reference lists (licence types, etc.) |
| `knowledge` | RAG assistant: PDF ingestion, retrieval, cited answer generation |

## API

All routes live under `/api/v1/`:

`auth/` · `users/` · `authorization/` · `candidates/` · `masters/` · `applications/` ·
`eligibility/` · `coordinator/` · `documents/` · `notifications/` · `reference-data/` ·
`knowledge/`

WebSocket: `/ws/notifications/` (authenticated with the JWT).

## Setup

```bash
poetry install --with dev --no-root
cp .env.example .env                 # fill in the values
docker compose up -d db redis        # PostgreSQL (pgvector) + Redis
poetry run python manage.py migrate
poetry run python manage.py seed_db  # demo data + local test accounts (printed at the end)
poetry run python manage.py runserver 127.0.0.1:8001
```

Other seed commands: `seed_reference_data`, `seed_masters_with_criteria`.

### Main environment variables

| Variable | Purpose |
|---|---|
| `SECRET_KEY`, `JWT_SECRET_KEY` | Django and JWT signing keys |
| `DATABASE_URL`, `POSTGRES_*` | Database connection |
| `REDIS_URL` | Channels layer |
| `FRONTEND_URL` | Used in emails (e.g. account-activation links) |
| `EMAIL_BACKEND`, `EMAIL_*` | Email delivery (defaults to the console backend in development) |
| `R2_*` | S3-compatible object storage for documents |
| `OLLAMA_BASE_URL` | Ollama server (default `http://localhost:11434`) |
| `KNOWLEDGE_EMBED_MODEL`, `KNOWLEDGE_EMBED_DIM` | Embedding model and dimension (default `qwen3-embedding:4b`, 1024) |
| `KNOWLEDGE_GEN_MODEL` | Generation model for the assistant |
| `KNOWLEDGE_PDF_DIR` | Folder of source PDFs for `ingest_pdfs` (default `data/pdfs`, relative to `backend/`) |
| `KNOWLEDGE_TOP_N`, `KNOWLEDGE_MIN_SCORE` | Number of passages retrieved and the similarity floor |

## Knowledge assistant (RAG)

Pipeline: PyMuPDF text extraction → Tesseract OCR fallback (ara+eng) for garbled or scanned
pages → chunking (~800 chars, overlap) → embeddings stored in a pgvector column → cosine
retrieval with a minimum score → a local LLM writes an answer with `[n]` citations that resolve to
the source file and page.

```bash
# Build the corpus (requires Ollama and Tesseract with the Arabic pack)
# PDFs are read from backend/data/pdfs by default (git-ignored); override with --pdf-dir or KNOWLEDGE_PDF_DIR
poetry run python manage.py ingest_pdfs [--pdf-dir <folder>] [--dry-run] [--force]

# Inspect retrieval only
poetry run python manage.py retrieve "documents requis"

# Full question → cited answer
poetry run python manage.py ask "Quels sont les documents requis ?" --verbose
```

HTTP: `POST /api/v1/knowledge/ask/` (authenticated)

```json
{ "query": "Quels sont les documents requis ?", "top_n": 5 }
```

The response has a `status` of `answered`, `answered_ungrounded` or `no_relevant_context`
(all HTTP 200), plus `answer`, `citations[]` and `context[]`. If Ollama is unreachable the
endpoint returns 503. Answers from a local model take several seconds.

## Tests

```bash
poetry run pytest -q
poetry run python manage.py check
```

## Notes

- Legacy `MST_*` tables are mapped with `managed = False`; Django migrations only manage the
  newer tables (`AUTH_*`, document workflow, knowledge).
- Binary files are never stored in PostgreSQL, only storage references.
- JWTs, OTPs and passwords are never logged.

## Known limitations

- OTP and password-reset tokens are kept in memory (not persistent).
- Retrieval similarity is computed in Python; switching to a native pgvector query with an ANN
  index is the next step for larger corpora.
- The knowledge app has no automated tests yet.

# Mastère Platform

A platform for managing applications to master's programs — candidates build their file and apply,
coordinators review and approve, admins follow rankings and broadcast notifications — with an
**AI assistant** that answers candidates' questions from the official admission PDFs, citing the
exact document and page for every claim.

## Demo

<!-- Demo video: on github.com, edit this file and drag the MP4 onto this line -->


https://github.com/user-attachments/assets/1d7d7dbc-e70a-4055-bbb2-40cedcfe244f



```
.
├── backend/    Django 5 + DRF API, PostgreSQL/pgvector, Redis, Channels (WebSockets)
└── frontend/   React 19 + TanStack Start/Router, Tailwind, shadcn/ui
```

## AI assistant (RAG)

`backend/src/apps/knowledge/`

1. **Ingest** – PDFs are extracted with PyMuPDF; pages whose Arabic text comes out garbled fall
   back to Tesseract OCR (ara+eng). Text is chunked (~800 chars, overlap) and embedded.
2. **Store** – embeddings (1024-d) live in a PostgreSQL `vector` column (pgvector).
3. **Retrieve** – the question is embedded the same way and the closest passages are selected by
   cosine similarity, with a minimum-score floor.
4. **Generate** – a local LLM (via Ollama) answers using only those passages, with `[n]` citations
   resolved back to file and page. If the documents don't contain the answer, it says so.

Endpoint: `POST /api/v1/knowledge/ask/` (authenticated). Everything runs locally — no cloud AI API.

## Running locally

Prerequisites: Python 3.11+, Poetry, Node 20+, Docker or Podman, [Ollama](https://ollama.com),
and Tesseract (with the Arabic language pack) for ingestion.

```bash
# 1. Database + Redis
cd backend
cp .env.example .env              # then edit the values
docker compose up -d db redis

# 2. Models for the assistant
ollama pull qwen3-embedding:4b
ollama pull <generation-model>    # set KNOWLEDGE_GEN_MODEL to match

# 3. Backend
poetry install --with dev --no-root
poetry run python manage.py migrate
poetry run python manage.py seed_db                       # demo data + test accounts
poetry run python manage.py ingest_pdfs --pdf-dir <pdfs>  # build the assistant's corpus
poetry run python manage.py runserver 127.0.0.1:8001

# 4. Frontend
cd ../frontend
npm install
VITE_API_URL=http://127.0.0.1:8001/api/v1 npm run dev
```

`seed_db` prints the demo accounts it creates. They are for local development only.

Try the assistant from the CLI:

```bash
poetry run python manage.py ask "Quels sont les documents requis pour la candidature ?"
```

## Tests

```bash
cd backend && poetry run pytest -q
```

See `backend/README.md` and `frontend/README.md` for module-level details.

## Authors

Built together by [Daycem](https://github.com/Daycem2003) and [Corv0id](https://github.com/Corv0id).

This repository combines the project's original backend and frontend repositories into one
public showcase; the full development history lives in those original repositories.

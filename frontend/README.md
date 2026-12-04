# Frontend

Web portal for the Mastère platform, with separate spaces for candidates, coordinators and
administrators, plus an AI assistant that answers questions from the official admission
documents.

## Stack

React 19 · TanStack Start & Router · TanStack Query · Tailwind CSS 4 · shadcn/ui (Radix) ·
React Hook Form + Zod · Vite · TypeScript

## Features

| Area | Routes |
|---|---|
| **Public** | Home (`/accueil`), masters catalogue (`/masters`, `/masters/$masterId`), login, profile creation (`/profil/creer`), account activation (`/activer-compte`) |
| **Candidate** | Dashboard, applications, profile, notifications (`/candidat/...`) |
| **Coordinator** | Applications list and detail, revision requests, masters, calls for applications, notifications (`/coordinateur/...`) |
| **Admin** | Candidates, ranking lists, statistics, broadcast notifications (`/admin/...`) |
| **AI assistant** | `/assistant`: ask in French or Arabic, get an answer with cited sources |

Real-time notifications arrive over a WebSocket once the user is logged in.

## Getting started

Requires Node.js 20+ and the backend running (see `../backend`).

```bash
npm install
VITE_API_URL=http://127.0.0.1:8001/api/v1 npm run dev
```

`VITE_API_URL` defaults to `http://localhost:8000/api/v1`. To avoid typing it every time, put it
in a `.env.local` file:

```dotenv
VITE_API_URL=http://127.0.0.1:8001/api/v1
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |

## Project structure

```
src/
├── routes/      File-based routes (TanStack Router); routeTree.gen.ts is generated
├── services/    API clients, one per backend module (auth, masters, applications, knowledge, …)
├── lib/         Auth and notification contexts, shared types, utilities
├── components/  UI components (shadcn/ui based)
└── hooks/       Shared React hooks
```

## Account flow

A new candidate creates their profile at `/profil/creer` (no password at this step). After a
coordinator approves the file, the candidate receives an activation link
(`/activer-compte?token=…`) to set their password, then logs in.

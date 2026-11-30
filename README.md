# CRM – Lead Management & Sales Distribution Platform

A full-stack, backend-authoritative CRM platform for bulk lead intake, intelligent sales distribution, executive work queues, real-time communication, and auditable lifecycle tracking.

---

## Architecture & Tech Stack

This repository is a decoupled full-stack monorepo with PostgreSQL as the single source of truth and Excel/CSV used strictly as an import/export transport format.

### Backend (`backend/`)
- **Runtime & Framework:** Node.js 20.x, Express.js, TypeScript
- **Database & ORM:** PostgreSQL, Prisma ORM (`prisma`, `@prisma/client`)
- **Cache, Sessions & Realtime:** Redis (`ioredis`), Socket.IO (`socket.io`, `@socket.io/redis-adapter`)
- **Validation & Security:** Zod, JWT + HTTP-only cookie auth (`jsonwebtoken`, `bcryptjs`, `cookie-parser`), `helmet`, `express-rate-limit`, `cors`
- **Import / Export:** `xlsx`, `exceljs`, `json-2-csv`, `multer`
- **Media Storage:** Cloudinary (`cloudinary`) for chat/attachment uploads

### Frontend (`frontend/`)
- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling & UI:** Tailwind CSS v4, Lucide React, Sonner, `@base-ui/react`
- **State & Data Fetching:** Redux Toolkit, TanStack React Query, Axios
- **Realtime & Offline:** `socket.io-client`, Serwist PWA (`@serwist/next`)

### Infrastructure & CI/CD
- **CI/CD:** GitHub Actions (`.github/workflows/ci-cd.yml`)
- **Hosting:** Render (`render.yaml` for backend) & Vercel (`frontend/` for frontend)
- **Containerization:** `docker-compose.prod.yml` & `reverse-proxy/`

---

## Core Features

- **Role-Based Access Control (RBAC):**
  - **Admin:** Superuser governance, user/role management, system-wide analytics, audit logs, and full lead inventory access.
  - **Team Leader:** Unassigned pool management, bulk Excel/CSV imports, lead distribution, reassignment, recall, and team performance reports.
  - **Sales Executive:** Isolated work queue restricted strictly to leads assigned to their own `userId`, with follow-up scheduling and interaction logging.
- **Staged Excel/CSV Import Pipeline:** Upload `.xlsx`, `.xls`, or `.csv` files with header mapping, row-level validation, backend duplicate detection, previewing, and atomic ingestion into the unassigned pool.
- **Transactional Lead Distribution:** Supports **Equal**, **Custom**, and **Manual** distribution modes, plus reassignment and recall—all executed inside atomic PostgreSQL transactions.
- **Immutable Audit & History:** Every lead receives a stable backend-generated identifier (`CRM-XXXXXX`), with append-only `LeadStatusHistory`, `LeadAssignment`, and `LeadActivity` timelines. Terminal states (`WON`, `SOLD`, `LOST`) are protected.
- **Real-time Notifications & Conversations:** Socket.IO powered notifications and team/lead conversations backed by Redis adapter and Cloudinary attachments.
- **Filtered Reporting & Export:** Server-side search, multi-criteria filtering, pagination, and filtered CSV/XLSX exports.

---

## Repository Structure

```text
CRM/
├── .github/workflows/   # CI/CD pipeline (Backend CI, Frontend CI, Render & Vercel CD)
├── backend/             # Express + TypeScript + Prisma + PostgreSQL + Redis API
│   ├── prisma/          # Prisma schema and database migrations
│   ├── src/
│   │   ├── config/      # Environment, DB, Redis, Socket.IO, and CORS config
│   │   ├── controllers/ # Thin HTTP request handlers
│   │   ├── middleware/  # Auth, RBAC, validation, rate limiting, error handling
│   │   ├── routes/      # REST API route definitions
│   │   ├── services/    # Authoritative business logic
│   │   └── validators/  # Zod schemas
│   └── tests/           # Backend unit & integration tests
├── frontend/            # Next.js App Router + Tailwind CSS + PWA client
│   ├── src/app/         # Pages, layouts, API proxy routes, and PWA service worker
│   └── tests/           # Frontend tests
├── reverse-proxy/       # Reverse proxy configuration
├── docs/                # Additional documentation
├── docker-compose.prod.yml
├── render.yaml          # Render backend deployment blueprint
├── PROJECT_REQ.md       # Software Requirements Specification (SRS)
└── AGENTS.md            # Engineering contract & coding standards
```

---

## Local Development Setup

### Prerequisites
- **Node.js** `20.x`
- **PostgreSQL** `16+`
- **Redis** `6+` (for session persistence, caching, and Socket.IO adapter)

### 1. Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env with your PostgreSQL, Redis, and JWT_SECRET values

npm install
npx prisma generate
npx prisma migrate deploy
npm run dev
```

The backend API runs on `http://localhost:5000` by default.

### 2. Frontend Setup

```bash
cd frontend
cp .env.local.example .env.local
# Edit .env.local if your backend URL or site URL differs

npm install
npm run dev
```

The frontend runs on `http://localhost:3000` by default.

---

## Verification & Scripts

### Backend (`backend/`)
- `npm run dev` — Start development server with `tsx watch`
- `npm run build` — Generate Prisma client, compile TypeScript, and resolve path aliases
- `npm test` — Run backend test suite (`tsx --test`)
- `npx tsc --noEmit` — Type-check without emitting build artifacts

### Frontend (`frontend/`)
- `npm run dev` — Start Next.js development server
- `npm run lint` — Run ESLint
- `npm run build` — Build production Next.js bundle (`next build --webpack`)
- `npm test` — Run frontend test suite (`npx tsx --test`)

---

## Environment Variables

### Backend (`backend/.env`)
See [`backend/.env.example`](backend/.env.example) for the local template, and [`backend/src/config/env.ts`](backend/src/config/env.ts) for all supported variables:
- **Server & Auth:** `PORT`, `NODE_ENV`, `CLIENT_URL`, `ALLOWED_ORIGINS`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`, `TOKEN_KEY`, `NEXT_PUBLIC_TOKEN_KEY`, `TRUST_PROXY_HOPS`
- **Database:** `DATABASE_URL` (pooled), `DIRECT_URL` (direct non-pooled for Prisma migrations)
- **Redis:** `REDIS_URL` (or `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`), `REDIS_DEFAULT_TTL`, `SESSION_TTL_SECONDS`
- **Admin Bootstrap:** `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
- **Media & Docs (Optional):** `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `CLOUDINARY_FOLDER`, `ENABLE_API_DOCS`

### Frontend (`frontend/.env.local`)
See [`frontend/.env.local.example`](frontend/.env.local.example):
- `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:5000/api` locally, or `/api` when using Vercel rewrites)
- `NEXT_PUBLIC_TOKEN_KEY` (must match backend `TOKEN_KEY`, default `CRM_Management`)
- `NEXT_PUBLIC_SITE_URL` (public frontend origin for SEO/canonical URLs)

---

## CI/CD & GitHub Secrets

The GitHub Actions workflow (`.github/workflows/ci-cd.yml`) runs **Backend CI**, **Frontend CI**, and **Deploy to Production** (on `main` pushes). Configure the following repository secrets in **GitHub → Settings → Secrets and variables → Actions**:

| Secret | Used By | Description |
| :--- | :--- | :--- |
| `POSTGRES_DB` | `backend-ci` | PostgreSQL database name for the CI service container |
| `DB_username` | `backend-ci` | PostgreSQL username for the CI service container |
| `DB_Password` | `backend-ci` | PostgreSQL password for the CI service container |
| `DIRECT_URL` | `backend-ci` | Direct PostgreSQL connection string used by Prisma migrations in CI |
| `RENDER_DEPLOY_HOOK` | `deploy` | Render deploy hook URL to trigger backend deployment |
| `VERCEL_TOKEN` | `deploy` | Vercel personal/team access token for CLI deployments |
| `VERCEL_ORG_ID` | `deploy` | Vercel organization/team ID |
| `VERCEL_PROJECT_ID` | `deploy` | Vercel project ID for the frontend |
| `BACKEND_URL` | `deploy` | Deployed backend base URL injected during `vercel build` |

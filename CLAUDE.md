# 3D Sauna Calculator — Workspace

This workspace bundles two independent Git repositories, symlinked in as sibling folders:

- `ui/`     → 3D Sauna Calculator WebUI (`3d-sauna-calculator-webui`, branch `polweb`)
- `server/` → 3D Sauna Calculator Server (`3d-sauna-calculator-server`, branch `main`)

They communicate over REST (and a websocket route) — `ui/` calls `server/backend`'s FastAPI
API. Each folder is its own git repo with its own remote; there is no shared root repo.

For folder-specific conventions (styling, state management, API/DB/security rules), see
[registry.md](registry.md) — it routes to the right rules based on which folder you're editing.

## Technology Stack

**ui/** (`3d-sauna-calculator-webui`)
- Next.js 15, React 19
- MobX / mobx-react-lite for state (stores in `src/stores`)
- react-three-fiber / drei / three.js for the 3D sauna builder scene
- next-intl for i18n, Sass + stylelint for styling
- TanStack Query + axios for server data fetching
- ESLint (`eslint.config.mjs`) — run `npm run lint` before committing

**server/** (`3d-sauna-calculator-server`)
- Microservices via Docker Compose: `backend` (FastAPI core API), `celery_worker` /
  `celery_beat` / `flower` (async jobs), `placing_service` (packing/placement docs),
  `blender-service` (3D rendering), `comfyui-service` (AI image generation),
  `databasus` (custom data service), `monitoring` (Prometheus + Grafana + node_exporter)
- `backend`: FastAPI, SQLAlchemy 2.0 (async, asyncpg) + Alembic migrations, PostgreSQL,
  Redis, Pydantic v2, PyJWT/passlib for auth, Google OAuth
- Route modules live in `backend/src/api/routes/`; DB models in `backend/src/models/db`;
  Pydantic schemas in `backend/src/models/schemas`

## Remotes and Branch Model

- The **primary remote for both repos is `backup`** (`git@github.com:molotok89/...`), not
  `origin`. `origin` (`github.com/CreaGeese/...`) still exists on both remotes — treat it
  as secondary/mirror unless told otherwise. Push, pull, and PR work against `backup`
  by default.
- `main` (server) and `polweb` (ui) are **immutable reference branches** — they exist to
  mark a known-good baseline and must never be committed to, merged into, or force-pushed
  directly. Don't branch tasks from them anymore (see below).
- `dev_veresk` is the current active base branch in both repos, created from the tip of
  each reference branch (`main` for server, `polweb` for ui). **All new development
  branches from now on are created from `dev_veresk`**, not from the reference branch.

## General Rules

- Treat `ui/` and `server/` as separate projects with separate history — never mix commits
  across them, and never assume a change in one repo auto-applies to the other.
- Match each repo's existing conventions (see registry.md) rather than introducing new
  patterns wholesale.
- Don't commit secrets. `backend/src/api/routes/client_secret.json` and any `.env` files
  are already present in the tree — never print their contents into commits, logs, or PRs.
- Run the relevant lint/build check for whichever folder you touched before considering a
  task done (`npm run lint` / `npm run build` in `ui/`; the backend has no configured lint
  command yet — ask before adding one).

## Git Workflow

- **Always create a new branch for each task**, in whichever repo(s) the task touches.
  Never commit directly to `main` (server), `polweb` (ui), or `dev_veresk` itself — those
  are all reference/base branches, not places to do work.
- Branch from the current tip of **`dev_veresk`** (not `main`/`polweb`), and name the
  branch for the task (e.g. `feat/...`, `fix/...`).
- If a task spans both `ui/` and `server/`, create a task branch off `dev_veresk` in
  **each** affected repo independently — they don't share a branch namespace or a single
  PR. See the Orchestrator-Workers section in [registry.md](registry.md) for how to split
  and execute that kind of cross-folder task.
- Keep commits scoped to the repo they're made in; open a separate PR per repo, targeting
  `dev_veresk` (not the reference branch), against the `backup` remote.

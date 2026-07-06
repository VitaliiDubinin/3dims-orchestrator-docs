# Registry

This file routes work to the right instruction set based on which folder is being edited,
and defines how to decompose tasks that span both folders. See [CLAUDE.md](CLAUDE.md) for
workspace-wide rules, stack, and git workflow.

## Routing Pattern

Trigger on the path of the file(s) being read or edited — not on keywords in the request.
If a task touches both path groups, do NOT pick one instruction set: use the
Orchestrator-Workers pattern below instead.

### Trigger: `ui/**`

Applies whenever the active file is under `ui/`.

Instruction set — **UI (design, components)**:
- Follow existing store patterns in `ui/src/stores` (MobX). New state belongs in the store
  matching its domain (interface/builder/option/scene-settings) — don't introduce a new
  global store for something one component owns.
- New interactive builder controls go through `RenderComponent` + `OptionTemplates` rather
  than one-off bespoke inputs, so they stay consistent with the rest of the builder UI.
- New 3D scene objects follow the existing `Element` + per-type class convention (Wall,
  Bench, Stove, Ceiling, Door, ...) under the 3D rendering layer — don't hand-roll a
  separate rendering path.
- Styling: Sass, checked by `.stylelintrc.json`. Match existing component-scoped style
  conventions; don't introduce a second styling system (e.g. CSS-in-JS, Tailwind).
- User-facing strings go through `next-intl` (`src/i18n`, `localization/`) — no hardcoded
  copy in components.
- Server calls go through the existing service layer (organized by domain) using axios /
  TanStack Query — don't call `fetch` directly from components.
- Before finishing: run `npm run lint` (and `npm run build` for anything touching routing,
  server components, or config) from `ui/`.

### Trigger: `server/**`

Applies whenever the active file is under `server/` (any microservice: `backend`,
`celery`, `placing_service`, `blender_service`, `comfyui_service`, `databasus`,
`monitoring`).

Instruction set — **API, database, security**:
- New endpoints go in `server/backend/src/api/routes/`, wired via
  `server/backend/src/api/endpoints.py`; request/response validation via Pydantic schemas
  in `src/models/schemas`, not ad-hoc dict handling.
- Schema changes to persisted data require a new Alembic migration
  (`server/backend/makemigrations` / `alembic`) — never hand-edit existing migration files
  or the DB schema out-of-band.
- All DB access goes through SQLAlchemy's async session (`asyncpg`); no raw synchronous
  DB calls, no bypassing `src/repository`.
- Auth/permissions: reuse `src/api/dependencies/auth.py`, `permission.py`, and
  `rate_limit.py` for any new route rather than reimplementing checks per-route. Any
  route touching tenant-scoped data must go through the existing tenant dependency
  (`dependencies/tenant.py`) to preserve multi-tenant isolation.
- Never log, print, or commit contents of `.env` files or
  `src/api/routes/client_secret.json` (Google OAuth secret). Treat any new credential the
  same way — env var + `.env.example` placeholder, never a literal in code.
- Long-running or heavy work (rendering, placement generation, image generation) belongs
  in a Celery task or the relevant microservice (`blender_service`, `placing_service`,
  `comfyui_service`) — don't do it inline in a request handler.
- Cross-service calls go through each service's existing client/connector layer
  (`src/connectors`) rather than constructing ad-hoc HTTP calls inline.

## Orchestrator-Workers Pattern

Use this when a task is genuinely cross-cutting — e.g. "add a feature to both the UI and
the backend" (new field, new endpoint + corresponding form, new 3D element + its
placement rule, etc.).

### Orchestrator responsibilities
1. Read the request and split it into a **ui worker task** and a **server worker task**,
   each independently completable and independently testable. Write down the API contract
   between them first (request/response shape, field names, types) so both workers build
   against the same agreement without needing to coordinate mid-task.
2. Identify sequencing constraints. Default assumption: the server contract (schema +
   endpoint shape) should be decided before the UI work starts consuming it, but
   implementation of both can proceed in parallel once the contract is fixed — the UI
   worker can build against a stubbed/mocked response shape.
3. Dispatch each worker task with only the context it needs: the relevant Routing Pattern
   section above, the agreed contract, and the specific task slice. Workers should not
   need the other folder's internals to do their job.
4. Each worker follows CLAUDE.md's git workflow independently: its own new branch off the
   tip of `dev_veresk`, scoped to its own repo (`ui/` worker branches in the
   `3d-sauna-calculator-webui` repo, `server/` worker branches in the
   `3d-sauna-calculator-server` repo) — never off `main`/`polweb` directly.
5. After both workers finish, the orchestrator verifies the contract was honored on both
   sides (field names/types match, error cases handled) before considering the task done.
   Two green individual results with a mismatched contract is not a finished task.

### Worker responsibilities
- Follow only the Routing Pattern instructions for your own folder.
- Don't reach into the other folder's repo or make assumptions about its internals beyond
  the agreed contract.
- Flag back to the orchestrator if the contract turns out to be unworkable (e.g. a field
  can't be sourced cleanly) rather than silently improvising a divergent shape.

### Example split: "add a `notes` field to a sauna project, editable in the builder UI"
- **Contract**: `Project` schema gains `notes: str | None`; `PATCH /projects/{id}` accepts
  and returns it.
- **server worker**: add column via Alembic migration, update `Project` DB model + Pydantic
  schema, update the route in `src/api/routes/project.py`.
- **ui worker**: add `notes` to the relevant store, add a form field wired through
  `RenderComponent`/`OptionTemplates`, wire the save call through the existing project
  service.
- **orchestrator verify**: confirm the field name/type the UI sends matches exactly what
  the server migration + schema expect.

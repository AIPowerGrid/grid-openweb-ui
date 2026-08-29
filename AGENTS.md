# DOX framework

- DOX is a hierarchy of AGENTS.md files that carry the durable contracts for this repo.
- Agents must follow the DOX chain on every edit.

## Core Contract

- AGENTS.md files are binding work contracts for their subtrees.
- Any work product must stay understandable from the nearest AGENTS.md plus every parent above it.

## Read Before Editing

1. Read this root AGENTS.md.
2. Identify every path you expect to touch.
3. Walk from repo root to each target, reading every AGENTS.md on the way.
4. The nearest AGENTS.md is the local contract; parents hold repo-wide rules.
5. If docs conflict, the closer doc controls local detail, but no child may weaken DOX.

Do not rely on memory — re-read the applicable chain in-session before editing.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done. Update the closest
owning AGENTS.md when a change affects: purpose/scope/ownership; durable structure,
contracts, or workflows; inputs/outputs/permissions/side-effects; or the Child DOX Index.
Remove stale text immediately. Refresh affected parent and child indexes.

## Style

Concise, current, operational. Stable contracts, not diary entries. Broad rules in parents,
concrete detail in children. Delete stale notes instead of explaining history.

---

# grid-chat-new — the AIPG chat front end (Open WebUI fork)

## Purpose

The user-facing chat app for AI Power Grid (`aipg.chat`). A fork of **Open WebUI**
(SvelteKit web + FastAPI backend, currently upstream v0.6.31) carrying AIPG-specific
additions: Grid model integration, web3 wallet / guest / Discord login, and AIPG branding.
It reaches the AI Power Grid coordinator (`api.aipowergrid.io`) through the current
OpenAI-compatible `/v1` model and chat-completions endpoints. The retired Horde-style async
API must not be reintroduced.

## Ownership

- **`backend/`** — FastAPI server (`open_webui` package). Owned in its own AGENTS.md.
- **`src/`** — SvelteKit frontend. Owned in its own AGENTS.md.
- **Config / deploy** — `Dockerfile`, `docker-compose*.yaml`, `kubernetes/`, `run-compose.sh`,
  `start.sh`, `.env.example`. Standard Open WebUI deploy surface.
- **Upstream-only (do not document or refactor as ours):** `static/`, `cypress/`, `test/`,
  `scripts/`, `docs/`, `styles/`, and the vast majority of `backend/`+`src/` — these are
  vanilla Open WebUI. Treat them as a vendored upstream.

## Local Contracts

- **Inherit org engineering standards:** `/Users/j/fix-axios-vuln/aipg-documentation/engineering-standards/`
  (core + git + the matching language file — `python.md` for backend, `typescript.md` for web).
- **Fork discipline:** this tracks upstream Open WebUI (`upstream/main` merges land regularly).
  Keep AIPG changes small, isolated, and additive so upstream syncs stay clean. Prefer new
  files (e.g. `routers/grid_models.py`) and new `PersistentConfig` keys over editing upstream
  logic in place. Do not reformat or restructure upstream files.
- **AIPG surface area** (the only parts we own and must keep documented):
  - `backend/open_webui/routers/grid_models.py` — Grid model + chat integration over `/v1`.
  - `backend/open_webui/routers/auths.py` — web3 (SIWE) login, guest sessions (upstream file,
    AIPG-added endpoints).
  - `backend/open_webui/utils/oauth.py` + `config.py` — Discord provider, AIPG OAuth config.
  - `src/routes/auth/+page.svelte`, `src/lib/apis/auths/` — login UI + client for the above.
  - `src/lib/components/branding/` — AIPG badge / branding.
- **Identity:** the grid coordinator lives at `https://api.aipowergrid.io` (see `GRID_BASE_URL`
  in `grid_models.py`); this app authenticates the human user, not grid workers.

## Work Guidance

- Adding an AIPG feature → keep it in a new file or behind a new `PersistentConfig`; wire it
  into `main.py`'s router includes; mirror the client call under `src/lib/apis/`.
- Never share the `admin@localhost` account or default admin creds across deployments
  (prior RCE incident via shared admin + functions). Set `WEBUI_AUTH` correctly for
  multi-user deployments.
- Secrets (OAuth client secrets, Grid keys) come from env / `PersistentConfig`, never hardcoded.

## Verification

- Frontend: `npm run check` (svelte-check) and `npm run lint`.
- Backend: `pylint backend/` (lint); `npm run format:backend` (black).
- Build: `npm run build` then run via `start.sh` / `docker-compose.yaml`.

## Child DOX Index

- [backend/AGENTS.md](backend/AGENTS.md) — FastAPI server (`open_webui` package).
- [src/AGENTS.md](src/AGENTS.md) — SvelteKit frontend.

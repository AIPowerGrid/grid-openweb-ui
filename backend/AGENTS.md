# backend — Open WebUI FastAPI server

## Purpose

The chat app's server: REST + Socket.IO API, model/connection routing, RAG, auth, and
persistence. Almost entirely upstream Open WebUI; the AIPG additions are Grid model
integration and the alternative login methods.

## Ownership

- `open_webui/main.py` — FastAPI app + router includes + Socket.IO mount. Edit only to wire
  in AIPG routers (e.g. `grid_models`) and AIPG startup hooks.
- `open_webui/routers/` — HTTP endpoints. Owned in its own AGENTS.md (it holds the AIPG router).
- `open_webui/config.py` — `PersistentConfig` definitions (DB-backed settings) + env reads.
  AIPG keys live here: Discord OAuth, web3/guest toggles. Add new AIPG config here.
- `open_webui/utils/` — cross-cutting helpers. AIPG-touched: `oauth.py` (Discord provider),
  `auth.py` (JWT/session). Rest is upstream.
- `open_webui/models/` — Peewee/SQLAlchemy table models + DAOs (upstream).
- `open_webui/retrieval/` — RAG: loaders, vector stores, web search (upstream).
- `open_webui/socket/` — Socket.IO event handlers (upstream).
- `open_webui/internal/`, `open_webui/migrations/`, `alembic.ini` — DB engine + migrations
  (upstream). `data/` is the runtime data dir (sqlite, uploads) — not source.

## Local Contracts

- **Upstream-faithful:** treat everything except the AIPG surface (below) as vendored. Do not
  refactor, rename, or reformat upstream modules; that breaks `upstream/main` merges.
- **AIPG surface in this tree:**
  - `routers/grid_models.py`, `routers/images.py` — Grid text/image integration; see routers/AGENTS.md.
  - `routers/auths.py` — AIPG-added endpoints `POST /web3/nonce`, `POST /web3/verify`
    (SIWE wallet login; server-issued single-use nonces with TTL), `POST /guest`
    (anonymous session, per-IP rate limited). The rest of the file is upstream.
  - `config.py` / `utils/oauth.py` — Discord OAuth (Discord is not OIDC; custom userinfo
    mapping) and web3/guest config flags.
- **Settings:** persistent, user-visible settings → `PersistentConfig`; pure deploy/secret
  values → plain `os.environ` read. Follow the existing pattern in `config.py`.
- **Auth:** wallet identity maps to a stable `oauth_sub` (`web3@<address>`); guest accounts
  are real but flagged users. Do not weaken nonce single-use / TTL or the guest IP throttle.

## Work Guidance

- New AIPG router → add the module under `routers/`, include it in `main.py`, add a matching
  client under `src/lib/apis/`.
- New AIPG setting → add a `PersistentConfig` (or env read) in `config.py`; do not scatter
  `os.environ` calls into routers.

## Verification

- `pylint backend/`; format with `black` (`npm run format:backend`).
- App boots via `backend/start.sh` (or `dev.sh` for reload); confirm AIPG routers load.

## Child DOX Index

- [open_webui/routers/AGENTS.md](open_webui/routers/AGENTS.md) — HTTP endpoints (incl. the AIPG Grid router).

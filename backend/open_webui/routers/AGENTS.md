# routers — HTTP endpoints

## Purpose

The server's REST surface. One module per domain. Mostly upstream Open WebUI; this is where
the AIPG Grid model router lives and where AIPG login endpoints were added to `auths.py`.

## Ownership

- **`grid_models.py` — AIPG-owned.** Dynamic model loading + chat from the AI Power Grid API
  via the grid's Horde-style async v2 API (`GRID_BASE_URL = https://api.aipowergrid.io`,
  `/api/v2/status/models`, `/api/v2/workers`, `/api/v2/generate/text/async` + `.../status`).
  Endpoints exposed by this router:
  `GET /api/v1/models/grid`, `GET /api/v1/models/grid/refresh`,
  `GET /api/v1/models/grid/workers`, `POST /api/v1/chat/completions/grid`.
  Strips the provider namespace prefix for display and converts `<think>`-style reasoning
  tags to Open WebUI `<details>` blocks for non-streaming responses.
- **`images.py` — upstream file, AIPG image generation.** AIPG-added `generate_images_grid`
  helper routes image generation through the grid's Horde-style v2 API (`api.aipowergrid.io`,
  `AIPG_API_KEY` env, optional `AIPG_IMAGE_*_ENDPOINT` overrides, AIPG style presets). The
  upstream config/model/style endpoints around it stay vanilla.
- **`auths.py` — upstream file, AIPG endpoints.** AIPG-added: web3 SIWE login
  (`/web3/nonce`, `/web3/verify`) and guest sessions (`/guest`). Everything else
  (signin/signup/ldap/oauth/admin/api_key) is upstream.
- **Upstream (do not refactor):** `openai.py`, `ollama.py`, `chats.py`, `models.py`,
  `files.py`, `audio.py`, `retrieval.py`, `knowledge.py`, `tools.py`,
  `functions.py`, `pipelines.py`, `users.py`, `groups.py`, `channels.py`, `folders.py`,
  `notes.py`, `memories.py`, `prompts.py`, `evaluations.py`, `tasks.py`, `configs.py`,
  `scim.py`, `utils.py`.

## Local Contracts

- AIPG Grid calls live in `grid_models.py` (text) and `images.py` (image); do not scatter
  `api.aipowergrid.io` calls into other routers. Each file hardcodes its own `GRID_BASE_URL`.
- Every router is included from `backend/open_webui/main.py`; new AIPG routers must be
  added to that include list and guarded by config where appropriate.
- Keep upstream routers byte-faithful so `upstream/main` merges stay clean.

## Work Guidance

—

## Verification

- `pylint backend/`; smoke the AIPG endpoints against a live grid (`/api/v1/models/grid`).

## Child DOX Index

- None — leaf.

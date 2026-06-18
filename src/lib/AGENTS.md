# lib — frontend shared code

## Purpose

Reusable frontend building blocks: API clients, Svelte components, stores, i18n, and utils.
Mostly upstream Open WebUI; AIPG owns the auth client and branding component.

## Ownership

- `apis/` — typed clients, one folder per backend domain (`auths`, `chats`, `openai`,
  `models`, `images`, `retrieval`, `streaming`, ...). **AIPG-touched:** `apis/auths/` adds
  web3 nonce/verify + guest signin calls. Add AIPG Grid calls here mirroring `grid_models.py`.
- `components/` — Svelte UI. **AIPG-owned:** `components/branding/` (AIPG badge). The rest
  (`admin/`, `chat/`, `workspace/`, `common/`, `layout/`, `icons/`, ...) is upstream; some
  upstream files (e.g. `chat/Navbar.svelte`) carry small AIPG edits for guest mode.
- `stores/`, `utils/`, `types/`, `i18n/`, `constants.ts`, `pyodide/`, `workers/` — upstream
  app state, helpers, translations, in-browser Python/worker glue.

## Local Contracts

- Backend access goes through `apis/<domain>/` only — no ad-hoc `fetch` to the API in
  components. Mirror new AIPG endpoints with a client function here.
- Keep AIPG changes additive and isolated; do not reformat upstream component files beyond
  the minimal edit needed.

## Work Guidance

—

## Verification

- `npm run check`; `npm run lint`.

## Child DOX Index

- None — leaf.

# src — SvelteKit frontend

## Purpose

The chat web app (Svelte 4 + SvelteKit, Tailwind, Vite). Compiles to a static bundle served
by the backend. Almost entirely upstream Open WebUI; AIPG owns the login screen, the auth
API client, and branding.

## Ownership

- `routes/` — SvelteKit pages. `routes/auth/+page.svelte` is AIPG-customized (web3 wallet +
  guest + social login buttons up front). `routes/(app)/` and the rest are upstream.
- `lib/` — components, API clients, stores, utils. Owned in its own AGENTS.md.
- `app.html`, `app.css`, `tailwind.css`, `app.d.ts` — app shell (upstream).

## Local Contracts

- **Upstream-faithful:** treat `routes/(app)/`, `routes/s/`, `routes/watch/`, and most of
  `lib/` as vendored upstream. Do not reformat or restructure; it breaks merges.
- **AIPG surface:** `routes/auth/+page.svelte`, `lib/apis/auths/` (web3 nonce/verify, guest
  signin calls), `lib/components/branding/`. Keep AIPG UI additive and isolated.
- Every backend endpoint is reached through a typed client under `lib/apis/<domain>/`; add
  AIPG client calls there, mirroring the backend router.

## Work Guidance

—

## Verification

- `npm run check` (svelte-check) and `npm run lint`; `npm run build` for the production bundle.

## Child DOX Index

- [lib/AGENTS.md](lib/AGENTS.md) — components, API clients, stores, utils.

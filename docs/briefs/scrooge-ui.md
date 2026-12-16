# Brief: ScroogeCorp UI on its own (scrooge-financing)

> Status: APPROVED 2026-12-16. Copied from baiganio-platform `plans/scrooge-ui/brief-scrooge-financing.md`. Do not edit it here.
> To change it, open an issue in `BaiGanio/baiganio-platform` (template "Change request").
> Master plan: baiganio-platform `plans/scrooge-ui/README.md` (private).
> This brief has all you need. You do not need the platform repo.

## Goal

The published site `https://baiganio.github.io/scrooge-financing/` works: the person signs in with the BaiGanio Account,
and the UI calls `https://api.baiganio.io`. This brief replaces `DECOUPLING-PLAN.md`.

## Facts

| Item | Value |
|---|---|
| API address | `VITE_API_BASE_URL`. GitHub Actions build: `https://api.baiganio.io`. Empty in dev and tests (relative `/api`, Vite proxy to `http://localhost:62010`). |
| Issuer | `https://auth.baiganio.io/realms/baiganio` (dev: `http://localhost:8080/realms/baiganio-dev`) |
| Client | `scrooge-web`, public, code flow + PKCE `S256`. No secret. |
| Redirect | `https://baiganio.github.io/scrooge-financing/`, dev `http://localhost:5173/scrooge-financing/` |
| Roles | `resource_access.bgapi-api.roles` in the access token. Read: `admin`, `user`, `viewer`. Write (upload, approve, reject, resolve): `admin`, `user`. |
| CORS | Already allowed by BGAPI. No work. |

## Work

1. `src/lib/api.ts`: `const API_ROOT = import.meta.env.VITE_API_BASE_URL ?? ""`. Put it in front of **every** path, also `resolveIntake`.
   Type it in `src/vite-env.d.ts`.
2. `.github/workflows/deploy.yml`: set `VITE_API_BASE_URL: https://api.baiganio.io` for the build step.
3. Login with an OIDC library (PKCE). Tokens in memory only, not `localStorage` or `sessionStorage`.
   Send `Authorization: Bearer <access token>` on every API call. Renew before it runs out.
4. Not signed in → a "Sign in" screen. Signed in with no `bgapi-api` role → "No access. Ask the owner for access." and "Sign out".
   Signed in with `viewer` only → hide upload, approve, reject and "Ask Aperio".
5. Header: the person's name and "Sign out".
6. `DECOUPLING-PLAN.md`: replace its text with one line that points to `docs/briefs/scrooge-ui.md`.
7. Tests: today's tests keep passing with `VITE_API_BASE_URL` empty. New tests: the header is sent; the 3 screens.

## Rules

- Never take a password. Never call the Keycloak admin API.
- No token in browser storage.
- `.env.local` stays in `.gitignore`. No secret in this repo (public repo).

## Works when

1. `npm test` passes.
2. On the live site: sign in → the list loads from `https://api.baiganio.io`.
3. A new account with no role → "No access".
4. Reload the page → still signed in (Keycloak session), no token in storage.

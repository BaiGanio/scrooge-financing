# scrooge-financing

The ScroogeCorp UI: a Svelte 4 + Vite single-page app, published to GitHub Pages at
`https://baiganio.github.io/scrooge-financing/`. It calls BGAPI (`https://api.baiganio.io`).
Public repo: never commit a secret.

## Rules

- **Platform contract.** This repo is part of the BaiGanio platform (BGAPI, Keycloak,
  the websites). `docs/briefs/<plan>.md` (one file per platform plan, e.g.
  `docs/briefs/scrooge-ui.md`) holds a contract other repos depend on: endpoints,
  data shapes, roles, client IDs, URLs, CORS origins. It is a copy of the platform
  plan (baiganio-platform, private). Never edit a brief to fit your change.
  If a change would alter or break the contract, or the code already differs from
  it, stop and open a GitHub issue in `BaiGanio/baiganio-platform` with the
  "Change request" template:
  `gh issue create -R BaiGanio/baiganio-platform --template "Change request"`.
  Do not write change-request files in this repo. The brief here changes only after
  the platform plan changes. Platform work still to build is listed in `A2D.md`.
- Test: `npm test`. Keep today's tests passing.

# JazzHQ Updates — standalone event resource pilot

Private review package for the Chennai 12–13 & 19–20 December 2026 edition. No production navigation, trackers, certification badges, authentication, database, or deployment configuration is included.

## Run Next.js
Use Node 22+.

```sh
npm install
npm run typecheck
npm test
npm run dev
npm run build
```

Static output is `out/`. For a GitHub Pages subpath, set `NEXT_PUBLIC_BASE_PATH=/your-repo-name` before building. No deployment workflow is included. Do not publish until approved. Robots metadata is not access control.

## Design reference
Read-only repository: https://github.com/Sasisampath/Buyer-Guidehttp.github.io

Original logo, cream 30px grid, neutral strokes, 12px cards, compact header, violet hover accent and Inter typography. Inter uses a local font with a system fallback; no remote font calls are made.

## Reuse
Append editions to `src/data/editions.json` instead of overwriting old ones. Send dated edition paths, e.g. `/editions/chennai-2026-12-12/`, in DMs. Set communityUrl and instagramUrl to approved HTTPS URLs; until then both actions remain disabled. Statuses are verified snapshots, not live availability.

## QA
Original review preview passed Chromium checks at 320, 390, 768 and 1440 pixels, and five data tests passed. Full Next.js build and full-app type check were blocked by unavailable npm dependencies. Actual Instagram webview has not been tested. Recheck event listings before publishing.

# TrackWise

[![CI](https://github.com/peyoquintero/TrackWise/actions/workflows/ci.yml/badge.svg)](https://github.com/peyoquintero/TrackWise/actions/workflows/ci.yml)
![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178c6)
![React 19](https://img.shields.io/badge/React-19-61dafb)

**See where Central Florida residents face food-access gaps, what kind of gap each census tract has, and how confident the analysis is.**

[Specification](SPECIFICATION.md) · [Data pipeline](docs/DATA_PIPELINE.md)

<!-- Add a live demo link and a screenshot here, for example:
![TrackWise dashboard](docs/screenshots/dashboard.png) -->

## Why this exists

Food-assistance organizations have to decide where to send limited resources. Public
Census and USDA data can help answer that, but it is spread across several datasets
and hard to read. TrackWise combines them for 490 census tracts in Orange, Osceola,
Seminole and Lake counties and turns them into:

- a **red-scale map** of food-access gaps,
- **ranked lists** of tracts,
- a **gap type** for every tract, assigned by five ordered rules,
- a **confidence level** so users know how much to trust each result,
- **recommended actions** for food-assistance organizations,
- an **assistant** that answers questions using computed statistics.

## Highlights

- **Classification is a pure function.** `classifyTractGaps` applies the ordered rules and is unit-tested without a browser.
- **Headline figures are computed, not typed in.** `server/stats.ts` derives them from the loaded dataset.
- **Read-only data API.**
- **Production hygiene.** Strict TypeScript, Biome, Vitest, CI, Dependabot, Helmet, rate limiting and a non-root Docker image with a health check.

## Tech stack

| Area | Tools |
| --- | --- |
| Front end | React 19, TypeScript, Vite, Google Maps, Leaflet |
| Back end | Node 22, Express |
| Data | US Census Bureau American Community Survey, USDA SRAM, 2020 TIGER/Line tract boundaries |
| AI | Gemini, with a built-in analytical fallback |
| Quality | Vitest, Testing Library, Biome, GitHub Actions, Dependabot |

## Quick start

Requires Node 22+.

```bash
npm install
cp .env.example .env     # optional: add GEMINI_API_KEY and VITE_GOOGLE_MAPS_API_KEY
npm run dev              # http://localhost:3000 (Express API + Vite middleware)
```

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Dev server with HMR |
| `npm run lint` / `npm run format` | Biome lint + format check / auto-fix |
| `npm run typecheck` | `tsc --noEmit` (strict + `noUncheckedIndexedAccess`) |
| `npm run verify` | Everything CI runs: lint, typecheck, tests, build |
| `npm test` | Vitest: classification engine, API, dataset consistency, React components (jsdom) |
| `npm run build` | Production client bundle to `dist/` |
| `npm start` | Serve `dist/` + API in production mode (build first) |
| `npm run generate:assets` | Regenerate church/school JSON in `public/data` |

## Docker

```bash
docker build -t trackwise .
docker run -p 3000:3000 -e GEMINI_API_KEY=... trackwise
```

The image runs as a non-root user and exposes a health check on `/api/health`.

## Layout

```
server/        Express API (app.ts is testable; index.ts boots dev/prod; stats.ts computes every headline number)
src/
  components/  Views. dashboard/ holds the story page: useDashboardModel (state + derived data)
               and one component per section (Section1-4, RulesFooter)
  lib/         Pure helpers: countyStats (spec table), routeUtils (distance, depots), quotaGuard, a11y
  services/    foodGapEngine.ts: the classification rules, scenario model and CSV schema validation
tests/         Vitest suites (server, engine, route utils, components)
docs/          Data pipeline notes (the specification lives in SPECIFICATION.md)
public/data/   Datasets served to the client and the API (also holds a downloadable copy of the spec)
public/assets/brand/  Logos and social image
```

## API

Read-only. `GET /api/health`, `/api/db/{tracts,snap-retailers,churches,schools,summary}`
(`?county=Orange|Osceola|Seminole|Lake|All` on tracts and retailers), and `POST /api/chat`
(`{ "message": string }`, max 500 chars, 20 requests/min/IP).

## Design notes

- **Classification is a pure function.** `classifyTractGaps` applies the five ordered rules from the specification, so every gap type is unit-tested without a browser.
- **The assistant never makes up numbers.** `server/stats.ts` computes totals from the loaded dataset; the Gemini prompt and the offline fallback both quote those values.
- **The API is read-only on purpose.** Writes are blocked at the route level and in `firestore.rules`.
- **Firebase web config is public by design.** Access is controlled by the Firestore rules, not by hiding the config.

## Configuration

See [.env.example](.env.example). Notes:

- `GEMINI_API_KEY` is server-only. Without it the assistant answers from a built-in analytics fallback.
- In production, cross-origin API access is off unless `CORS_ALLOWED_ORIGINS` lists origins.
- `VITE_*` variables are embedded in the browser bundle: restrict the Maps key by HTTP referrer.

## Security headers

Helmet is enabled. In production a Content-Security-Policy is sent in **report-only** mode
(`CSP_MODE=off|report-only|enforce`). Review browser-console violation reports on a deployed build, then switch to `enforce`.

## Known issues

- The tract-level dataset cannot be regenerated from `raw_data/` yet: see [docs/DATA_PIPELINE.md](docs/DATA_PIPELINE.md).
- The what-if scenario model does not reproduce the baseline at 0%/0% adjustment (flags 3 extra tracts);
  tracked by an `it.fails` test in `tests/foodGapEngine.test.ts`.

- Lint/format uses Biome rather than ESLint because `typescript-eslint` does not yet support TypeScript 7.

A pre-commit hook (simple-git-hooks) runs lint and typecheck after `npm install`. Dependabot opens weekly update PRs.

## Contributors

- [Pedro Quintero](https://github.com/peyoquintero)
- [Fabian Rico](https://github.com/ricovar96)

# Let's Help RS

REST API to register and find donation collection points for the 2024 floods in Rio Grande do Sul, Brazil.

## About

During the May 2024 floods in Rio Grande do Sul, people needed to know where to drop off donations. This NestJS back-end stores collection points (description + coordinates) in PostgreSQL and lets clients list them, optionally near a given location, plus helper endpoints to list Brazilian states and cities. There is no front-end in this repository.

## Status

**Functional but incomplete.** Creating, listing (with location filter) and fetching collection points works, and `npm run build` plus the test suite (2 tests) pass. However, there is no way to update or delete a point, and the `reviews` field exists in the schema with no endpoint to use it. Last activity: May 2024.

Implemented ✅
- `POST /collect-points` – register a collection point (`src/modules/collect-point/infra/controllers/collect-point.controller.ts`)
- `GET /collect-points` – list points, optionally filtered by latitude/longitude within a radius
- `GET /collect-points/:id` – get a single point
- `GET /location/states` and `GET /location/cities/:stateId` – Brazilian states and cities (`src/modules/location`)
- Swagger docs at `/doc`, request throttling, validation with class-validator
- Prisma schema + migrations (`prisma/`), docker-compose for app + Postgres, CI running build and tests (`.github/workflows/main.yaml`)

Missing / partial 🚧
- No update or delete endpoints for collection points
- `reviews` counter is stored but never changed by any endpoint
- No authentication/moderation for who can register points
- Test coverage is minimal (one spec file under vitest)

## Tech stack

Node.js, NestJS 10, TypeScript, Prisma 5, PostgreSQL, Swagger, Vitest.

## Getting started

Prerequisites: Node.js 18+, npm (or pnpm, a `pnpm-lock.yaml` is included), and PostgreSQL (or Docker with the provided `docker-compose.yml`).

```bash
git clone https://github.com/geovane-gc/lets-help-rs.git
cd lets-help-rs
npm install --legacy-peer-deps
cp .env.example .env
npx prisma migrate deploy   # apply migrations to the database in DATABASE_URL
```

Environment variables (`.env.example`):

| Variable | Example | Description |
|---|---|---|
| `DB_PROVIDER`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SCHEMA` | `postgresql`, `localhost`, `5432`, `letshelprs`, ... | Database connection parts |
| `DATABASE_URL` / `DATABASE_URL_WITH_SCHEMA` | built from the values above | Connection string used by Prisma |
| `NODE_ENV` | `development` | Environment |
| `SERVER_PORT` | `3000` | HTTP port |
| `CREATION_ACCURACY_RADIUS_IN_DEGREES` | `0.005` | Radius used when creating points |
| `LOCALIZATION_ACCURACY_RADIUS_IN_DEGREES` | `0.3` | Radius used when searching by location |

Run:

```bash
npm run start:dev    # watch mode
npm run build && npm run start:prod
npm test             # vitest
npm run lint
```

Or with Docker: `docker compose up` (starts Postgres and the app in dev mode).

API docs are served by Swagger at `http://localhost:<SERVER_PORT>/doc`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## Roadmap

- Update and delete endpoints for collection points
- Endpoint to review/rate a collection point
- Authentication or moderation for new points
- More unit and e2e tests

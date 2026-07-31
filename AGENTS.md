# AGENTS.md

## Cursor Cloud specific instructions

E-ASB backend (NestJS 11 + TypeORM), paired with the `FE-ASB-Revamp` frontend. Standard
install / run / migrate / test commands live in `README.md` and `docs/quick-start.md`; only the
non-obvious cloud caveats are below.

### Config / secrets
- Runtime config is supplied by **Cloud Agent secrets injected as environment variables**, so
  no local `.env` is required. `dotenv` does not override already-set variables, so these
  injected values take precedence over any local `.env` file.
- Boot validation (Joi) requires `DB_URL`, `JWT_ACCESS_SECRET`, and `JWT_REFRESH_SECRET`; the
  app exits if any are missing. Seeded-account credentials also come from injected secrets — see
  `.env.example` for the full list of names. Reference them via env vars; never hardcode values.
- The injected `NODE_ENV` is non-production, so the global API prefix is `/api/dev/v1` and the
  server binds the injected `PORT`.

### Database
- A local SQL database cluster (PG 16) is installed in the VM snapshot and listens on the port
  named in the injected `DB_URL`. It is NOT auto-started — run `sudo pg_ctlcluster 16 main start`
  at the start of each session.
- Schema and seed data (tables, seeded users, master data) persist in the snapshot's data
  directory, so migrations normally do not need re-running. Re-apply or seed with the
  `migration:*:run` and `seed:e2e-users` scripts in `package.json` if needed.
- Quick connectivity check: the `db:test` script.

### Run / verify
- Start the dev server with the `start:dev` script; it binds `0.0.0.0` on the injected `PORT`.
- Unauthenticated health check: `GET /health` (served outside the API prefix).
- Auth: `POST <prefix>/auth/login` returns an `accessToken` used as `Authorization: Bearer`.

### Lint / build / test
- `npm run lint` passes with 0 errors (many pre-existing warnings) and `npm run build` succeeds.
- `npm test` runs the Jest specs. CI mirror: `.github/workflows/ci.yml`.

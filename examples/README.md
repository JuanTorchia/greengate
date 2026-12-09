# Reproducible paths

The repository supports a credential-free structural check and an opt-in live integration path.

```bash
npm ci
DATABASE_URL='postgresql://ci:ci@localhost:5432/ci' npx prisma generate
DATABASE_URL='postgresql://ci:ci@localhost:5432/ci' npx prisma validate
npm run lint
npm run typecheck
```

Expected: Prisma validates the schema and lint/typecheck exit successfully without contacting Auth0, Gemini, Snowflake, or a database. See [`.env.example`](../.env.example) and the README before running live services.

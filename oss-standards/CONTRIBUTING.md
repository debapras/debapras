# Contributing

Thanks for taking the time to improve RootLink. This document is the path from a local branch to a merged pull request.

## Ground rules

- Open a bug or feature issue before a large change, so the approach can be agreed first.
- Keep a pull request to one behavior change.
- Do not commit `.env`, key files, SQL dumps, Cloud SQL passwords, or `final-gcp-deployment.md`.
- Do not log passwords, one-time codes, JWTs, or raw email addresses.
- Authorize every resource against the caller. A query by id alone is not enough.
- Validate request body, query, and params with Zod before controller logic. Reject unknown fields.

## Setup

Clone the repository you are changing (`branch-web`, `branch-api`, or `branch-db`). Install dependencies with `npm install`. Copy `.env.example` to `.env` and fill it locally. Leave the example file empty of real values.

`branch-db` must generate the Prisma client before the API starts:

```bash
npm run db:generate
```

## Branches

Create a branch from `main`:

```text
fix/tree-membership-403
feat/map-era-slider
```

Use `fix/` for defects and `feat/` for new behavior.

## Checks before you push

In each package you touched:

```bash
npm test
npm run type-check
npm run build
```

`branch-web` UI changes also need:

```bash
npm run test:e2e
```

`npm run build` is the same type-check Cloud Build runs. `tsc` alone is not enough for the Next.js packages.

For `branch-api`, export the build-time placeholder environment (not production secrets) before `npm run build`:

- `DATABASE_URL` pointing at `127.0.0.1` with schema `rootlink`
- `NEXTAUTH_SECRET` of at least 32 characters
- `NEXTAUTH_URL` and `WEB_ORIGIN` set to `https://build.invalid`
- `ENCRYPTION_SECRET_KEY` set to 64 hex characters

## Pull requests

Fill in `.github/PULL_REQUEST_TEMPLATE.md`:

- What behavior changed
- The exact steps you used to test it
- The checklist, including authorization and secret review

A reviewer will look for ownership checks, schema validation, and tests around the change. New endpoints need a 401 or 403 test for a caller who does not belong to that tree.

## Security reports

Do not file a public issue for a vulnerability. Use the repository’s private security advisory on GitHub (Security → Advisories → Report a vulnerability).

# RootLink

RootLink is a family-graph product. People belong to trees, trees are shared with a role, and the UI draws both a generation canvas and a map of where the family lived.

| Repository | Role | Port |
| --- | --- | --- |
| [branch-web](https://github.com/debapras/branch-web) | Next.js UI | 3000 |
| [branch-api](https://github.com/debapras/branch-api) | REST API and NextAuth | 3001 |
| [branch-db](https://github.com/debapras/branch-db) | Prisma schema and client | — |

## Architecture

```mermaid
flowchart LR
  Browser[Browser] --> Web[branch-web]
  Web -->|same-origin /api| API[branch-api]
  API --> Session[NextAuth httpOnly cookie]
  API --> DB[(PostgreSQL)]
  DB --- Prisma[branch-db Prisma client]
```

`branch-web` has no API routes of its own. It rewrites `/api/*` to `branch-api`. Dashboard pages require a session. Every tree or person lookup on the API is limited to a membership row for the caller (`OWNER`, `EDITOR`, or `VIEWER`). Missing membership returns 403.

Production images are distroless Node, run as UID/GID `10001`, with a read-only root filesystem. Temporary files go to `TMPDIR` or `/tmp`.

## Tech stack

- TypeScript, Next.js 16 App Router, React 19
- Tailwind CSS and Radix on the web app
- Zod on every request body, query, and route param
- Prisma 5 and PostgreSQL
- NextAuth with `httpOnly` session cookies
- Vitest, React Testing Library, MSW, and Playwright
- Docker, GitHub Actions, and Google Kubernetes Engine

## Quickstart

Use three terminals from the parent folder that contains `branch-db`, `branch-api`, and `branch-web`.

```bash
cd branch-db
npm install
npm run db:generate

cd ../branch-api
npm install
npm run dev

cd ../branch-web
npm install
npm run dev
```

Open `http://localhost:3000`. The API listens on port `3001`.

Copy each package’s `.env.example` to a gitignored `.env`. Fill values from your secret manager. Do not commit `.env`.

## Environment variables

Names only. Values stay in the environment.

| Variable | Where | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | API, DB | PostgreSQL URL, including the `rootlink` schema. |
| `NEXTAUTH_SECRET` | API, Web | Session signing secret. At least 32 characters. |
| `NEXTAUTH_URL` | API, Web | Public origin of the auth host. |
| `WEB_ORIGIN` | API | Browser origin allowed to call the API. Other origins receive 403. |
| `ALLOWED_ORIGIN` | API, Web | Extra allowed browser origins when the app is not same-host. |
| `ENCRYPTION_SECRET_KEY` | API | 64 hex characters for AES-256-GCM field encryption. Required in production. |
| `ROOTLINK_API_URL` | Web | Server-side API origin used by the rewrite. |
| `NEXT_PUBLIC_API_URL` | Web | Browser API base. `/api` uses the same-origin proxy. |
| `CRON_SECRET` | API | Bearer token for the expired-role cleanup job. Empty disables the job. |

OAuth and SMTP variables (`GOOGLE_CLIENT_ID`, `SMTP_HOST`, and the rest in `.env.example`) are optional. Leave them empty to run email-and-password auth only.

## Testing

Run these inside the package you changed.

```bash
npm run type-check
npm test
npm run test:coverage
npm run build
```

`branch-web` also has end-to-end coverage:

```bash
npm run test:e2e
```

`branch-api` needs the same placeholder environment Cloud Build uses before `npm run build`, so env parsing succeeds without real secrets:

```bash
DATABASE_URL="postgresql://build:build@127.0.0.1:5432/postgres?schema=rootlink" \
NEXTAUTH_SECRET="build-time-placeholder-must-be-at-least-32-chars" \
NEXTAUTH_URL="https://build.invalid" \
WEB_ORIGIN="https://build.invalid" \
ENCRYPTION_SECRET_KEY="aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" \
npm run build
```

On PowerShell, set those variables with `$env:NAME = "..."` before `npm run build`.

## Security expectations

- No secret fallbacks in source. Missing required env fails startup.
- No passwords, OTPs, tokens, or raw email addresses in logs.
- Uploads stay off public buckets: authenticate, rate-limit, check type and size, then use a short-lived signed URL.
- Do not add the SheetJS `xlsx` package. Spreadsheets use `exceljs`. CSV uses `papaparse` or `csv-parse`.

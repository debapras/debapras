## What changed

<!-- One short paragraph: the user-visible or API behavior this PR changes, and why. -->

## How to test

1.
2.
3.

## Checklist

- [ ] Request body, query, and params are validated with a strict schema. Unknown fields are rejected.
- [ ] Data access is scoped to the signed-in user and the specific tree or resource. A missing membership returns 403.
- [ ] No secrets, dumps, or real credentials are in the diff. New env vars are named in `.env.example` with empty values.
- [ ] User-rendered text is sanitized before it reaches the DOM.
- [ ] `npm test` and `npm run type-check` pass in each package this PR touches.
- [ ] For `branch-api` or `branch-web`, `npm run build` passes with build-time placeholder env, not real secrets.
- [ ] Logs do not include passwords, tokens, or raw email addresses.

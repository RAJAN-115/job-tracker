# Agent instructions — MERN job tracker

The frontend and backend are separate npm packages. Frontend: React, Vite, Material UI, Axios. Backend: Express, Mongoose and MongoDB. Keep the existing API contract and application status semantics compatible.

## Validation
- Inspect package.json and package-lock.json in both directories. Run `npm ci` separately; if the lockfile is out of sync, report it and reconcile intentionally in a reviewed change.
- Frontend: `npm run lint` and `npm run build`.
- Backend: inspect `server.js` and routes; use a disposable test database for CRUD smoke checks. No automated backend test script is declared in the current manifest.
- Verify create/read/update/delete, invalid input, empty states, network errors and cold-start behavior. Never test against real application records without permission.

## Working rules
- Inspect the actual code, manifest and lockfile before editing. Do not infer implementation from README claims.
- Keep changes focused; preserve existing behavior and accessibility. Never invent metrics, test results or deployment status.
- Do not commit credentials, tokens, .env files, real user records or personal documents. Use placeholders in examples.
- Review AI-generated changes for correctness, security, licensing and maintainability. Do not send private data to external AI services.
- Do not force-push, change repository visibility, auto-merge or deploy without explicit approval. Report commands run and failures; distinguish unrun checks.
- For dependency changes, review upstream advisories, update the matching lockfile, run checks and use a separate reviewed pull request.

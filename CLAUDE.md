# Asset Management

A Next.js and PostgreSQL app by Mentalize for asset lifecycle and custody in public-sector organizations. It
tracks who holds each item, how it moved, and who approved each change, and it writes an audit log row for
every change. Firearms and body armor are a restricted module. All seed data is fictional. `README.md` has the
setup and the security model, including what is not enforced yet.

## Parts

- `src/app/(app)/`: signed-in pages and server actions. `src/app/api/`: audit export, health, HR webhook, sync.
- `src/lib/`: data access, `authz.ts` (role guards), `session-token.ts` (signed cookie), `audit.ts`.
- `src/proxy.ts`: sends page requests without a valid session cookie to `/login`.
- `db/init/*.sql`: schema, migrations and seed data, applied in filename order.
- `src/lib/__tests__/`: Vitest unit tests and database integration tests.

## Commands

- Setup: `cp .env.example .env`, `npm install`, `npm run db:up`, `npm run dev`
- Checks, as CI runs them: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`
- Integration tests need `DATABASE_URL=... npm test` (they skip without it). Clean database: `npm run db:reset`

## Rules for every change

1. **Every write is guarded on the server.** Each mutating server action starts with the right guard from
   `src/lib/authz.ts`. Read-only users and signed-out requests change nothing, and nothing is credited to a
   default user. Hiding a button is never the check.
2. **Firearms stay restricted.** Changes need a firearms coordinator or admin (`guardFirearmsCoordinator`).
   Users without `firearm_access` must not see firearms or body armor in search, asset or person pages, the
   audit log or its CSV export. Generic asset actions refuse these items.
3. **Write and audit together.** A custody change writes its custody event and its audit log row in the same
   transaction (`BEGIN` ... `COMMIT`, `ROLLBACK` on error).
4. **SQL is parameterized.** Values go in `$1`, `$2` placeholders. Sort columns come from an allow-list such as
   `ASSET_SORT_COLUMNS`. Never put user input into SQL text.
5. **Sessions are signed.** The `httpOnly` cookie is `<uuid>.<HMAC-SHA256>`, checked in constant time; a bad one
   means signed out. Production refuses to run without `SESSION_SECRET`; the dev secret is for `npm run dev`.
6. **The HR webhook verifies first.** It checks the HMAC signature over the raw body before parsing, rejects
   when `HR_WEBHOOK_SECRET` is unset, and dedupes on `idempotency_key`.
7. **Schema changes are new numbered files** in `db/init/`. CI applies every file in order on a fresh database
   with `ON_ERROR_STOP`. An edit to an old file only reaches a database after a reset.
8. **Costs stay exact.** Costs are `numeric(12,2)`. Don't let float math change a total; show two decimals.
9. **No secrets or real data in git.** `.env` files stay ignored. Seed data stays fictional (Northwind Agency).
   Postgres stays published on `127.0.0.1` only.

## Working rules

- One topic per branch and pull request. A change to a guard, the session, the webhook or a write path comes
  with a test in `src/lib/__tests__/` that fails without it.
- When an item in the README's "Not enforced yet" list gets fixed, or a new gap appears, update that list.

## Reviewing a pull request

- Check the change against the nine rules first, then look for bugs. Name the rule, the file and the line.
- Flag a behaviour change without a test, and a test loosened to pass.
- The README's "Not enforced yet" items are known gaps; flag a PR that makes one worse, not the gap itself.
- Skip style and naming, and problems that were there before the pull request.

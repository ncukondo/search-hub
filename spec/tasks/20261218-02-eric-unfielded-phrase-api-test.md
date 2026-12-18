# Task: Fix the ERIC live API test for unfielded phrase queries

## Purpose

The live API test `src/providers/eric/eric.api.test.ts` > "should return helpful error for unfielded phrase queries" fails on `main`. It used to send the native query `"generative AI"` (a phrase without a field) and expect ERIC to reject it with a `PhraseQuery` error, which `parser.ts` turns into a `QUERY_ERROR` with a helpful message (task [20260204-06](completed/20260204-06-eric-phrase-query-error.md)).

ERIC has changed: the same query now returns HTTP 200 with results (1672 hits when checked on 2026-12-18). The test also hides the real cause: `expect.fail(...)` sits inside the `try`, so its own `catch` swallows it and the failure reads `expected undefined to be 'QUERY_ERROR'` instead of "the search unexpectedly succeeded".

Found during the first T3 `/implement` trial (PR #159, ADR-007); unrelated to that PR.

## Related Specs

- [completed/20260204-06-eric-phrase-query-error.md](completed/20260204-06-eric-phrase-query-error.md) - original phrase-query error handling

## Related Source Files

- `src/providers/eric/eric.api.test.ts`
- `src/providers/eric/parser.ts` (PhraseQuery error mapping, lines ~49-58)
- `src/providers/eric/parser.test.ts`

## Agent (optional)

Agent: lighter, second-opinion: no

## Implementation Steps

- [x] Step 1: Confirm the current ERIC behaviour with one live request (`npm run test:api -- src/providers/eric/eric.api.test.ts` or a direct call). Record what an unfielded phrase query returns now.
- [x] Step 2: Rewrite the live test to match the current behaviour (an unfielded phrase query succeeds and returns articles). Keep `expect.fail` out of the `try` so an unexpected outcome is reported clearly.
- [x] Step 3: Keep the `PhraseQuery` → `QUERY_ERROR` mapping in `parser.ts` and its unit tests (harmless if ERIC ever returns that error again), unless Step 1 shows it can no longer happen; if you remove it, say why in the PR.
- [x] Step 4: Check that no user-facing docs or help text still claim ERIC rejects unfielded phrases (only `parser.ts`, the tests and the completed task mention it as of 2026-12-18).
- [ ] Final: `npm run build && npm run test:all && npm run lint && npm run typecheck`. The ERIC live test passes.

## Notes

- Step 1 result (2026-12-18): `search="generative AI"` returns HTTP 200 with `numFound: 1672`; no PhraseQuery error. The `parser.ts` mapping is kept as a fallback.
- Step 4: no docs or help text claim ERIC rejects unfielded phrases.

- Live API tests depend on the network; if ERIC is unreachable, report it instead of skipping the test.

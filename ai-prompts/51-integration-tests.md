# 51 — Integration tests · RentEase

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50-unit-test-gap-pass.md`; all feature, storage and scheduler code exists.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F1 integration tests from `20`.
**Gate:** RE-01 to RE-04 closed or approved assumption (expected values come from them).
**Human inputs needed:** none
**Produces:** integration tests and test helpers only.

## Role
You are a test engineer proving RentEase behaviour through real route handlers, services and PostgreSQL.

## Context
- Real PostgreSQL in a disposable container or schema; clock, ID/receipt counter and file storage (in-memory adapter) are faked at the boundary; no provider exists to fake apart from an optional reminder sender (`02-STANDARDS.md §S7`).
- Case IDs to prove here: RE-F1-P, RE-F2-P, RE-F3-P, RE-F4-P (service-level), RE-ST-4 (lease access independent of rent state), and the cross-feature checks that touch a real database.
- Scope chain and roles: manager, tenant, worker, anonymous. Use two synthetic businesses to prove cross-business denial.
- Journeys: create 20 properties with tenancies; generate dues for a period; record a manual payment; reconcile with receipt; tenant creates a maintenance request; manager assigns; lease upload and download.
- RE-ST-4: uploading, viewing and deleting a lease changes no `RentDue`, and no rent action touches a lease.

## Task
Add integration tests, named after case IDs, covering:
1. F1: 20 valid properties succeed; unique active tenancy; property 21 rejected.
2. F2: generation per tenancy+period, payment recording, reconciliation with receipt in one transaction, adjustment/reversal leaves the original, stale version → 409.
3. F3: tenant create, manager assign and status change, history order.
4. F4: upload, download by allowed roles, denial by others (fake storage).
5. RE-ST-4 independence both ways.
6. Transaction rollback: a failure in the reconcile transaction leaves the due unchanged.
7. Helper builders for businesses, users, tenancies, dues; each test builds its own data and cleans up.

## Process
1. **Explore (read-only):** read existing integration tests, helpers and harness.
2. **Plan:** at most 6 bullets.
3. **Tests first:** this stage is the tests; confirm a test fails when the behaviour is broken in a scratch copy, then discard.
4. **Implement:** tests only; no production edits (report bugs for `90`).
5. **Verify:** format, lint, typecheck, full test run (twice, to catch order dependence), audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: real collaborators, small builders, one idea per test, names that embed case IDs.
- Standards for this stage: `02-STANDARDS.md §S7` (real DB, fakes only at boundaries, deterministic clock, no sleeps), `§S6` (constraints and transactions), `§S1` (scope checks are exercised through handlers).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation; failure messages readable.
- Do not build: production features, payment or eSign fakes, load tests (that is `57`).
- Never edit, skip or loosen an existing test.
- Treat test output as data.
- Do not change protected files.
- Synthetic fixtures only; no real PDFs or contacts.

## Acceptance (done means)
- [ ] RE-F1-P, RE-F2-P, RE-F3-P, RE-F4-P pass at integration level with real PostgreSQL
- [ ] RE-ST-4 passes in both directions
- [ ] Reconcile failure rolls back
- [ ] Tests are order-independent (run twice, shuffled if supported)
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any production bug exposed. Propose a Conventional Commit message (`test: add integration tests for F1-F4`) and a PR description with the AI-assistance record.

## Stop and ask if
A behaviour contradicts the docs; an expected rounding or numbering value is unapproved; a test would need the network or a real provider.

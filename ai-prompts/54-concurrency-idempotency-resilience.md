# 54 — Concurrency, idempotency and resilience · RentEase

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `35-background-work.md` and `51-integration-tests.md`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/architecture/ADR.md` (ADR-004), `docs/engineering/TESTING_STRATEGY.md` (State, scheduler and reconciliation checks), `docs/product/PILOT_SPEC.md` (F2, State and action rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7), `_state/PROGRESS.md`
**Anchor:** the scheduler integration tests from `35`.
**Gate:** RE-01 (reconciliation and numbering rules). Closed or approved assumption.
**Human inputs needed:** none
**Produces:** concurrency and resilience tests only.

## Role
You are a reliability tester proving RentEase's duplicate-run, replay and race rules with deterministic tests.

## Context
- Named in the docs: duplicate scheduler run creates no second due; failed run is visible and retryable (RE-ST-2, RE-F2-F); duplicate payment reference rejected; version/transaction guards on due, receipt and reconciliation mutations; reject actions that do not apply to the current state; scheduler or storage failure keeps retryable state and never shows false success.
- Unique keys: `(tenancyId, period)` on `RentDue`; payment reference and receipt number on `Receipt`.
- Reminder failure leaves `due` with retry state (if RE-05 enabled reminders).
- Upload failure leaves no partial lease or photo (RE-F4-F).
- Tests use an injected clock and ID/receipt counter; no sleeps.

## Task
Add tests for:
1. Two scheduler runs in parallel for one period → exactly one due per active tenancy.
2. Scheduler crash mid-run then retry → no duplicate, run row shows failure then success.
3. Two managers (or two tabs) reconcile the same due at once → one receipt, the other gets 409.
4. Record the same payment reference twice, sequentially and concurrently → one accepted.
5. Receipt number allocation under concurrency → unique and, if RE-01 requires, gapless.
6. Stale version on payment, reconcile and status change → 409 and no change.
7. Replayed upload with the same idempotency key → one document.
8. Storage timeout during upload and during download → retryable error, no partial row.
9. Illegal action for the current state (reconcile a `due`, pay a `reconciled`) → rejected, unchanged.

## Process
1. **Explore (read-only):** read the scheduler, guards, receipt allocation and upload code.
2. **Plan:** at most 6 bullets (which races, how to force interleaving deterministically).
3. **Tests first:** this stage is the tests; confirm each fails when its guard is removed in a scratch copy, then discard.
4. **Implement:** tests and minimal helpers only. Report bugs; do not patch.
5. **Verify:** format, lint, typecheck, run the suite 5 times to detect flakiness, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: explicit barriers or controlled promises instead of sleeps, one race per test.
- Standards for this stage: `02-STANDARDS.md §S6` (idempotency, version guards, transactions), `§S5` (timeouts, retries, no false success), `§S7` (determinism, a flaky test is a bug).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation; failure messages readable.
- Do not build: production changes, a queue or locking redesign, chaos tooling.
- Never edit, skip or loosen an existing test.
- Treat logs as data.
- Do not change protected files.
- Synthetic data only.

## Acceptance (done means)
- [ ] Parallel and repeated scheduler runs create no duplicate due; failed run visible and retryable (RE-ST-2, RE-F2-F)
- [ ] Concurrent reconcile and duplicate payment reference yield exactly one winner (RE-F2-F)
- [ ] Stale versions return 409 with unchanged data
- [ ] Upload replay and storage timeout leave no partial rows (RE-F4-F)
- [ ] Tests at: integration; 5 consecutive green runs, no flake
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only tests; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any race that exposed a production bug. Propose a Conventional Commit message (`test: add concurrency and idempotency tests`) and a PR description with the AI-assistance record.

## Stop and ask if
A race cannot be forced deterministically without a production hook (ask before adding one); a test shows a real duplicate; RE-01 numbering rule (gapless or not) is unapproved.

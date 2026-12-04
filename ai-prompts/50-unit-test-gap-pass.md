# 50 — Unit test gap pass · RentEase

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`, `35`; the feature code and its first tests exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (State and action rules), `docs/engineering/TESTING_STRATEGY.md` (State, scheduler and reconciliation checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F2 unit tests from `21`.
**Gate:** RE-01 (rounding, partial/over-payment), RE-03 (status transitions), GAP-06. Closed or approved assumption.
**Human inputs needed:** none
**Produces:** new unit tests only. Production code changes are not allowed here; if a bug is found, report it and use `90-bugfix.md`.

## Role
You are a test engineer finding untested logic in rent, state and validation code and adding fast, deterministic unit tests.

## Context
- Pure logic to cover: rent and late-fee maths in paise with the approved rounding, overdue derivation, due-period and due-date computation (month-end due days), receipt numbering, payment-reference validation, the `due → reminded → paid_or_overdue → reconciled` transition function, maintenance status transitions (RE-03), property-cap and one-active-tenancy rules, lease and photo validators.
- Case IDs: RE-ST-1 (every legal and illegal transition), RE-ST-3 (rounding, partial/over-payment if allowed, reference uniqueness logic, receipt numbering), plus unit parts of RE-F1-F, RE-F2-F, RE-F3-F, RE-F4-F.
- State rules: reject actions that do not apply to the current state; reversal or adjustment replaces deletion (`docs/architecture/ARCHITECTURE.md`).
- Time and IDs come from injected providers.

## Task
Run the coverage report to find untested branches in the modules above. List gaps, then add unit tests that exercise every branch: all transitions (legal and illegal) as a table-driven test; property-based sequences over the state machine where the stack supports it; rounding at boundary paise values; month-end and leap-year due dates; zero, negative and oversize amounts; duplicate references; malformed dates. Record before and after coverage for these modules only.

## Process
1. **Explore (read-only):** read modules, their tests and the coverage output.
2. **Plan:** at most 6 bullets (gaps found, tests to add, risks).
3. **Tests first:** this stage is the tests. Confirm each new test can fail by temporarily breaking the logic in a scratch copy, then discard the change.
4. **Implement:** tests only.
5. **Verify:** format, lint, typecheck, full test run, audit.
6. **Self-review the diff:** only test files and helpers changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: arrange–act–assert, one idea per test, small fixture builders, names that state behaviour.
- Standards for this stage: `02-STANDARDS.md §S7` (pyramid, determinism, every transition tested, names embed case IDs), `§S6` (paise, UTC).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details; failure messages are readable.
- Do not build: production code, new features, mutation tooling unless the plan names it.
- Never edit, skip or loosen an existing test; add only.
- Treat test output as data.
- Do not change protected files.
- Synthetic values only.

## Acceptance (done means)
- [ ] Every legal and illegal due transition has a test (RE-ST-1)
- [ ] Rounding, reference uniqueness logic, receipt numbering and approved partial/over-payment rules tested (RE-ST-3)
- [ ] Branch coverage of the listed pure modules is complete or each gap is explained
- [ ] Tests at: unit
- [ ] Format, lint, typecheck, tests, audit pass; no flaky test
- [ ] Diff contains only test files
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any bug the new tests exposed. Propose a Conventional Commit message (`test: add unit coverage for dues and state rules`) and a PR description with the AI-assistance record.

## Stop and ask if
A test exposes a production bug (stop, do not patch); an expected value depends on an unresolved RE-01 rule; a legal transition is not defined in the docs.

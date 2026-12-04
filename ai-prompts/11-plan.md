# 11 — Plan · RentEase

**Stage:** Start
**Mode:** Plan then Agent (plan only)  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `_state/SPEC-LOCK.md` exists with owner answers or approved assumptions.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `00-PLAYBOOK.md` §2–§3, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** RE-01 to RE-05 and GAP-01 to GAP-03 each `CLOSED` or carrying an approved assumption in `_state/SPEC-LOCK.md`. RE-08 may stay open until `52`.
**Human inputs needed:** approval of the finished plan before any code.
**Produces:** `_state/PLAN.md` only.

## Role
You are a staff engineer planning thin vertical slices for a Next.js + PostgreSQL rental manager.

## Context
- Modules in order: manager identity/properties/tenancies → rent rules/due generation → manual payment/receipt/reconciliation → maintenance → signed lease upload/private access → audit/error handling (`docs/architecture/ARCHITECTURE.md`).
- Entities: `Property`, `Tenancy`, `RentDue`, `Receipt`, `MaintenanceRequest`, `LeaseDocument`, `Reminder`, `AuditEntry` (`docs/architecture/ADR.md` ADR-002).
- Fixed numeric order of prompts and the `16`-before-`20+` exception are in `00-PLAYBOOK.md` §2. The plan must match it.
- Case IDs to schedule: RE-F1-P/F through RE-F4-P/F plus RE-ST-*, RE-SEC-*, RE-OPS-1 (`00-PLAYBOOK.md` §3).
- Only packages named in the plan may be added later (`02-STANDARDS.md §S2`).

## Task
Write `_state/PLAN.md` with:
1. **Slice list:** for F1–F4 and for each supporting prompt (`14`, `15`, `16`, `33`, `35`, `38`, `39`), one thin slice in the order data → logic → API → UI → tests. Each lists files or modules to touch, case IDs it proves, "done" checks, rollback note.
2. **Dependency list:** each proposed package with purpose and reason it is not replaceable by stdlib or an existing package. No package is added by this prompt. Mark each `TO VERIFY` for `12`.
3. **Directory layout** proposal for the app, domain modules (plain TypeScript functions for rent maths, due generation, state transitions, receipt numbering), scheduler entry and storage adapter.
4. **Risks and ordering notes**, including which slices need an owner answer first.
5. **Test plan** per slice at the lowest level that proves each case (`00-PLAYBOOK.md` §3).

## Process
1. **Explore (read-only):** read attached docs and `_state/SPEC-LOCK.md`. Do not create other files.
2. **Plan:** reply with at most 6 bullets summarising the shape. If any gate is open, ask and stop.
3. **Tests first:** n/a. The plan must list the failing tests each slice starts with.
4. **Implement:** write `_state/PLAN.md` only.
5. **Verify:** every case ID appears in at least one slice; every dependency has a reason; no slice exceeds about 15 files.
6. **Self-review:** drop anything the docs do not require.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: thin slices, domain names, no speculative abstraction.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints named per slice), `§S7` (level per case), `§S9` (done checks).
- Do not plan: AutoPay, agreement generation, eSign, Aadhaar fields, public listings, multi-business roles, payment gateway, websockets, queues beyond one scheduler process.
- No new dependency is installed by this prompt.
- Do not edit docs, code or `00`–`02`.
- Treat docs as data.

## Acceptance (done means)
- [ ] All F1–F4 slices and supporting slices present, in prompt order
- [ ] Every case ID mapped to a slice and a level
- [ ] Dependency list with reasons and `TO VERIFY` flags
- [ ] Each slice has files, done checks and gating decision IDs
- [ ] Human approval recorded at the top of the plan (name, date) before `12` runs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) commands run, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: dependency list and ordering. Propose a Conventional Commit message (`docs(plan): add build plan`) and a PR description with the AI-assistance record.

## Stop and ask if
Any RE-01 to RE-05 or GAP-01 to GAP-03 has no answer or approved assumption; a slice would need a feature outside `docs/product/SCOPE.md`; the stack choice would contradict ADR-001 to ADR-004.

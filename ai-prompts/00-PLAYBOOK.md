# 00 — Playbook · RentEase (for the human)

All paths are relative to the repo root. Prompt files live in `ai-prompts/`; `_state/` means `ai-prompts/_state/`. Paste one prompt file per agent chat and attach what its header lists. No file outside this repo is needed.

## 1. Product, stack, gates
- **Product:** RentEase, a bounded ₹33,500 pilot (tax unconfirmed) for one property manager with up to 20 properties. F1 properties/tenancies, F2 monthly dues and manual receipts, F3 maintenance requests, F4 private signed-lease PDFs. Nothing is built, deployed, paid or accepted.
- **Stack:** one Next.js full-stack app + PostgreSQL + private lease/photo storage + a bounded due scheduler (`docs/architecture/ADR.md`). TypeScript and Prisma are only proposed (GAP-01).
- **Gates:** M1 scope feasibility (F1 inputs, sample data, access/permissions; the "provider sandbox" wording has no provider here, see GAP-11) · M2 reviewable pilot (F1–F4 and failure handling on staging) · M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory). Source: `docs/product/SCOPE.md`.

## 2. Run order
Numeric order, with one exception: **`16` runs before any `20+` prompt**. `22` builds F3 without photos and `23` builds F4 against a storage interface with a fake; `33` supplies the real private storage and wires photo and lease upload, so in numeric order uploads work end to end only after `33`.

| Prompt | Mode · fresh chat | Attach | Artifact | Checkpoint question |
|---|---|---|---|---|
| `10-discovery-spec-lock` | Plan · yes | all docs, `01`, `02` | `_state/SPEC-LOCK.md` | Has the owner answered the questions and approved or rejected each assumption? **Run first.** |
| `11-plan` | Plan · yes | + SPEC-LOCK | `_state/PLAN.md` | Do you approve the slices and the dependency list? |
| `12-scaffold` | Agent · no | + PLAN | app skeleton, tooling, `AGENTS.md`, first commit | Do format/lint/typecheck/test/audit run green? |
| `13-ci-guardrails` | Agent · no | + PLAN | CI, CODEOWNERS, PR template | Is branch protection set (human task)? |
| `14-data-model` | Agent · no | + SPEC-LOCK | schema, migrations, seed | Do constraints match the approved RE-01/02/04 values? |
| `15-auth-permissions` | Agent · no | + data model | auth, roles, scope helpers, denial tests | Does every role/action denial pass? |
| `16-cross-cutting-foundations` | Agent · no | + 15 | logger, errors, health, headers, guards | Are redaction and 409 guards tested? |
| `20-feature-F1` | Plan then Agent · no | + 16 | F1; **golden example** | Is this the style you want copied? |
| `21-feature-F2` | Plan then Agent · no | + F1 anchor | dues, payments, receipts, state machine | Are RE-01 rules reflected exactly? |
| `22-feature-F3` | Plan then Agent · no | + anchor | maintenance flow (no photo yet) | Statuses match RE-03? |
| `23-feature-F4` | Plan then Agent · no | + anchor | lease domain + access control (fake storage) | Download path denies everyone but allowed roles? |
| `33-files-and-storage` | Agent · no | + 23 | real private storage, validators, photo, receipt render if approved | Limits match RE-03/RE-04? |
| `35-background-work` | Agent · no | + 21 | `npm run scheduler`, run status, reminders (if RE-05) | Duplicate run creates nothing? |
| `38-ui-states-and-a11y` | Agent · no | + features | consistent states and a11y | Keyboard pass on all screens? |
| `39-privacy-consent-retention` | Plan then Agent · no | + SPEC-LOCK | inventory, retention/erasure scripts, notice if approved | Counsel reviewed notice and retention? |
| `50`–`52` | Agent · no | all code | unit gaps, integration, e2e | Is every case ID covered? |
| `53-negative-security-privacy-tests` | Agent · **yes** | docs only, no code | denial tests | Did a human review them? |
| `54`, `55`, `56`, `57` | Agent · no | code | resilience tests, evidence, a11y, perf | Any `NOT RUN` left? |
| `60`–`63` | Review · `62` yes | diff + docs | fixes and findings | Are all high findings closed? |
| `70`–`73` | Agent · no | code + docs | staging deploy, backup drill, handover pack, gate audit | Human sign-off per gate |
| `90`–`93` | utility | as needed | bugfix, change request, resume, dependency update | n/a |

Use Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats.

## 3. Traceability (case → prompt → level)
Case IDs from `docs/engineering/TESTING_STRATEGY.md`. The `RE-ST-*`, `RE-SEC-*`, `RE-OPS-1` IDs are labels this suite gives to the unnamed bullets of its "State, scheduler and reconciliation checks" and "Security and operational checks" sections.

| Case | Meaning | Prompts | Levels |
|---|---|---|---|
| RE-F1-P | up to 20 properties/tenancies save, one active tenancy each | `20`, `51`, `52` | unit, integration, e2e |
| RE-F1-F | property 21, bad dates/rent, duplicate active tenancy, cross-tenant/anonymous denied | `20`, `15`, `53` | unit, integration |
| RE-F2-P | one due per tenancy+period, payment recorded/reconciled, numbered receipt | `21`, `35`, `52` | unit, integration, e2e |
| RE-F2-F | duplicate run, duplicate/invalid payment, worker/tenant forbidden | `21`, `35`, `54`, `53` | unit, integration |
| RE-F3-P | tenant creates request, manager assigns/updates with history | `22`, `33`, `52` | unit, integration, e2e |
| RE-F3-F | invalid photo/status, cross-tenant denied | `22`, `33`, `53` | unit, integration |
| RE-F4-P | valid PDF stored privately, only manager/permitted tenant downloads | `23`, `33`, `52` | integration, e2e |
| RE-F4-F | non-PDF/oversize/failed upload, public URL, no Aadhaar field | `23`, `33`, `53` | unit, integration |
| RE-ST-1 | every transition incl. reminder failure, overdue derivation, reconciliation, reversal | `21`, `50` | unit |
| RE-ST-2 | scheduler run twice, failed run visible/retryable | `35`, `54` | integration |
| RE-ST-3 | minor-unit rounding, partial/over-payment if allowed, reference/receipt numbering | `21`, `50` | unit |
| RE-ST-4 | lease access independent of rent state, no eSign claim | `23`, `51` | integration |
| RE-SEC-1 | tenant/worker/anonymous forbidden actions | `15`, `53` | integration |
| RE-SEC-2 | lease private, expiring access, logs/exports free of tenant/payment/lease secrets | `33`, `16`, `53` | integration |
| RE-OPS-1 | staging smoke, backup restore, one representative property/due/receipt/request/lease | `70`, `71` | manual on staging |

## 4. Open decisions (owner must answer; `10` records answers)
| ID | Decision | Owner | Blocks |
|---|---|---|---|
| RE-01 | rent, due day, late fee, receipt numbering, reconciliation/adjustment rules | client property manager | `14`, `21`, `35`, M1 |
| RE-02 | property/tenancy limits, lease dates, tenant role/permissions | client property manager | `14`, `15`, `20`–`22` |
| RE-03 | maintenance categories, assignment, statuses, photo limits | client property manager | `14`, `22`, `33` |
| RE-04 | lease PDF type/size/pages, access, retention, uploader | client property manager | `14`, `23`, `33`, `39`, `71` |
| RE-05 | reminder channel/schedule/approval if any, overdue wording | client property manager | `21`, `35`, `38` |
| RE-08 | named acceptance signatory, representative fixtures | client owner | `52`, `55`, `73`, M2/M3 |
| RE-09 | tax, revisions, warranty/support, IP terms | studio lead + client owner | commercial only; reported by `73` |
| RE-06, RE-07 | Aadhaar prohibition; re-scope from AutoPay/e-agreement | resolved; RE-07 needs client sign-off | confirmed in `10` |

Suite-level gaps (labels GAP-nn are local to this suite, not doc IDs). `10` asks about each:
GAP-01 language/ORM · GAP-02 auth mechanism, tenant provisioning, worker identity · GAP-03 hosting, storage backend, scheduler process · GAP-04 receipt form (record/HTML/PDF) · GAP-05 single business vs `businessId` scoping · GAP-06 stored vs derived `paid_or_overdue`, partial/over-payment · GAP-07 notice/consent/erasure · GAP-08 rules in env vs versioned config · GAP-09 download link lifetime, photo privacy, audit/log retention · GAP-10 evidence register location · GAP-11 provider/model wording in PRD and M1 · GAP-12 `Reminder` and due-run entities · GAP-13 "active" meaning for the 20-property cap.

## 5. Human-only tasks
Owner answers to RE-01–05, RE-08, RE-09 · acceptance signatory · client-owned hosting, PostgreSQL and storage accounts and billing · production credentials and secrets rotation · approving any reminder provider (RE-05) · legal review (section 10) · branch protection, reviewer assignment, CODEOWNERS enforcement · production deploy and DNS · M1/M2/M3 sign-off · recording received payments (never from a screenshot).

## 6. Operating the agent safely
Sandbox or dev container. No auto-accept for destructive commands. No production credentials or real tenant data in any session. `.env*` and sample leases excluded from agent context (`.cursorignore`). Read every changed file before committing. Record tool and model in each PR description. Protected files change only when a prompt says so.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. If an agent drifts, revert and refine the prompt instead of patching with follow-ups. Update `_state/PROGRESS.md` after each stage. When the F1 result is approved, it is the Anchor for every later prompt.

## 8. Skipped prompts
- `30-integration-<provider>`: no `INTEGRATION_CONTRACT*.md`; no provider exists (ADR-001). Reminder delivery is gated by RE-05 inside `21` and `35`; if a provider is approved, write its contract first.
- `32-payments`: `PAYMENTS = NO`; payments are manual records.
- `34-llm-features`: `LLM = NO`.
- `36-realtime-or-live-updates`: `REALTIME = NO`; plain page loads.

## 9. Known doc gaps and standards conflicts
- Docs name no language, ORM, auth library, hosting or storage backend (GAP-01–03). `TypeScript` and `Prisma` appear only as proposals in `DEPLOYMENT.md`.
- PRD and M1 text mention "provider sandbox", "approves any external action" and a model fallback; no provider or model exists (GAP-11). Treated as scheduler/storage/reminder failure handling.
- `ARCHITECTURE.md` says single business, but entities carry `businessId` and tests require cross-business denial (GAP-05).
- State `paid_or_overdue` mixes a recorded payment with a derived overdue flag; partial/over-payment "if allowed" (GAP-06).
- `Reminder` is in ADR-002 but not in the `ARCHITECTURE.md` model; ADR-004 wants "explicit run status" with no entity (GAP-12).
- Receipts are "rendered" by the worker but no format is stated (GAP-04). Rent rules appear only as env names while handover wants "rule versions" (GAP-08).
- No `TEST_EVIDENCE.md` exists; evidence is described inside `TESTING_STRATEGY.md`. Prompt `55` writes `_state/TEST-EVIDENCE.md` and the human copies approved results into the docs (GAP-10).
- Standards vs docs: baseline S3 (notice, consent, rights, retention) and S1 (CSRF, rate limits, headers) are stricter than the docs. Baseline wins; docs-excluded features are not added. Consent/notice UI and retention jobs are owner-gated (GAP-07, RE-04).
- Docs set no availability, browser or load numbers; baseline S12 defaults apply.

## 10. For the client's legal or compliance review
DPDP applicability and dates for tenant contact, rent and lease data; tenant notice and any consent wording; retention periods for leases, receipts and audit logs, and erasure versus legal retention; late-fee and overdue wording to tenants under local rent law; rent receipt content and tax treatment; lease-document legal validity and stamping (the product claims none); Aadhaar/identity-data prohibition; reminder messaging consent and sender rules if RE-05 approves a channel; breach intimation process; processor contracts with hosting and storage vendors.

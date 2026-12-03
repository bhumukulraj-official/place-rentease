# Handover — RentEase

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹33,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for properties/tenancies, dues/receipts, maintenance and signed-lease access |
| Live/staging application and scheduler | Not deployed | HTTPS URL, manager/tenant access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private lease/maintenance storage | Not configured | Access policy, retention and manager/tenant-scoped download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no AutoPay/eSign/Aadhaar provider |
| Operational transfer | Not performed | Commands, scheduler, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named property manager signatory and approval date |

## Product-specific artifacts to verify

- Up to 20 properties/tenancies with lease dates and tenant role/permissions.
- Monthly rent dues unique per tenancy+period, approved rent/due day/late fee, manual payment reconciliation/adjustment and numbered receipts.
- Maintenance categories, assignment, statuses and photo limits with tenant/manager access.
- Mandatory private signed-lease PDF upload/access with type/size/page limits, uploader and retention; no eSign/legal-validity claim.
- Optional reminder behavior only if approved; no UPI AutoPay, agreement generation or Aadhaar/identity-document storage.
- Permission evidence: tenant/manager/worker cannot access another tenancy, lease or rent record.

## Open integration/compliance gates

- RE-01: rent/due day/late-fee/receipt numbering and manual reconciliation/adjustment rules — Client property manager — **Open — blocker**.
- RE-02: property/tenancy limits, lease dates and tenant role/permissions — Client property manager — **Open — blocker**.
- RE-03: maintenance categories, assignment, statuses and photo limits — Client property manager — **Open — blocker**.
- RE-04: signed-lease PDF type/size/page limits, access, retention and uploader — Client property manager — **Open — blocker**.
- RE-05: reminder channel/schedule/approval, if any, and overdue wording — Client property manager — **Open — blocker**.
- RE-06: Aadhaar prohibition and other identity-data handling — Client property manager — **Resolved for this pilot**.
- RE-07: AutoPay/e-rent agreement re-scoped to manual dues/receipts + signed-lease upload — Studio lead + Client owner — **Resolved for this pilot, client sign-off required**.
- RE-08: named acceptance signatory and representative property/tenant/lease fixtures — Client owner — **Open — blocker**.
- RE-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, scheduler configuration, redacted `.env.example`, migrations, rent/maintenance/lease rule versions, synthetic fixtures, receipt/lease samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies dues/receipts, maintenance, lease access and restore. Confirm property/tenancy/rent/receipt/maintenance/lease export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, rent/maintenance/lease rule versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed RentEase manual-dues/signed-lease pilot for one property manager**. Do not call it built, AutoPay-enabled, eSigned or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed tenant/lease/payment data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm rent/receipt/tenancy/maintenance/lease/reminder rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.

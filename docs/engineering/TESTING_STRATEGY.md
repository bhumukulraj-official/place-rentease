# Testing and acceptance — RentEase

Status: **cases defined; execution not yet recorded**. Use approved synthetic properties, tenants and signed sample PDFs. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| RE-F1-P / RE-F1-F | Properties/tenants | **Pass:** up to 20 valid properties/tenancies save with unique active tenancy and tenant-scoped access. | **Fail:** property 21, invalid dates/rent or duplicate active tenancy is rejected with field errors; tenant cannot edit/view another tenant; anonymous/cross-business access is denied. |
| RE-F2-P / RE-F2-F | Monthly dues/receipts | **Pass:** one due per tenancy/period is generated, manual payment is recorded/reconciled and a numbered receipt matches the approved allocation/rounding. | **Fail:** duplicate scheduler run creates no second due; invalid/duplicate payment reference or failed save leaves state unchanged; worker cannot mark paid; tenant cannot alter dues/receipts. |
| RE-F3-P / RE-F3-F | Maintenance requests | **Pass:** a tenant creates a valid request and the manager assigns/updates status with a visible history. | **Fail:** invalid photo/status or failed save preserves safe fields; tenant cannot assign/close or view another tenant's request; cross-business access is denied. |
| RE-F4-P / RE-F4-F | Signed lease PDFs | **Pass:** a valid PDF uploads privately to the correct tenancy and only the manager/permitted tenant can download it. | **Fail:** non-PDF/oversize/failed upload leaves no partial document; anonymous/other tenant/cross-business/public URL access is denied; no Aadhaar field is requested or stored. |

## State, scheduler and reconciliation checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including reminder failure, overdue derivation, reconciliation and adjustment/reversal.
- Run the due scheduler twice for the same period and confirm one due per tenancy; a failed run is visible and retryable.
- Test minor-unit rent/late-fee/receipt rounding, partial/over-payment if allowed, duplicate payment references and receipt numbering.
- Verify lease access independently of rent state and that no lease action marks rent paid or creates an eSign claim.

## Security and operational checks

- Tenant cannot read another tenant's property/dues/receipts/maintenance/lease; worker cannot mark paid/reconcile/publish leases; anonymous access is denied.
- Lease PDFs are private, type/size checked and served only through authorized expiring access; logs/exports exclude tenant/payment/lease secrets and Aadhaar data.
- Staging smoke, backup restore and one representative property/due/receipt/maintenance/lease verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-tenant access, rent-reconciliation or data-loss defect is accepted. The business owner approves F1–F4, rent/receipt/maintenance/lease policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Rent evidence | Tenancy/period, due/receipt numbers, amount/rounding and reconciliation/adjustment result |
| Maintenance/lease evidence | Status/assignee history, private-access result and file validation |
| Handover | Accepted limitations, retention owner and client signatory |

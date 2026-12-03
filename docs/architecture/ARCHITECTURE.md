# Architecture — RentEase

Status: proposed minimal design for the ₹33,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with private lease storage and a bounded due scheduler.** Modules: manager identity/properties/tenancies → rent rules/due generation → manual payment/receipt/reconciliation → maintenance requests/assignment/status → signed lease upload/private access → audit/error handling. Every mutation passes server-side validation and business/tenant-scope authorization. No UPI AutoPay, agreement generation, eSign or Aadhaar store exists.

Data flow: active tenancy/rent rule → scheduled due (unique tenancy + period) → optional approved reminder → operator records/reconciles manual payment → receipt. Maintenance and lease workflows are independent and tenant-scoped. Scheduler/provider failures leave visible retryable state; no payment or eSign success is fabricated.

## Conceptual data model and access

- `Property(id,businessId,label,address,status)` — Manager read/write; Tenant read own assigned property; Worker read.
- `Tenancy(id,propertyId,tenantId,startDate,endDate,rentMinor,dueDay,status)` — Manager read/write; Tenant read own; Worker read. Unique active tenancy per property unless approved.
- `RentDue(id,tenancyId,period,amountMinor,lateFeeMinor,status,dueDate,reminderStatus)` — Manager read/write/reconcile; Tenant read own; Worker create/update. Unique tenancy + period.
- `Receipt(id,rentDueId,receiptNumber,amountMinor,paymentReference,paidAt,reconciledBy,status)` — Manager read/create/reconcile; Tenant read own; Worker read. Unique approved payment reference.
- `MaintenanceRequest(id,tenancyId,category,description,photoKey,status,assignee,history)` — Manager read/write/assign; Tenant read/create own; Worker read.
- `LeaseDocument(id,tenancyId,fileKey,fileMeta,uploadedBy,createdAt,status)` — Manager read/write/authorize; Tenant read own if permitted; Worker no public access.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Manager read; service append. Redact tenant/payment/lease fields.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with approved rounding. Foreign keys prevent cross-business/property/tenancy relationships. Lease files are private and referenced by key. Exact constraints/indexes/retention are implemented after RE-01 to RE-05 close.

## State flow and invariants

`due → reminded → paid_or_overdue → reconciled`

- Scheduled due generation creates `due` once per tenancy + period; a duplicate period does not create another due.
- Approved reminder event: `due → reminded`; reminder failure leaves `due` and visible retry state.
- Manual payment recording: `due|reminded → paid_or_overdue`; overdue is derived from due date and approved rule, not a fake payment.
- Operator reconciliation: `paid_or_overdue → reconciled` with receipt and actor/timestamp; corrections use a reversal/adjustment, not deletion.
- Lease upload/access is independent of rent state; no lease action marks rent paid or creates an eSign claim.

Reject actions that do not apply to the current state and use version/transaction guards on due/receipt/reconciliation mutations. A failed scheduler/provider action preserves retryable state and visible evidence. No preview or lease view changes rent state.

## Security and privacy model

- Single-business scope with tenant separation. Every property, tenancy, due, receipt, maintenance and lease query checks business and tenant scope; no public routes.
- Use one maintained auth mechanism with secure sessions. Managers manage all records; tenants access only their own records; worker cannot mark paid/reconcile or publish leases.
- Validate property/tenancy fields, dates, minor-unit rent/late fees, payment references, maintenance photos and lease PDF type/size; parameterize database access.
- Store lease PDFs privately with authorized expiring downloads and audit. Do not request/store Aadhaar or identity documents. Record audit entries for dues, receipts, maintenance, lease access and denied attempts.
- Use synthetic properties/tenants/leases until production approval. Agree retention/backup and document handling before real tenancy data.

## Product-specific safety / design decisions

- UPI AutoPay and legal eSign are separate provider/legal approvals and are not included.
- Initial MVP uses manual records; no payment success is inferred from a reminder or lease.
- Aadhaar data is not requested or stored.
- Tenant access is scoped to the tenant's own records and lease.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.

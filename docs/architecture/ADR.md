# Architecture Decision Records — RentEase

These records cover the ₹33,500 bounded pilot for one property manager, up to 20 properties and manual rent records.

## ADR-001 — Next.js full-stack application with manual payment records

- **Status:** Accepted
- **Context:** The request mentioned UPI AutoPay and e-rent agreements, but the approved pilot is manual dues/receipts and signed-lease upload. Recurring mandates and legal eSign require separate provider/legal approval.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and private document storage. Keep dues/receipts manual and F4 limited to uploading an already-signed lease with access control. Do not add UPI AutoPay, agreement generation, eSign or Aadhaar storage.
- **Consequences:** The pilot has no payment/eSign provider contract and no legal-validity claim. The client must sign off the re-scope (RE-07). AutoPay/eSign requires a new ADR, provider/legal review and scope/price decision.

## ADR-002 — PostgreSQL for properties, dues, receipts and maintenance

- **Status:** Accepted
- **Context:** Monthly dues must not duplicate, receipts must reconcile, and tenants must only see their own records. Lease files need separate private access.
- **Decision:** Use PostgreSQL for `Property`, `Tenancy`, `RentDue`, `Receipt`, `MaintenanceRequest`, `LeaseDocument`, `Reminder` and `AuditEntry`. Store money as integer minor units with approved rounding. Enforce unique tenancy + period dues and receipt/payment references, and tenant/business scope on every query. Store lease PDFs privately with metadata and authorized access only.
- **Consequences:** Rent and maintenance history is auditable and tenant-separated. The client must approve rent/receipt/lease retention rules. Exact constraints/indexes are set after RE-01 to RE-05 close.

## ADR-003 — Property-manager and tenant authorization

- **Status:** Accepted
- **Context:** Tenants need their own dues/receipts/maintenance/lease, while the property manager controls all properties. There is no public listing or anonymous access.
- **Decision:** Use one maintained authentication mechanism with secure sessions and business/tenant-scoped authorization. Property managers manage all records; tenants access only their own tenancy, dues/receipts, maintenance and lease. Worker may generate dues/render receipts but cannot mark paid/reconcile or publish leases. Every lease download checks tenancy/role.
- **Consequences:** No public property portal or tenant-to-tenant access is built. The client must own tenant provisioning/offboarding and lease access. A multi-manager or public-listing model needs a new ADR and price.

## ADR-004 — Scheduled dues with idempotent generation and private lease storage

- **Status:** Accepted
- **Context:** Monthly due generation can run twice, and lease PDFs are sensitive legal/financial documents. Manual payment records must not be duplicated.
- **Decision:** Use a bounded scheduled worker/cron path to create dues with a unique tenancy + period key and explicit run status. Receipts/reconciliation are operator-only, version-checked and reference the due/payment. Store signed lease PDFs in private object storage (or private database-backed equivalent) with PDF type/size checks, authorized expiring downloads and audit. Do not request or store Aadhaar/identity documents.
- **Consequences:** Duplicate scheduler runs cannot duplicate dues, and lease access is controlled. The operator reviews failed due runs and payment corrections. AutoPay, eSign or identity verification requires new scope, provider/legal approval and security review.

# Deployment, integrations and operations — RentEase

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private lease storage or production URL exists yet. Runtime: one Next.js full-stack application with private lease storage, a bounded due scheduler and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private lease/maintenance-photo storage as approved.
- Client property manager supplies rent/due day/late-fee/receipt numbering/manual reconciliation/adjustment rules (RE-01), property/tenancy limits/lease dates/tenant permissions (RE-02), maintenance categories/assignment/statuses/photo limits (RE-03), signed-lease PDF type/size/pages/access/retention/uploader (RE-04), reminder channel/schedule/approval/overdue wording if any (RE-05), representative property/tenant/lease fixtures and acceptance signatory.
- No UPI AutoPay, agreement generation, eSign, Aadhaar or identity-document store is required. The client pays hosting/storage and any approved reminder fees directly.

## Provider-specific readiness

There is no live payment/eSign provider. Before activation, verify manual dues/receipts, duplicate due/payment guards, maintenance workflow and private signed-lease upload/access with synthetic tenancies. Confirm no AutoPay mandate, agreement generation, eSign claim or Aadhaar storage occurs. If RE-05 approves a reminder provider, its integration contract must be written before activation. AutoPay/eSign requires a new ADR, provider/legal review and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production businesses, databases, property sets and storage prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and manager/tenant sessions.
- `PROPERTY_LIMIT=20`, `TENANCY_LIMIT_RULE`, `RENT_DUE_DAY`, `LATE_FEE_RULE`, `RECEIPT_NUMBER_PREFIX`, `RENT_ROUNDING_MODE` — approved rent/receipt behavior.
- `DUE_SCHEDULER_CRON`, `DUE_PERIOD_RULE`, `MANUAL_RECONCILIATION_RULE` — due generation and manual payment.
- `MAINTENANCE_CATEGORIES`, `MAINTENANCE_ASSIGNMENT_RULE`, `MAINTENANCE_STATUSES`, `MAINTENANCE_PHOTO_MAX_BYTES`, `MAINTENANCE_PHOTO_ALLOWED_TYPES` — maintenance workflow.
- `LEASE_STORAGE_DIR` or `LEASE_BUCKET`, `LEASE_MAX_BYTES`, `LEASE_MAX_PAGES`, `LEASE_ALLOWED_TYPES`, `LEASE_RETENTION_DAYS` — private signed-lease storage.
- `REMINDER_CHANNEL`, `REMINDER_SCHEDULE`, `REMINDER_APPROVAL_REQUIRED`, `OVERDUE_WORDING` — optional approved reminder behavior; no provider default.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit tenant identity/Aadhaar data, signed leases, payment references, credentials or session secrets. Use synthetic tenancies until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private lease/maintenance storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed due scheduler with `npm run scheduler`. Run F1–F4 smoke and failure cases: duplicate due/payment, invalid rent/late fee, unauthorized maintenance/lease access and failed scheduler/upload.
4. Verify up to 20 properties/tenancies, monthly due generation unique per tenancy+period, manual receipt/reconciliation/adjustment, maintenance assignment/status and private signed-lease access. Confirm no AutoPay/eSign/Aadhaar behavior and tenant cannot access another tenancy.
5. Deploy production only after client approval. Record version, migration, rent/maintenance/lease rule versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client property manager/technical contact owns database/lease/maintenance backups and tenant/lease retention. Proposed baseline until RE-04/RE-08 close: daily encrypted PostgreSQL and private-document backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Property/tenancy/rent/receipt/maintenance/lease retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe due-scheduler failures, duplicate due/payment attempts, maintenance save/assignment errors, lease access/storage growth, database health and backup age. Alert through one client-approved channel without tenant/lease/payment payloads or secrets. No external payment/eSign provider cost exists; hosting/storage/approved-reminder spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect dues/receipts:** pause scheduler/receipt actions, preserve rent/rule/run evidence, obtain manager/accountant correction and identify affected tenancies; never silently alter issued receipts.
- **Lease/tenant exposure:** revoke affected sessions/lease access, stop public sharing, preserve sanitized evidence and notify the property manager under the approved response process.
- **Scheduler/duplicate incident:** stop the scheduler, preserve run/due evidence and reconcile one due per tenancy+period before resuming.
- **Bad deploy/migration:** stop scheduler/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.

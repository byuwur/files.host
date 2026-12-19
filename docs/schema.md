# Data ownership

<!--
  File: docs/schema.md
  Desc: Documents Data ownership.
  Deps: None.
  Copyright (c) 2026 Andrés Trujillo [Mateus] @byUwUr
-->

The database uses InnoDB transactions and UTC timestamps. The server streams bytes from a private directory. No database row contains file contents.

| Tables | Authority and lifetime |
| --- | --- |
| applications, access_keys | A superuser sets the application budget, allowed origins and tier. A credential identifies a trusted application server or verifies the current shared beta code. The historical invite kind is accepted for new uploads only when selected in beta_access. Only a prefix, verifier and lifecycle metadata remain after issuance. |
| upload_operations, upload_tickets | The composite unique key is the HMAC of the private owner capability and the random operation ID. A manifest binds the original name, measured length, digest, deletion verifier and retention policy. Each grant points to one operation and an optional app key. The original result window closes after 24 hours. |
| beta_access, grant_admissions | The stage, generation and active code belong to one beta row. Each new ticket records the generation and IP pseudonym. A stage change or code replacement invalidates outstanding admission. Existing file results and quota charges keep their own lifetimes. |
| service_capacity | One locked row stores the UTC allowance month, accounted bytes, latched pause level and reason. The gateway reserves the entire response before streaming. |
| upload_usage | One reservation or charge per operation. Usage is independent of file deletion. The reservation owns the exclusive private storage key until publication. Charges expire after a rolling day. |
| files | The public ID, private storage key, classification, hash, published size, provenance and snapshotted deadlines belong here. The gateway reads the row before opening the file. A hold has its own reason, authority and review date. Removal immediately affects new reads. Physical unlink is retried separately. |
| reports, audit_events | Each accepted submission creates a reviewable case. Related cases are linked by file ID. Case details and optional reporter contact are encrypted with an application-derived key, bound to the case ID and field. A superuser must supply a reason to reveal contact information. Assignment, escalation, notes and decisions retain an attributed event history. |
| staff_users, staff_invitations, staff_recovery_codes, staff_previews | Two staff roles. PHP owns the host-only session. A security version revokes sessions and preview grants. The database stores encrypted TOTP seeds and hashed invitation, recovery and preview secrets. |
| settings, attempts, job_health | Dashboard-editable numeric limits, a database row for serializing admissions, rolling abuse windows and maintenance health. Environment configuration owns domains, cryptographic keys, contacts and storage paths. |
| schema_migrations | Migration filename, checksum and application time. A changed applied migration fails the next run. |

## Ingest

1. PHP buffers multipart data in its private upload directory. The serving SAPI limits body size, file count, multipart part count and duration. The API requires the native parser to accept exactly two parts.
2. A short database transaction locks the single admission row before checking the operation, current issuer, pause, universal IP, app, global and disk budgets. It commits a five-minute reservation before expensive classification, hashing or durable copying.
3. The worker checks measured bytes against the manifest. It creates a private file exclusively, copies original bytes and flushes it. The private filename is never an HTTP route.
4. Publication reacquires the admission lock, rechecks the grant, key, app and lease, and inserts the active file. Charging usage, binding the result and consuming tickets happen in that transaction. Another grant for the operation sees the same result.
5. Failure removes only its own uncommitted reservation and matching private file. If the outcome of a commit is uncertain, the worker checks durable state before unlinking. Scheduled maintenance recovers abandoned reservations and private orphans.

## Reads and maintenance

The gateway locks one file row, verifies availability and deadlines, opens the authorized file, checks its physical size and records a qualifying request. Two cumulative counters record qualifying requests and admitted GET body bytes, including ranges. HEAD and 304 contribute zero bytes. The server releases the lock before streaming, so totals can include a transfer that the client subsequently cancels. A concurrent removal may allow an admitted transfer to finish. Cleanup selects candidates then rechecks each under the same row lock. Already expired content cannot be revived. No request log is required per range or transferred byte.

Recovery uses a private journal independent of an ordinary DB backup. A restrictive action is recorded before SQL commits. A crash between these steps can yield a more restrictive disaster recovery result. See the recovery runbook before restoring a database or enabling either HTTP host.

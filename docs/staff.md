# Staff operations

<!--
  File: docs/staff.md
  Desc: Documents Staff operations.
  Deps: None.
  Copyright (c) 2026 Andrés Trujillo [Mateus] @byUwUr
-->

Use the application origin for staff work. Each operator has a personal login. The shared beta code, application key or upload grant supplies file-host access only.

## First login and emergency recovery

1. Install the locked Composer dependencies and run the migrations. Configure TLS, the separate content host, private PHP session storage and a correctly synchronized server clock.
2. Generate a 32-byte random key for `MFA_KEY`, base64-encoded. Run `php -r 'echo base64_encode(random_bytes(32)), PHP_EOL;'` in a private terminal. Store the key in the private application environment. Keep a separately secured recovery copy. Losing it breaks authentication for enrolled staff.
3. Pipe a new 12–72 byte password from a password manager into `php bin/staff.php bootstrap LOGIN`. The command reads one line from standard input. On Bash, an interactive example is below. The first-superuser command works once.
4. Open `/login` on the application origin. Enter the password, copy the displayed setup key into an authenticator and verify its six-digit code. Save the eight single-use recovery codes in a password manager. Enrollment and recovery codes appear only during the active session.
5. To add staff, select **Staff**, then **Invite staff**. Choose moderator or superuser. Share the one-time link privately. It expires in 24 hours. The recipient chooses a unique login and password and enrolls MFA. Opening the link alone leaves it usable.

```bash
read -rs -p 'New staff password: ' staff_password
echo
printf '%s\n' "$staff_password" | php bin/staff.php bootstrap operator
unset staff_password
```

For personal recovery, enter an unused recovery code instead of the authenticator code at the MFA challenge. Under **Account security**, the operator can replace their password or authenticator with a fresh password-and-factor check. A successful password change invalidates existing logins. A completed authenticator replacement invalidates old factors and issues fresh recovery codes. A TOTP already used for login cannot be reused to reauthenticate in the same time step.

For an inaccessible superuser, an authorized infrastructure owner can replace `bootstrap` with `recover` in the command above. Recovery records a local-operator audit event, invalidates previous sessions, recovery codes, previews and pending invitations issued by that superuser, and requires fresh MFA enrollment. Run this only after verifying the operator through an independent trusted channel. The web dashboard cannot reset another superuser.

## Permissions

| Area | Moderator | Superuser |
| --- | --- | --- |
| Overview, reports, files | Inspect metadata, deliberately request a preview, annotate, assign, recommend, escalate, mark duplicate or dismiss | Same |
| Temporary restriction | Available only with the explicit quarantine permission | Quarantine and restore within retention |
| Destructive actions and preservation | — | Delete, place or release a reviewed legal hold |
| Restricted case data | — | Reveal one report contact or export a minimal case record with an audited reason |
| App and upload access | — | Set app origins and budgets, enable or disable applications, issue, rotate or revoke upload credentials |
| Staff | — | Invite either role, manage moderators |
| Audit, limits, operations | — | Search audit records, inspect jobs and update admission settings |

Each management request targets one record. Role and target permissions are checked in the mutation transaction. Staff cannot disable, delete, demote, revoke sessions for or reset credentials of another superuser. These safeguards also keep the last superuser protected from web management. Application disablement revokes existing access keys. Re-enabling it requires issuing new keys.

A file preview is an explicit, file-specific bearer URL on the isolated content host. It expires within one minute, requires continued staff eligibility and returns `Cache-Control: no-store`. Logging out revokes previews from that session. Reviews neither refresh file expiry nor unpack or embed suspect files in the dashboard. Legal holds prevent ordinary preview and public delivery. Evidence handling remains under the operator's separate, documented authority.

Overview totals aggregate public read requests and response body bytes admitted by the content gateway. HEAD and 304 requests contribute zero body bytes. An interrupted transfer can deliver fewer bytes than were admitted. Use host traffic measurements for egress and billing.

Configuration changes to retention apply to future upload operations. Published files keep their snapshots. Upload pause and operational caps take effect on subsequent admissions, including an outstanding grant presented after a change. A reservation already admitted may complete. New caps do not erase charges or revoke published files. Operator identity, contacts, privacy schedules and infrastructure secrets come from private environment configuration. The settings view displays effective contact and privacy-retention values. Shortening a privacy schedule can redact existing records during the next cleanup. Review these schedules against actual operator obligations before opening the service.

## Beta access and capacity

In **Apps & access**, use **Replace shared beta code** to create or replace the sole reusable code, then copy it from the issuance dialog. The Credentials list supports rotation and revocation. Each change invalidates affected outstanding upload grants. Staff invitations remain separate. The seeded stream.html and stream.fgc entries need a server key only for approved retention.

In **Apps & access** or **Settings & operations**, choose **Change beta stage** and enter a reason. A fresh installation starts closed with no working code. Opening beta immediately allows ordinary grants from any source with no credential. Existing files and rolling IP charges keep their original policies. The capacity panel shows the UTC month, estimated bytes, pause level and reason. Use **Resume service** after checking the limiting resource. Privileged changes require a recent MFA verification.

## Session protocol

All endpoints use the application origin and return the standard JSON envelope. Send JSON objects to POST endpoints. Use the host-only HttpOnly session cookie and the latest `data.csrf` in `X-CSRF-Token`. Preserve `SameSite=Strict`, secure production cookies and `Cache-Control: no-store`. Avoid request/response-body logs. Use a private PHP session directory outside all document roots, regular garbage collection and permissions restricted to the staff application process.

| Request | Fields or result |
| --- | --- |
| GET `/staff-api/session` | Returns `csrf`, `stage` and active user permissions. Pending enrollment also receives the setup seed. |
| POST `/staff-api/login` | `login`, `password`. Returns pending enrollment or challenge. |
| POST `/staff-api/accept` | `token`, `login`, `password`. Use the dedicated invitation page and submit the fragment token in the body. |
| POST `/staff-api/mfa` | `code` with six digits or one unused 24-character recovery code. Successful enrollment returns `recovery_codes`. |
| POST `/staff-api/reauthenticate` | `password`, `code`. Establishes a fresh five-minute window for sensitive actions. |
| POST `/staff-api/logout` | Empty object. Reopen the session endpoint before logging in again. |
| GET `/staff-api/overview`, `reports`, `files`, `apps`, `keys`, `staff`, `invitations`, `audit`, `settings` | Read role-permitted dashboard data. Lists accept bounded `q` and `page`, with at most 50 rows per page. |
| GET `/staff-api/case?id=…`, `/staff-api/file?id=…` | Bounded linked reports and case/file history. Reporter contact and private storage keys are excluded. |
| POST `/staff-api/action` | The dashboard sends the action, target and required fields. Moderation requires a reason. Keys and invitation URLs appear only when issued. |

Pending authentication expires after five minutes. Active sessions expire after 30 minutes idle or one hour from MFA verification. Server-side checks re-read active status and the account security version on each protected read and mutation. Staff writes enforce same-origin and CSRF checks. Raw delivery never starts a staff session. Invalid credentials return a generic 401, insufficient authority returns 403, and throttling returns 429 with `Retry-After`.

## Integration checks

With installed dependencies, enable `FH_TEST_DATABASES=1` and run `php __tests__/staff.php`. This CLI-only suite creates and removes its own uniquely named database and private temporary files. The configured local database account needs permission to create and drop that test database. The suite uses real CLI migrations, real MFA, two-factor recovery and real HTTP entry points on an ephemeral loopback port.

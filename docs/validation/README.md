# Validation record

<!--
  File: docs/validation/README.md
  Desc: Documents Validation record.
  Deps: None.
  Copyright (c) 2026 Andrés Trujillo [Mateus] @byUwUr
-->

Executed locally on 25 November 2026. The Windows suites used PHP 8.4.15 with MySQL 8.4.7 and PHP 8.3.28 with MariaDB 11.4.9 for HTTP. Staff and encrypted backup tests used PHP 8.4.15 on both database engines. The Linux ingress run used Ubuntu 24.04.4, Nginx 1.24.0, PHP-FPM 8.3.6 and MariaDB 10.11.14. Other versions were Node 26.5.0, SPA.php v20.18 (b4aa351), Chrome 158.0.8127.37, Playwright 1.63.0, axe-core 4.10.3 and OBS Studio 33.0.3.

| Requirement | Result | Implementation and executed evidence |
| --- | --- | --- |
| 1. Upload authorization | PASS | app/grants.php and app/public-api.php. integration.mjs checked both stages, shared-code rotation, app-key revocation, forged client fields, opaque and new origins, grant expiry, separate result authority and cookie isolation. |
| 2. Staff | PASS | app/staff.php and bin/staff.php. staff.php passed 176 assertions on each database, covering MFA, CSRF, session and invitation replay, moderator limits, protected peers, CLI recovery, beta management and read-first resumption. |
| 3. Original bytes | PASS | app/payload.php and app/gateway.php. integration.mjs compared 17 fixtures byte-for-byte, including empty, BOM encodings, split multibyte characters, invalid encodings, misleading extensions and exactly 8 MiB. An extra byte was rejected. |
| 4. Browser content boundaries | PASS | browser.mjs opened raw text and SVG, checked a gradient, mask and embedded-image pixels, checked external loads and verified a private preview and a quoted filename. |
| 5. Quotas and concurrency | PASS | app/grants.php and app/payload.php. Two independent workers competed for the last quota slot. Four 8 MiB files exhausted one IP across ordinary and approved tiers. Tests covered mapped IPv4, a separate IP on the same code, failed and expired reservations, deletion, replay and owner isolation. |
| 6. File lifecycle | PASS | app/gateway.php and bin/maintenance.php. SQL row locks exercised competing reads and cleanup, retention snapshots, hard and idle expiry and excluded requests. Staff and operations tests covered restriction, restore, holds and missing payloads. |
| 7. Delivery | PASS | public/index.php, ingress.py and integration.mjs. TLS round trips, Range and ETag revalidation, private path denial, malformed multipart rejection, two distinct origins and credentialless CORS. routing.mjs also passed on the Apache 2.4.65 WAMP checkout mount. |
| 8. Operations and recovery | PASS | app/capacity.php, bin/traffic.php, maintenance, backup and restore commands. Tests crossed both persisted pause thresholds, stopped an in-flight upload before publication, rejected a read without a hit, continued deletion/reporting/cleanup, rolled the month and resumed through staff authorization. Both DB engines passed encrypted restore with post-backup deletion and hold checks. Linux ingress forced a write failure and retried the same grant. Operations also recovered from an unlink failure, overlapping jobs and a missing object. The HTTP suite exercised an unavailable database. |
| 9. UI and accessibility | PASS | public/assets and browser.mjs. Chrome exercised native picker/drop, progress, retry, cancellation after commit, URL copy, receipt export, staff review and SPA navigation. Targeted axe checks reported zero violations on light and dark upload views and dark staff overview. Keyboard, mobile reflow, focus, 200% zoom, languages and reduced motion were exercised. [Dark upload](upload-dark.png) · [Light upload](upload-light.png) · [Mobile](upload-mobile.png) · [Dashboard](staff-overview.png) |
| 10. Clients and OBS | PASS | examples/public-client.mjs and examples/upload.php. A separate loopback page used the SDK from a new origin. The Node/Wails-style client and PHP CLI each published and retrieved exact bytes. A real portable OBS Browser Source decoded an uploaded SVG and returned its expected RGBA pixel through cross-origin canvas. |
| Existing installation | PASS | Migration 004 and FH_UPGRADE_TEST. A file published under the earlier schema kept its URL, receipt, result ticket and historical mapped-IP charge. An old personal code could no longer issue grants. |
| Source and dependencies | PASS | Authored PHP and JS syntax checks, Composer validation and platform checks. |
| Production environment | NOT RUN | Actual VPS capacity, provider metering, off-server backup retrieval, urgent email delivery and operator legal review need the deployment environment. Screen-reader testing, additional browser engines and a native Wails build remain unverified. |

The operator journey used a new test database, the staff CLI and the real dashboard. It exercised enrollment, shared beta access, receipt export and reconciliation, case escalation, quarantine and restoration, capability deletion, scheduled cleanup and opening beta. Chrome then uploaded from both the public workspace and a separate client origin without a code.

### Local capacity observation

Two PHP workers on a Windows development machine with 31.3 GiB RAM and about 103 GiB free disk uploaded four 8 MiB files in 2.84–2.92 seconds in a paired MySQL/MariaDB run (11.0–11.3 MiB/s). Near the transfer reserve, competing 8 MiB reads produced one full response and one 503 in 44–74 ms. The suites ran concurrently on the development machine. The selected 0.5 GB VPS requires its own measurements.

## Reproduce

Follow the [setup instructions](../../README.md) to initialize SPA.php and Composer. PHP 8.3+ and a local database user with create/drop privileges are required. Use Node 22+ for the JavaScript harness. These commands use a dedicated loopback database account; passwords can be supplied through private environment variables.

```sh
TEST_DB_USER=your_test_user node __tests__/integration.mjs
FH_UPGRADE_TEST=1 TEST_DB_USER=your_test_user node __tests__/integration.mjs
FH_TEST_DATABASES=1 DB_USER=your_test_user php __tests__/staff.php
FH_TEST_DB_USER=your_test_user FH_TEST_BASH=/bin/bash php __tests__/operations.php
FH_BROWSER_TEST=1 TEST_DB_USER=your_test_user BROWSER_CHANNEL=chrome \
  PLAYWRIGHT_MODULE=/path/to/playwright AXE_SCRIPT=/path/to/axe.min.js node __tests__/integration.mjs
```

On Linux, install Nginx, PHP-FPM with the application extensions, Python 3, curl and OpenSSL. As an unprivileged OS user with a loopback test DB account, run `TEST_DB_USER=your_test_user python3 __tests__/ingress.py`. The harness adapts the shipped configuration to ephemeral ports, a test certificate, a private socket and throwaway storage. Override PHP_FPM_BIN, NGINX_BIN, PHP_BINARY or FASTCGI_PARAMS for a nonstandard installation.

The operations backup drill uses Bash, GnuPG and matching SQL dump/import clients. Configure `DUMP_BIN` and `SQL_BIN` if the client commands need explicit paths. Export screenshots only when requested by setting `FH_SCREENSHOTS` to an existing output directory. For Windows OBS, set `FH_OBS_TEST=1`, `TEST_DB_USER` and `OBS_INSTALL_DIR`, then run `node __tests__/integration.mjs`. The test creates and removes a temporary portable runtime, database and scene.

## Deployment checks

Repeat the TLS ingress and encrypted restore drill on the actual hosting configuration. Verify off-server retrieval, scheduler execution and monitoring, access-log retention and urgent notification delivery using a controlled recipient. Screen reader testing, other browser engines, public Internet load, billing and operator legal review remain outstanding.

For a manual OBS check, upload a harmless image and open the returned URL in a new Browser Source. Verify the image, refresh it, inspect the file's last-hit time, delete it using its receipt and refresh again. An already visible cached frame can outlive public availability.

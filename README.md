# files.host

<!--
  File: README.md
  Desc: Introduces files.host and documents its usage and setup.
  Deps: None.
  Copyright (c) 2026 Andrés Trujillo [Mateus] @byUwUr
-->

File hosting made easy: with love, and PHP.

Temporary raw file hosting from any website, desktop app or API client. Closed beta requires one shared upload code. Open beta accepts uploads without a code or account. The English/Spanish workspace accepts a file picker or drag and drop, shows upload progress and produces a direct URL plus an independent private deletion receipt. There is no public file index. The staff workspace handles reports, access credentials and operations.

![files.host upload workspace](docs/validation/upload-dark.png)

## Install

For a WAMP checkout, initialize the submodule with `git submodule update --init` and open `http://localhost/files.host/`. With both origins unset, the loopback workspace opens in preview mode. The steps below enable uploads, raw delivery and staff access.

Use PHP 8.3+ with mysqli/mysqlnd, fileinfo, XMLReader, iconv, sodium, sessions and Composer. The database must support InnoDB transactions. Local checks covered PHP 8.3.6, 8.3.28 and 8.4.15, MySQL 8.4.7 and MariaDB 10.11.14 and 11.4.9. The app pins SPA.php v20.18.

1. Run `git submodule update --init`, `composer install --no-dev` and `composer check-platform-reqs` in the repository.
2. Create an empty utf8mb4 database and provision a migration account and a restricted runtime account. Copy `.env.example` to a private configuration file. Set `FILES_HOST_ENV` to its absolute path, or use `.env` at the checkout root. Process environment variables take precedence. Choose two distinct HTTPS hostnames, preferably on different registrable domains.
3. Generate separate random keys using `openssl rand -hex 32` for APP_KEY and `openssl rand -base64 32` for MFA_KEY. Supply DB settings. Create the private payload directory and a separate protected directory containing an empty recovery journal. Keep both outside the checkout and all web roots. Create the empty journal only on first installation.
4. With the migration account, run `php bin/migrate.php`. Switch to the runtime credentials, then run `php bin/check.php`. Reapplying unchanged migrations is safe.
5. Bootstrap the first superuser locally. Pipe a password of 12 to 72 bytes from a password manager or hidden prompt into `php bin/staff.php bootstrap LOGIN`. Sign in at `/login`, enroll an authenticator and save the single-use recovery codes. In **Apps & access**, choose **Replace shared beta code** and save the displayed code. In **Settings & operations**, use **Change beta stage** to open or close public admission. Only a verified server credential can authorize the extended retention tier. [Staff guide](docs/staff.md)
6. Point both virtual hosts at **public/**. Use the provided server and PHP-FPM configuration, configure TLS, and schedule cleanup every 15 minutes. Only the front controller dispatches raw content. Shut off shared caching and sensitive request logging. [Deployment, backup and restore](docs/operations.md)

For loopback development, configure `LOCAL_HTTP=1`, `APP_ORIGIN=http://127.0.0.1:8180` and `CONTENT_ORIGIN=http://localhost:8181`. Start each command in its own terminal from this checkout. Distinct hostnames keep host-only staff cookies off the raw origin even though both resolve locally.

```sh
php -d display_errors=0 -d post_max_size=9M -d upload_max_filesize=8M -d max_multipart_body_parts=2 -S 127.0.0.1:8180 -t public public/index.php
php -d display_errors=0 -S 127.0.0.1:8181 -t public public/index.php
```

For an existing installation, back up SQL and the recovery journal, put admission offline, apply migration 004 and issue a new shared code. Historical personal codes cannot authorize new uploads. Clients must now send the private owner capability when issuing a grant. Existing file URLs, receipts and rolling IP charges remain valid. Review explicit limit overrides, including any saved bytes_per_day value. Legacy result tickets retain their original remaining window and issuer checks.

## Request paths

Run `node __tests__/routing.mjs` to start a temporary PHP preview and test the routes without a database. To browse the preview, leave both origins unset, run `php -S 127.0.0.1:8180 -t public public/index.php`, and open `http://127.0.0.1:8180/`. To check a running WAMP preview, run `node __tests__/routing.mjs http://localhost/files.host/`.

| Request | Where to make the change |
| --- | --- |
| App pages such as `/upload` and `/es/help` | Register the page in [_routes.php](_routes.php). [home.php](home.php) loads the SPA.php router for both languages. |
| Page and sidebar fragments | Add the template in [views/](views/) and require its local `_common.php` for route validation and staff access checks. |
| Public upload API at `/api/v1/*` | [app/public-api.php](app/public-api.php) handles JSON requests and multipart uploads. |
| Staff requests at `/staff-api/*` | [app/staff.php](app/staff.php) handles sessions, CSRF and permissions. |
| Raw-host requests at `/f/{id}` and `/preview/{id}/{token}` | [app/gateway.php](app/gateway.php) checks access and streams the file. |

[public/index.php](public/index.php) checks the origin and resolves the checkout mount before dispatch. PHP includes resolve from the repository. Browser requests use `bySPA.buildRequestURL()` so the same UI works under `/files.host/` and at the root of a VPS virtual host.

## Limits and retention

| Default | Value |
| --- | --- |
| Maximum original file | 8 MiB (8,388,608 bytes), including empty files |
| Per public IP across all clients | 32 MiB and 256 successful files per rolling 24 hours |
| Upload attempts and concurrency | 10 per minute and 2 pending uploads per public IP |
| Grant and result lookup | 5 minutes to publish, 24 hours from the initial operation to reconcile |
| Inactivity deadline | 7 days from publication or last qualifying request |
| Absolute deadline | 30 days for public uploads, up to 360 days from publication for an approved app |

The first deadline reached ends availability immediately. Successful external GET, HEAD, valid 206 range delivery and 304 revalidation reaching the gateway refresh inactivity. OPTIONS, errors, private reviews and maintenance reads do not. A continuously displayed OBS source may make no further request. Keep your own copy. Ordinary payloads are excluded from backups and their loss may be permanent.

Rolling charges survive deletion. Reservations count toward byte, count and concurrency limits. Application and global budgets add ceilings. Disk, memory and monthly transfer reserves pause uploads first. The transfer reserve also pauses new public reads with HTTP 503. Ordinary downloads require no account or personal read quota. Transfers already admitted may finish after removal. See the [schema and transaction model](docs/schema.md).

## API and file delivery

The client calls files.host directly to obtain a five-minute grant. It creates its own operation capability and independent deletion secret. Only the deletion verifier leaves the client during upload. A trusted app server may request longer retention with its scoped credential. Every client shares its public IP’s rolling allowance.

SHA-256 and file length cover the original bytes. ASCII, valid UTF-8 and recognized UTF-16/32 BOM text are served as plain text with their charset. SVG must parse without a DTD or processing instructions. The streaming parser accepts up to 50,000 XML nodes and a depth of 128. More complex documents remain available as text. The isolated origin serves it with a sandbox CSP allowing self-contained styles and data images. Known media are classified with fileinfo and image inspection. Uncertain binary files download as octet-stream. No archive extraction, conversion or automated content-recognition service runs.

Read the [API contract in English](docs/api.md) or [Spanish](docs/api.es.md), including the curl, PHP, stream.HTML and stream.FGC examples. [Browser and Wails client](examples/public-client.mjs) · [PHP uploader](examples/upload.php)

## Operations and validation

The [deployment workflow](.github/workflows/deploy-ftp.yml) tests pull requests and deploys validated changes on `main` over FTPS. Set `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` and `FTP_DIR` in the GitHub `production` environment. `FTP_PORT` defaults to 21. Point `FTP_DIR` at the application directory above the public web root. Provision the private environment and database on the host. Server templates live in [.github/deploy](.github/deploy), and operator commands live in [bin](bin).

The target is the Linux Lightsail public-IPv4 $5 base plan. The runbook covers sizing, transfer thresholds, monthly reconciliation and growth. Use it before enabling public traffic. Complete the brand and operator identity, abuse/legal contacts, urgent coverage, trusted proxy and origin policies, disk and traffic budgets, backup destination, and reviewed retention schedules. Review the editable [English](docs/legal/en.md) and [Spanish](docs/legal/es.md) policies for the actual service and jurisdiction. MIT covers software reuse.

The local integration suites create disposable databases and private storage. Use an account authorized to create/drop uniquely named databases on loopback. Each suite documents its environment variables. For Bash the core commands are:

```sh
TEST_DB_USER=your_test_user node __tests__/integration.mjs
FH_TEST_DATABASES=1 DB_USER=your_test_user php __tests__/staff.php
FH_TEST_DB_USER=your_test_user php __tests__/operations.php
FH_BROWSER_TEST=1 TEST_DB_USER=your_test_user node __tests__/integration.mjs
```

Use a private process environment for database passwords. The browser suite requires Playwright, Chrome/Chromium and axe-core available on the test machine. See [validation evidence and manual checks](docs/validation/README.md).

BONYUR · [@byUwUr](https://byuwur.co/) · [Source](https://github.com/byuwur/files.host) · [MIT license](LICENSE)

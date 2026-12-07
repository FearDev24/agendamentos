# Testing

## Commands

With PHP 8.x and a configured development database:

```bash
php database/migrate.php --status
php tests/TestRunner.php
```

The phase protocol requires exercising success and failure paths, cleaning demo data, and recording the observed result. Use `docs/PLANO.md` as the acceptance checklist.

## Audit result — 2026-12-07

The local XAMPP PHP 8.0.30 CLI and a temporary MariaDB 10.4.32 development database were used. No production credentials, SMTP account or payment gateway was involved.

```text
PHP lint: 582 files, 0 failures
Migrations: 7 applied, 0 pending
teste_fase2.php: 113/113
teste_fase3.php: 151/151
teste_fase8.php: 208/208
teste_fase9.php: 162/162
```

The phase suites were run against a loopback-only PHP server with the documented local URL. The warnings about session configuration are non-fatal CLI/server warnings. The workflow `.github/workflows/php-lint.yml` remains a syntax gate, not a replacement for database and browser acceptance tests.

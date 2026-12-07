# Testing

## Commands

With PHP 8.x and a configured development database:

```bash
php database/migrate.php --status
php tests/TestRunner.php
```

The phase protocol requires exercising success and failure paths, cleaning demo data, and recording the observed result. Use `docs/PLANO.md` as the acceptance checklist.

## Audit result — 2026-12-07

The repository was inspected and its documented test commands were identified, but PHP was not installed in the audit environment. Therefore no PHP syntax, database, HTTP or browser test is marked as rerun here.

The new workflow `.github/workflows/php-lint.yml` runs `php -l` on non-vendor PHP files in GitHub Actions. It is a syntax gate, not a replacement for database and browser acceptance tests.

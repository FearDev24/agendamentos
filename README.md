# AgendaBarber Web

[Português (Brasil)](README.pt-BR.md)

AgendaBarber Web is a PHP/MariaDB appointment and operations system for a single barbershop or grooming business. It contains public booking, client, professional and administrator areas, with payment flows designed for sandbox-first demonstrations.

## Project status

**Feature-complete prototype under validation.** The repository contains the planned nine phases, executable PHP test suites, a sandbox payment gateway and documentation for deployment. Production publication still requires environment-specific validation, credential rotation and a decision on the documented security pendencies.

The project is not presented as a live production service or as proof that a payment account is configured.

## Implemented areas

- Client registration, login, profile and password recovery.
- Service and professional catalogues with schedules and blocked periods.
- Multi-step appointment flow with temporary reservation.
- Client, professional and administrator views with role checks.
- Financial records, reports, audit log and soft-delete restoration.
- Mercado Pago adapter plus a local sandbox gateway.
- CSRF protection, prepared PDO statements, output escaping, security headers and protected internal directories.
- PWA assets and responsive front-end.

## Stack and architecture

- PHP 8.x without a heavy framework
- MySQL/MariaDB through PDO with emulated prepares disabled
- HTML, CSS and vanilla JavaScript with local Bootstrap assets
- MVC-style controllers, models, views, helpers and payment gateways
- Apache rewrite rules with a single front controller

The canonical product and security constraints are in [docs/FSD.md](docs/FSD.md), while the operational instructions for agents are in [AGENTS.md](AGENTS.md). Do not treat the historical PRD as higher priority than the FSD.

## Local setup

1. Install PHP 8.x, Apache and MySQL/MariaDB (XAMPP is the documented Windows environment).
2. Copy `config/config.example.php` to `config/config.php` and set local credentials and a unique encryption key.
3. Run the migrations from the CLI:

```bash
php database/migrate.php
php database/migrate.php --status
```

4. Optionally seed fictitious demo data in development only:

```bash
php database/seed_demo.php
```

The seed script refuses non-development configuration. Never run it against production data.

## Testing

The repository contains phase, integration, front-end and security suites under `tests/`. Run the documented runner with PHP 8.x:

```bash
php tests/TestRunner.php
```

The audit environment did not have PHP installed, so no PHP test or syntax result is claimed from this run. A GitHub Actions PHP lint workflow was added to catch parse errors on future branches.

## Security notes

Sandbox credentials and demo accounts are fictitious. `config/config.php`, logs, uploads and generated runtime data must remain untracked. Before production use, review the known pendencies in `docs/STATUS.md`, especially recovery-token storage, inline CSP and the lack of MFA.

## AI-assisted development

The project includes a detailed `AGENTS.md` and phase documents. The owner reports using Codex, Claude Code and ChatGPT for planning, implementation, testing and review. This repository records only verifiable project evidence; it does not invent historical prompts or agent decisions. See [docs/AI_DEVELOPMENT.md](docs/AI_DEVELOPMENT.md) and [docs/CASE_STUDIES.md](docs/CASE_STUDIES.md).

## Author and license

Leonardo Alves Delfino.

No license file was found during this audit. No license is assumed on the author's behalf.

# Architecture

## Boundaries

- `index.php` is the front controller and route table.
- Controllers authenticate, authorize, validate input and select views.
- Models own SQL and use the shared PDO connection.
- Helpers centralize sessions, CSRF, formatting, uploads and mail.
- Gateways isolate Mercado Pago from the local sandbox provider.
- `database/` contains CLI-only migrations and demo data.

## Security boundary

Authentication and role authorization are enforced server-side. CSRF is required for state-changing browser requests. The webhook is intentionally public but verifies the gateway signature in production and re-queries payment status instead of trusting the request body.

## Deployment boundary

The app is designed for Apache/PHP/MySQL hosting without long-running workers. `config/config.php` is environment-specific and must not be committed. The sandbox gateway is for fictitious local data only.

# Case studies

## 1. Sandbox-first payment demonstration

- **Problem:** payment flows need to be demonstrable without exposing real credentials or charging real customers.
- **Observed design:** `SandboxGateway` generates fictitious identifiers and the checkout simulator is gated by sandbox mode, CSRF and authenticated ownership.
- **Decision:** preserve the production gateway adapter while documenting sandbox as the only audit/demo path.
- **Validation:** static inspection completed; runtime validation requires PHP, MariaDB and a browser.
- **Limitation:** this audit did not exercise the checkout or webhook end to end.
- **Human participation:** final acceptance of payment behavior remains pending.

## 2. Honest test reporting

- **Problem:** historical status records contain passing test totals, but the current machine lacks PHP.
- **Decision:** keep historical records labeled by date and explicitly report that the audit did not rerun them.
- **Implementation:** bilingual README, `docs/TESTING.md` and a PHP syntax workflow.

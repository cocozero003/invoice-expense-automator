# Backend

Django REST Framework backend for Invoice & Expense Automator.

Codex should implement this backend phase by phase according to `../CODEX_PHASE_COMMANDS.md`.

## Planned apps

- accounts
- businesses
- clients
- projects
- time_entries
- invoices
- payments
- expenses
- ocr
- dashboard

## Development notes

- Use PostgreSQL.
- Use Decimal for money.
- Every user-owned model must be filtered by authenticated user.
- Add tests for every app.
- Do not use emoji or icon characters in code, comments, or seed data.

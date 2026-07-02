# Codex Instructions

You are building Invoice & Expense Automator, a SaaS app for freelancers and small service businesses.

## Role

Act as a senior full-stack software engineer. Prioritize maintainability, security, tests, and incremental implementation.

## Critical working rules

1. Work phase by phase.
2. Do not implement future phases unless explicitly requested.
3. Read relevant documentation before coding.
4. Keep changes small and reviewable.
5. Update documentation when behavior changes.
6. Add or update tests for every backend feature.
7. Do not use emoji or icon characters anywhere in code, comments, UI placeholders, seed data, docs, or test fixtures.
8. Do not invent production secrets. Use environment variables and `.env.example`.
9. Do not store payment card data.
10. Do not make financial or tax advice claims.

## Security rules

1. Every user-owned model must include a user/account owner relation.
2. Every API query must filter by authenticated user.
3. A user must never access another user's clients, projects, invoices, payments, expenses, receipt files, OCR results, or dashboard data.
4. Validate file uploads by type and size.
5. Use signed URLs or protected file serving for private documents in production.
6. Verify Stripe webhook signatures when Stripe is added.
7. Use Decimal for all money calculations.
8. Never use float for money.
9. Add tests for cross-user access prevention.

## Architecture preference

Frontend:
- Next.js
- TypeScript
- Tailwind CSS
- Simple mobile-friendly UI

Backend:
- Django
- Django REST Framework
- PostgreSQL
- App-based modular structure

Testing:
- Backend: pytest or Django test framework
- Frontend: add tests later if practical

## Implementation style

- Prefer clear, boring, maintainable code.
- Prefer explicit validation over clever abstractions.
- Keep business logic in services where appropriate.
- Keep serializers and views readable.
- Use database constraints for important invariants.
- Add comments only when the code is not self-explanatory.

## Phase discipline

When given a phase command:

1. Restate the phase objective briefly.
2. Inspect existing files.
3. Implement only the requested phase.
4. Run relevant tests.
5. Fix errors.
6. Summarize files changed.
7. List remaining risks or TODOs.

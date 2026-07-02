# Invoice & Expense Automator

A GitHub-style starter project for a mobile-friendly SaaS web app that helps freelancers and small service businesses turn work hours and receipts into invoices, payment reminders, and expense records.

## Product goal

Build the fastest simple workflow for a freelancer to:

1. Create clients and projects
2. Log billable hours
3. Generate professional PDF invoices
4. Send invoices and overdue reminders
5. Record payments
6. Upload receipts
7. Extract expense data with OCR
8. View income, receivables, and expense summaries

## Recommended MVP sequence

Do not build everything at once. Use Codex phase by phase.

1. Project foundation
2. Authentication and business profile
3. Clients and projects
4. Time entries
5. Invoice calculation and PDF generation
6. Invoice emailing and reminders
7. Manual expenses and receipt upload
8. OCR receipt extraction
9. Dashboard and reports
10. Stripe payment links
11. Security hardening and deployment

## Proposed tech stack

- Frontend: Next.js, TypeScript, Tailwind CSS
- Backend: Django REST Framework
- Database: PostgreSQL
- Background jobs: Celery or Django-Q, added later
- PDF generation: HTML template plus WeasyPrint or Playwright/Puppeteer
- OCR: Tesseract for MVP, replaceable with Google Vision or AWS Textract later
- Email: Postmark, SendGrid, Amazon SES, or SMTP
- Payments: Stripe payment links and webhooks
- Storage: local storage for development, S3/R2-compatible storage for production

## Repo structure

```text
invoice-expense-automator/
  README.md
  PROJECT_BRIEF.md
  MVP_SPEC.md
  ROADMAP.md
  CODEX_INSTRUCTIONS.md
  CODEX_PHASE_COMMANDS.md
  API_SPEC.md
  DATABASE_SCHEMA.md
  SECURITY_CHECKLIST.md
  TESTING_PLAN.md
  DEPLOYMENT_PLAN.md
  .env.example
  .gitignore
  docker-compose.yml
  backend/
  frontend/
  docs/
  .github/
```

## How to use this repository with Codex

1. Upload this repository to GitHub.
2. Open the repository in Codex.
3. Ask Codex to read `CODEX_INSTRUCTIONS.md`, `MVP_SPEC.md`, `DATABASE_SCHEMA.md`, and `API_SPEC.md`.
4. Give Codex one phase command from `CODEX_PHASE_COMMANDS.md`.
5. Review the diff.
6. Run tests.
7. Commit only after the phase works.

## Non-negotiable engineering rules

- Build one phase at a time.
- Every data model must belong to the authenticated user.
- Never allow cross-user access.
- Use Decimal for money.
- Never store payment card details.
- Do not trust OCR output without user confirmation.
- Add tests for each backend feature.
- Do not use emoji or icon characters in code, comments, placeholder text, or UI copy.

# Codex Phase Commands

Use these commands one at a time. Do not paste all commands at once.

## Before starting

```text
Read README.md, PROJECT_BRIEF.md, MVP_SPEC.md, CODEX_INSTRUCTIONS.md, DATABASE_SCHEMA.md, API_SPEC.md, SECURITY_CHECKLIST.md, and ROADMAP.md.

Confirm the current repository state and identify which phase should be implemented next. Do not change files yet. Summarize the recommended next phase and the files you expect to modify.
```

## Phase 1 command: Project foundation

```text
Act as a senior full-stack software engineer.

Implement Phase 1 only: project foundation.

Use the existing repository documentation as the source of truth.

Create or complete:
1. Django REST Framework backend project in /backend
2. Next.js TypeScript frontend in /frontend
3. PostgreSQL configuration
4. Docker Compose for frontend, backend, and postgres
5. .env.example files for root, backend, and frontend if needed
6. Basic health check endpoint on backend
7. Basic frontend home page
8. README setup instructions

Rules:
- Do not implement authentication yet unless needed only for scaffolding.
- Do not implement invoices, clients, expenses, OCR, Stripe, or dashboard yet.
- Do not use emoji or icon characters.
- Keep setup simple and runnable.

After implementation:
1. Run the available backend and frontend checks.
2. Fix errors.
3. Summarize changed files.
4. Tell me exact commands to run locally.
```

## Phase 2 command: Authentication and business profile

```text
Act as a senior backend and frontend engineer.

Implement Phase 2 only: authentication and business profile.

Build:
1. User registration
2. Login and logout
3. Current user endpoint
4. Protected API pattern
5. BusinessProfile model linked to user
6. Business profile serializer and API endpoints
7. Basic frontend login/register pages
8. Protected dashboard shell
9. Business profile settings page
10. Tests for authentication and profile ownership

Rules:
- Every business profile must belong to one authenticated user.
- Users must never access another user's profile.
- Use environment variables for secrets.
- Do not implement clients, projects, invoices, expenses, OCR, or Stripe.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Update README if setup changed.
4. Summarize changed files and risks.
```

## Phase 3 command: Clients and projects

```text
Act as a senior full-stack engineer.

Implement Phase 3 only: clients and projects.

Build backend:
1. Client model linked to user
2. Project model linked to user and client
3. Serializers
4. Viewsets or API views
5. Permissions and query filtering by authenticated user
6. Tests for CRUD and cross-user access prevention

Build frontend:
1. Clients list page
2. Create client page/form
3. Edit client page/form
4. Client detail page
5. Projects list page
6. Create project page/form
7. Edit project page/form
8. Project detail page

Rules:
- Users must never access another user's clients or projects.
- Do not implement time entries, invoices, expenses, OCR, or Stripe.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files.
```

## Phase 4 command: Time entries

```text
Act as a senior full-stack engineer.

Implement Phase 4 only: time entries.

Build backend:
1. TimeEntry model linked to user, client, and project
2. Fields: date, description, hours, hourly_rate, is_billable, is_invoiced, invoice reference nullable for later
3. Serializer and API endpoints
4. Validation that project and client belong to the authenticated user
5. Tests for CRUD, validation, and cross-user access prevention

Build frontend:
1. Time entries list page
2. Create/edit time entry form
3. Filter by project/client/date if simple
4. Display billable and invoiced status

Rules:
- Use Decimal for hours and hourly_rate where appropriate.
- Do not implement invoice generation yet.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files.
```

## Phase 5 command: Invoice engine and PDF generation

```text
Act as a senior full-stack engineer specializing in financial SaaS.

Implement Phase 5 only: invoice engine and PDF generation.

Build backend:
1. Invoice model linked to user and client
2. InvoiceItem model linked to invoice
3. Invoice status choices: draft, sent, overdue, partially_paid, paid, cancelled
4. Unique invoice number generation per user, format INV-YYYY-0001
5. Invoice calculation service using Decimal only
6. Endpoint to create invoice from uninvoiced billable time entries
7. Endpoint to add manual invoice items
8. Endpoint to generate PDF invoice
9. Store generated PDF path or file reference
10. Mark included time entries as invoiced
11. Tests for money calculations, invoice number uniqueness, ownership, and duplicate prevention

Build frontend:
1. Invoices list page
2. Invoice detail page
3. Create invoice from time entries flow
4. Manual invoice item form
5. PDF preview or download link

Rules:
- Never use float for money.
- Do not allow cross-user time entries, clients, invoice items, or invoices.
- Do not implement email, OCR, Stripe, or dashboard yet.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files and financial calculation assumptions.
```

## Phase 6 command: Email invoices and reminders

```text
Act as a senior backend engineer.

Implement Phase 6 only: email invoices and reminders.

Build:
1. EmailLog model linked to user and invoice
2. Email provider abstraction using environment variables
3. Send invoice endpoint
4. Send reminder endpoint
5. Invoice email template
6. Polite overdue reminder template
7. Attach or link generated invoice PDF
8. Update invoice status to sent when invoice is sent
9. Tests using mocked email provider

Rules:
- Do not send real emails in tests.
- Users must not send another user's invoice.
- Avoid legal threats or aggressive collection language.
- Do not implement automatic scheduled reminders yet.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files.
```

## Phase 7 command: Manual expenses and receipt upload

```text
Act as a senior full-stack engineer.

Implement Phase 7 only: manual expenses and receipt upload.

Build backend:
1. Expense model linked to user and optional project
2. Fields: vendor, date, category, description, amount, tax_amount, currency, receipt_file, status
3. Receipt upload endpoint
4. File type and file size validation
5. Protected file ownership logic
6. Expense CRUD tests and upload validation tests

Build frontend:
1. Expenses list page
2. Create/edit expense form
3. Receipt upload control
4. Expense detail page showing receipt file link if available

Rules:
- Use Decimal for amount and tax_amount.
- Receipt files are private user data.
- Do not implement OCR yet.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files.
```

## Phase 8 command: OCR receipt extraction

```text
Act as a senior AI application engineer.

Implement Phase 8 only: OCR receipt extraction.

Build backend:
1. ReceiptOCRResult model linked to user and expense or uploaded receipt
2. OCR service abstraction
3. Tesseract OCR implementation for local development
4. Parser to extract vendor, date, total amount, tax amount, currency, and raw text
5. OCR endpoint for uploaded receipt
6. OCR review/confirm endpoint
7. Tests using sample OCR text fixtures

Build frontend:
1. Receipt OCR upload/review screen
2. Display extracted fields and raw OCR text
3. Allow user correction before saving expense

Rules:
- Never auto-save OCR output as final expense without user confirmation.
- Store raw OCR text for debugging.
- Add confidence score when possible.
- Keep OCR provider replaceable later.
- Do not implement Stripe or accounting integrations.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files and OCR limitations.
```

## Phase 9 command: Dashboard and reports

```text
Act as a product-focused full-stack engineer.

Implement Phase 9 only: dashboard and reports.

Build backend:
1. Dashboard summary endpoint
2. Total unpaid invoices
3. Total overdue invoices
4. Paid this month
5. Expenses this month
6. Estimated net income this month
7. Recent invoices
8. Recent expenses
9. Expenses by category
10. Monthly income versus expenses if simple
11. Tests for dashboard calculations and user isolation

Build frontend:
1. Dashboard cards
2. Recent invoices table
3. Recent expenses table
4. Simple expense category breakdown
5. Simple monthly income/expense view

Rules:
- Use only authenticated user's data.
- Keep calculations simple and transparent.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files.
```

## Phase 10 command: Stripe payment links

```text
Act as a senior payment integration engineer.

Implement Phase 10 only: Stripe payment links.

Build:
1. Stripe configuration through environment variables
2. Endpoint to create payment link for an invoice
3. Save payment link on invoice
4. Add payment link to invoice email context
5. Stripe webhook endpoint
6. Webhook signature verification
7. Payment record creation from successful payment event
8. Invoice status update after payment
9. Idempotency handling for duplicate webhook events
10. Tests with mocked Stripe API and mocked webhook events

Rules:
- Never store card details.
- Verify webhook signatures.
- Users must not create payment links for another user's invoice.
- Do not implement subscriptions yet.
- Do not use emoji or icon characters.

After implementation:
1. Run tests.
2. Fix errors.
3. Summarize changed files and required Stripe environment variables.
```

## Phase 11 command: Security hardening and beta deployment

```text
Act as a senior security-focused software engineer.

Implement Phase 11 only: security hardening and beta deployment preparation.

Review and improve:
1. Cross-user access protection
2. File upload validation
3. Private receipt and invoice file access
4. Secret management
5. HTTPS production settings
6. CORS and CSRF settings
7. Rate limiting strategy
8. Stripe webhook security
9. Error logging
10. Database backup notes
11. Deployment documentation

Add:
1. Security tests where missing
2. Production checklist
3. Updated DEPLOYMENT_PLAN.md

Rules:
- Do not add major new product features.
- Do not use emoji or icon characters.

After implementation:
1. Run all tests.
2. Fix errors.
3. Summarize security improvements and remaining risks.
```

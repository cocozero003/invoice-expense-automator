# Roadmap

## Phase 1: Project foundation

Outcome: Local development environment and basic app skeleton.

Tasks:
- Create Django REST backend
- Create Next.js frontend
- Configure Docker Compose
- Configure PostgreSQL
- Add environment examples
- Add basic README setup

## Phase 2: Authentication and business profile

Outcome: Users can register, login, and configure business settings.

Tasks:
- User model or standard auth setup
- Token/session authentication
- Business profile model
- Business profile API
- Protected frontend dashboard

## Phase 3: Clients and projects

Outcome: Users can manage clients and projects.

Tasks:
- Client model, serializer, viewset, tests
- Project model, serializer, viewset, tests
- Frontend CRUD screens

## Phase 4: Time entries

Outcome: Users can log billable work.

Tasks:
- TimeEntry model, serializer, viewset, tests
- Billable and invoiced flags
- Frontend list and form

## Phase 5: Invoice engine and PDF generation

Outcome: Users can create and download invoices.

Tasks:
- Invoice and InvoiceItem models
- Invoice number generation
- Invoice calculation service
- Generate invoice from time entries
- PDF template and PDF generation
- Tests for calculations and ownership

## Phase 6: Email and reminders

Outcome: Users can email invoices and reminders.

Tasks:
- Email provider abstraction
- Send invoice endpoint
- Send reminder endpoint
- Email logs
- Tests with mocked email provider

## Phase 7: Manual expenses and receipt upload

Outcome: Users can track expenses and attach receipts.

Tasks:
- Expense model
- Receipt file upload
- File validation
- Expense CRUD frontend
- Tests for file ownership and validation

## Phase 8: OCR extraction

Outcome: Users can extract expense data from receipts.

Tasks:
- OCR service abstraction
- Tesseract local implementation
- Receipt OCR result model
- Parser for vendor/date/total/tax/currency
- OCR review screen
- Tests with sample OCR text

## Phase 9: Dashboard

Outcome: Users can quickly understand receivables and spending.

Tasks:
- Dashboard summary API
- Outstanding invoices
- Overdue invoices
- Paid this month
- Expenses this month
- Net income estimate
- Frontend dashboard cards and simple charts

## Phase 10: Stripe payment links

Outcome: Clients can pay invoices online.

Tasks:
- Create Stripe payment link
- Add link to invoice and email
- Stripe webhook with signature verification
- Payment record creation
- Idempotency for duplicate webhooks

## Phase 11: Security and deployment

Outcome: MVP is ready for beta testing.

Tasks:
- Security review
- Cross-user access tests
- Rate limiting
- Error monitoring
- Database backup setup
- Production deployment docs

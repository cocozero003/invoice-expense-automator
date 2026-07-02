# API Specification Draft

Exact URLs may change, but the app should follow this structure.

## Authentication

- POST /api/auth/register/
- POST /api/auth/login/
- POST /api/auth/logout/
- GET /api/auth/me/

## Business profile

- GET /api/business-profile/
- PUT /api/business-profile/

## Clients

- GET /api/clients/
- POST /api/clients/
- GET /api/clients/{id}/
- PUT /api/clients/{id}/
- DELETE /api/clients/{id}/

## Projects

- GET /api/projects/
- POST /api/projects/
- GET /api/projects/{id}/
- PUT /api/projects/{id}/
- DELETE /api/projects/{id}/

## Time entries

- GET /api/time-entries/
- POST /api/time-entries/
- GET /api/time-entries/{id}/
- PUT /api/time-entries/{id}/
- DELETE /api/time-entries/{id}/
- GET /api/time-entries/uninvoiced/

## Invoices

- GET /api/invoices/
- POST /api/invoices/
- GET /api/invoices/{id}/
- PUT /api/invoices/{id}/
- DELETE /api/invoices/{id}/
- POST /api/invoices/from-time-entries/
- POST /api/invoices/{id}/items/
- POST /api/invoices/{id}/generate-pdf/
- POST /api/invoices/{id}/send/
- POST /api/invoices/{id}/send-reminder/
- POST /api/invoices/{id}/mark-paid/
- GET /api/invoices/{id}/download/

## Payments

- GET /api/payments/
- POST /api/payments/
- GET /api/invoices/{id}/payments/
- DELETE /api/payments/{id}/

## Expenses

- GET /api/expenses/
- POST /api/expenses/
- GET /api/expenses/{id}/
- PUT /api/expenses/{id}/
- DELETE /api/expenses/{id}/
- POST /api/expenses/upload-receipt/
- POST /api/expenses/{id}/confirm-ocr/

## OCR

- POST /api/ocr/receipt/
- GET /api/ocr/results/{id}/
- POST /api/ocr/results/{id}/confirm/

## Dashboard

- GET /api/dashboard/summary/
- GET /api/dashboard/receivables/
- GET /api/dashboard/expenses-by-category/
- GET /api/dashboard/monthly-income-expense/

## Stripe

- POST /api/stripe/invoices/{id}/create-payment-link/
- POST /api/stripe/webhook/

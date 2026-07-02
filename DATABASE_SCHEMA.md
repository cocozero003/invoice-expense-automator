# Database Schema Draft

This schema is the target model plan. Codex may adapt exact Django field names, but must preserve ownership, money precision, and security principles.

## User

Use Django's default user model or a custom user model if created at project foundation.

## BusinessProfile

Fields:
- id
- user: ForeignKey or OneToOneField to User
- business_name
- business_email
- phone
- address
- tax_id
- default_currency
- default_tax_rate: Decimal
- invoice_prefix
- logo_file or logo_url, optional
- created_at
- updated_at

Rules:
- One profile per user is preferred.

## Client

Fields:
- id
- user: ForeignKey to User
- name
- company_name
- email
- phone
- billing_address
- tax_id
- notes
- created_at
- updated_at

Rules:
- User can access only their own clients.

## Project

Fields:
- id
- user: ForeignKey to User
- client: ForeignKey to Client
- name
- description
- billing_type: hourly or fixed_fee
- hourly_rate: Decimal, optional
- fixed_fee: Decimal, optional
- status: active, completed, archived
- created_at
- updated_at

Rules:
- Project client must belong to the same user.

## TimeEntry

Fields:
- id
- user: ForeignKey to User
- client: ForeignKey to Client
- project: ForeignKey to Project
- date
- description
- hours: Decimal
- hourly_rate: Decimal
- is_billable: Boolean
- is_invoiced: Boolean
- invoice: ForeignKey to Invoice, nullable, added when invoice model exists
- created_at
- updated_at

Rules:
- Project and client must belong to the same user.
- Invoiced time entries should not be invoiced again.

## Invoice

Fields:
- id
- user: ForeignKey to User
- client: ForeignKey to Client
- invoice_number
- status: draft, sent, overdue, partially_paid, paid, cancelled
- issue_date
- due_date
- currency
- subtotal: Decimal
- tax_rate: Decimal
- tax_amount: Decimal
- discount_amount: Decimal
- total_amount: Decimal
- amount_paid: Decimal
- balance_due: Decimal
- pdf_file or pdf_url
- payment_link
- notes
- terms
- sent_at
- paid_at
- created_at
- updated_at

Rules:
- invoice_number must be unique per user.
- Use Decimal only.
- Do not use float.

## InvoiceItem

Fields:
- id
- invoice: ForeignKey to Invoice
- description
- quantity: Decimal
- unit_price: Decimal
- amount: Decimal
- source_type: manual or time_entry
- source_id: optional
- created_at
- updated_at

Rules:
- amount = quantity times unit_price.

## Payment

Fields:
- id
- user: ForeignKey to User
- invoice: ForeignKey to Invoice
- amount: Decimal
- payment_date
- payment_method
- transaction_reference
- provider
- provider_event_id, optional
- notes
- created_at
- updated_at

Rules:
- Payment invoice must belong to same user.
- Duplicate Stripe events must not create duplicate payments.

## Expense

Fields:
- id
- user: ForeignKey to User
- project: ForeignKey to Project, nullable
- vendor
- date
- category
- description
- amount: Decimal
- tax_amount: Decimal
- currency
- receipt_file or receipt_url
- ocr_confidence: Decimal, optional
- status: draft, confirmed, archived
- created_at
- updated_at

Rules:
- Project must belong to same user.
- Receipt file is private user data.

## ReceiptOCRResult

Fields:
- id
- user: ForeignKey to User
- expense: ForeignKey to Expense, nullable
- raw_text
- parsed_vendor
- parsed_date
- parsed_total: Decimal, optional
- parsed_tax: Decimal, optional
- parsed_currency
- confidence_score: Decimal, optional
- ocr_provider
- created_at

Rules:
- OCR result is not final until user confirms.

## EmailLog

Fields:
- id
- user: ForeignKey to User
- invoice: ForeignKey to Invoice
- email_type: invoice, reminder
- recipient_email
- subject
- status
- sent_at
- error_message
- created_at

Rules:
- Email log invoice must belong to same user.

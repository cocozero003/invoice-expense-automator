# MVP Specification

## MVP scope

The first working version must include:

1. User registration and login
2. Business profile
3. Client management
4. Project management
5. Time entry logging
6. Invoice creation from time entries
7. Manual invoice line items
8. Invoice calculation
9. PDF invoice generation
10. Manual payment recording
11. Manual expense creation
12. Receipt upload
13. Basic OCR extraction
14. Dashboard summary

## Must-have features

### Authentication

- Register with email and password
- Login and logout
- Protected API routes
- Protected dashboard pages

### Business profile

- Business name
- Business email
- Address
- Phone
- Tax ID or registration number
- Default currency
- Default tax rate
- Invoice prefix
- Logo upload later

### Clients

- Create, read, update, delete clients
- Store name, company, email, phone, address, tax ID, and notes

### Projects

- Create projects linked to clients
- Support hourly and fixed-fee billing
- Track status: active, completed, archived

### Time entries

- Log date, description, project, hours, rate, and billable flag
- Track whether a time entry has already been invoiced

### Invoices

- Generate invoice from uninvoiced billable time entries
- Add manual invoice items
- Calculate subtotal, tax, discount, total, amount paid, and balance due
- Generate unique invoice number per user
- Generate PDF
- Track status: draft, sent, overdue, partially_paid, paid, cancelled

### Payments

- Manually record payment amount, date, method, and reference
- Update invoice status based on amount paid

### Expenses

- Create manual expense
- Upload receipt file
- Store vendor, date, category, amount, tax amount, currency, description, project

### OCR

- Upload receipt
- Extract vendor, date, total, tax, currency, and raw text
- Show review screen before saving
- Never auto-save OCR output without user confirmation

### Dashboard

- Total unpaid invoices
- Total overdue invoices
- Paid this month
- Expenses this month
- Estimated net income this month
- Recent invoices
- Recent expenses

## Out of scope for MVP

- Full tax filing
- Payroll
- Inventory
- Bank feed integration
- Full accounting ledger
- Multi-user teams
- Native mobile apps
- Advanced QuickBooks or Xero sync
- Automated legal/tax advice

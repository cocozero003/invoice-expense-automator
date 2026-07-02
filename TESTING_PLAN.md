# Testing Plan

## Backend tests

### Authentication

- User can register.
- User can login.
- Unauthenticated user cannot access protected endpoints.

### Ownership

- User A cannot read User B's business profile.
- User A cannot read, update, or delete User B's clients.
- User A cannot read, update, or delete User B's projects.
- User A cannot invoice User B's time entries.
- User A cannot access User B's receipts.

### Invoice calculations

- Subtotal calculation is correct.
- Tax calculation is correct.
- Discount calculation is correct.
- Balance due calculation is correct.
- Partial payment updates status correctly.
- Full payment updates status to paid.

### File upload

- Valid receipt files can be uploaded.
- Invalid file types are rejected.
- Oversized files are rejected.

### OCR

- Sample OCR text extracts expected total.
- Sample OCR text extracts expected date.
- Parser handles missing fields gracefully.

### Dashboard

- Dashboard totals include only authenticated user's data.
- Paid this month calculation is correct.
- Expenses this month calculation is correct.

## Frontend checks

- Login page renders.
- Dashboard requires authentication.
- Client form validates required fields.
- Invoice form displays calculated totals.
- OCR review screen allows correction before save.

## Manual QA checklist

- Create account.
- Create business profile.
- Create client.
- Create project.
- Add time entry.
- Generate invoice.
- Download PDF.
- Mark invoice paid.
- Add expense.
- Upload receipt.
- Review OCR result.
- Confirm dashboard values.

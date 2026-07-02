# Security Checklist

## Authentication

- Passwords are hashed securely.
- Sessions or tokens are configured safely.
- API endpoints require authentication unless explicitly public.
- Password reset flow does not leak account existence.

## Authorization

- Every user-owned object is filtered by authenticated user.
- Users cannot access another user's clients.
- Users cannot access another user's projects.
- Users cannot access another user's time entries.
- Users cannot access another user's invoices.
- Users cannot access another user's payments.
- Users cannot access another user's expenses.
- Users cannot access another user's receipt files.
- Users cannot access another user's OCR results.
- Dashboard uses only authenticated user's data.

## Money and invoices

- Use Decimal for all money.
- Never use float for money.
- Invoice numbers are unique per user.
- Paid amount cannot exceed invoice total unless intentionally supported.
- Negative invoice totals are prevented unless credit notes are intentionally added later.

## File uploads

- Validate file type.
- Validate file size.
- Do not execute uploaded files.
- Store receipts privately.
- Use signed URLs or authenticated file endpoints in production.

## OCR

- Do not trust OCR output automatically.
- User must confirm extracted data.
- Store raw OCR text securely.

## Email

- Do not expose SMTP credentials.
- Do not send another user's invoice.
- Log send errors without exposing secrets.

## Stripe

- Never store card details.
- Verify webhook signatures.
- Use idempotency for webhook events.
- Prevent duplicate payment records.

## Production

- HTTPS only.
- Secure cookies.
- Restrictive CORS.
- CSRF protection if using cookie sessions.
- Environment-based secret management.
- Database backups configured.
- Error monitoring enabled.

# Deployment Plan

## MVP deployment target

Recommended simple setup:

- Frontend: Vercel
- Backend: Render, Railway, Fly.io, or AWS
- Database: managed PostgreSQL such as Neon, Supabase, Railway, or AWS RDS
- Storage: S3 or Cloudflare R2
- Email: Postmark, SendGrid, or Amazon SES

## Environments

1. Local development
2. Staging
3. Production

## Required environment variables

See `.env.example`.

## Pre-launch checklist

- Production secret key set.
- DEBUG disabled.
- HTTPS enabled.
- Database backups configured.
- Email provider verified.
- File storage private.
- Error monitoring enabled.
- Stripe webhook endpoint configured if Stripe is enabled.
- Cross-user access tests passing.
- Invoice PDF generation tested.
- OCR review flow tested.

## Deployment notes

Do not deploy OCR or PDF generation without checking system dependencies. Tesseract and PDF rendering libraries may require OS packages.

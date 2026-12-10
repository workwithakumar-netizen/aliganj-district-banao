# Aliganj District Banao

A static campaign website with a Vercel serverless API, Vercel Postgres persistence, and a credential-protected coordinator dashboard.

## What changed

- Replaced the simulated supporter counter/form with a real submission to `POST /api/supporters`; registrations are stored in Postgres and duplicate mobile numbers are rejected.
- Added `GET /api/stats`, which exposes only the aggregate count (never supporter identities or phone numbers).
- Added `/dashboard.html` with coordinator sign-in, date/area/source filters, summary cards, top-area counts, paginated supporter records, and filtered CSV export.
- Dashboard API responses are private/no-store. CSV export is limited to 10,000 rows and protects against spreadsheet formula injection.
- Added consent text and minimized the information collected to name, mobile number, area, campaign source, and consent timestamp.

## Deploy on Vercel

1. Import this repository into Vercel and connect a Vercel Postgres database (the Vercel Marketplace Postgres integration is also supported by `@vercel/postgres`).
2. In Vercel project settings, configure the database connection environment variables required by the integration, including `POSTGRES_URL`, for every environment that should accept submissions.
3. Set `ADMIN_USERNAME` and a long, unique `ADMIN_PASSWORD` in Vercel project environment variables. Redeploy after setting or changing environment variables. Use HTTPS and share these credentials only with trusted coordinators.
4. Apply `db/schema.sql` to the connected database using the provider's SQL editor or a secure Postgres client. It is safe to run more than once. Do not commit credentials or database URLs.
5. Deploy. The public campaign is at `/`; the coordinator dashboard is at `/dashboard.html`.

Install dependencies locally with `npm install`. To test the API locally, use Vercel's development server (`npx vercel dev`) with the same database and admin environment variables configured.

## API

- `POST /api/supporters` — JSON body `{ "name", "mobile", "area", "source", "consent": true }`. Returns `201` on success, `409` for a duplicate mobile number, and `400` for invalid input.
- `GET /api/stats` — returns `{ "total": number }`; if the database is not configured yet, total is `null`.
- `GET /api/dashboard?from=YYYY-MM-DD&to=YYYY-MM-DD&area=...&source=...&page=1` — requires HTTP Basic credentials matching `ADMIN_USERNAME` and `ADMIN_PASSWORD`. Returns filtered summaries and 50 supporter records per page.
- Add `&export=csv` to the dashboard endpoint for a filtered CSV (up to 10,000 records).

## Privacy and operations

Supporter records include personal information and campaign participation, so protect database access and coordinator credentials, limit dashboard access to trusted staff, and define an appropriate retention/deletion process before collecting real registrations. Do not enable public access to the dashboard API. The campaign site does not display names or phone numbers publicly. Provide a real organizer contact channel for correction/removal requests before launch. Database setup and deployment must be completed before the form can persist submissions.

# HemoLink — Phase 1 Scaffold

This is **Phase 1** of the platform described in the original spec: a real,
working foundation you can build on — not the full production system.
Read the "What's real vs. stubbed" section below before assuming a feature
exists.

## What's actually implemented and working

- **Auth**: JWT access + refresh tokens, bcrypt password hashing, role-based
  registration (Donor / Blood Bank / Hospital / Admin), `requireAuth` +
  `requireRole` middleware enforced on every protected route.
- **Database**: full Prisma schema covering Users, role profiles, Inventory,
  Donation Drives, Drive Registrations, Donations, Hospital Requests, Health
  Records, Badges, Community Posts/Comments, Ratings, Notifications, Audit
  Logs — with real relations and indexes, ready to migrate.
- **Blood bank flows**: inventory CRUD scoped to the bank's own records,
  low-stock/near-expiry alerts, drive creation, QR-code-based check-in.
- **Donor flows**: profile, health record submission, a rule-of-thumb
  eligibility checker (56-day whole blood / 7-day platelet intervals),
  drive browsing and self-registration (with waitlisting past capacity).
- **Hospital flows**: request creation with urgency levels, status tracking,
  fulfillment that atomically decrements matching inventory in a
  transaction (not trusted from the client).
- **Admin flows**: user list, activate/deactivate, blood bank/hospital
  verification, audit log viewer.
- **Frontend**: real Next.js pages (not mockups) for login, role-aware
  registration, and one dashboard per role, all calling the live API.
- **Tests**: a starter Jest/Supertest suite (health check, auth guard,
  validation) — extend this as you add features.

## What's intentionally stubbed or left out — and why

These need decisions, credentials, or data that only you can provide; faking
them would just hide the real work:

- **Social login (Google/Facebook), email/SMS/WhatsApp OTP verification** —
  need real OAuth client IDs and an SMS/WhatsApp provider account. The
  `emailVerifiedAt`/`phoneVerifiedAt` fields and route are ready for it.
- **ML demand forecasting** — `ml-service/main.py` returns a clearly-labeled
  placeholder heuristic, not a trained model. A real forecast needs
  historical donation/request data that doesn't exist on a brand-new
  platform yet.
- **Google Maps integration** — needs your API key and billing account;
  the schema already stores `latitude`/`longitude` on drives and banks.
- **Blockchain unit tracking, IoT cold-chain monitoring, ambulance
  tracking, HL7/FHIR hospital integration** — each is its own project with
  external hardware/systems to integrate against. Not attempted here.
- **Redis/Bull job queue for reminders and scheduled reports** — not wired
  up; the places it should plug in (donation reminders, emergency alert
  fan-out) are marked with comments in the code.
- **ElasticSearch, S3/Cloudinary uploads, Sentry/New Relic, Kubernetes** —
  infrastructure choices that need your cloud accounts; Docker Compose is
  provided for local dev instead of a full K8s manifest.
- **Community feed, gamification badges beyond the schema, multi-language
  UI, WCAG audit, dark mode** — schema/routes exist for badges; the rest
  is UI work not yet built in this pass.

## Running it locally

```bash
cp backend/.env.example backend/.env
docker compose up --build
```

Then, in a separate terminal, run migrations and seed data:

```bash
docker compose exec backend npx prisma migrate dev --name init
docker compose exec backend npm run prisma:seed
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:4000 (health check at `/health`)
- ML service: http://localhost:8001/docs (FastAPI's auto docs)

Seeded logins (password `Password123!` for all):
`donor@hemolink.dev`, `bloodbank@hemolink.dev`, `hospital@hemolink.dev`, `admin@hemolink.dev`

## Suggested next phases

1. Wire real email/SMS verification and social login.
2. Google Maps on drive creation + donor "nearby drives" search.
3. Redis/Bull for donation reminders and emergency alert fan-out.
4. Replace the ML stub once you have real donation/request history.
5. Community feed + gamification UI.
6. Move from Docker Compose to a production deployment target (ECS, or
   Kubernetes if you have the ops capacity to run it).

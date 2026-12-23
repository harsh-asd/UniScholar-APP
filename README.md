# UniScholar-APP

Unified scholarship mobile and web platform built for Ministry of Tribal Affairs (MoTA) schemes (**Smart India Hackathon 2026 — PS 26238**).

**Live web demo:** https://uni-scholar-app.vercel.app/#/welcome

<img src="uni_scholar_qr.png" width="160" alt="UniScholar Live Demo QR" />

> Note: The deployed Vercel web build runs in offline demo mode with mocked data so it can be explored without a live backend server.

## Features

- **Student Portal (Flutter):** Splash/Welcome flow, OTR registration, student login, dashboard, and scholarship application wizard.
- **L1/L2 Admin Dashboard:** Pending application review and verification endpoints (`/api/admin/applications/pending`, `/api/admin/applications/:applicationId/verify`).
- **Document Wallet & OTR API:** Simulated e-KYC (`POST /api/otr/step1-ekyc`, `/step2-verify`) and DigiLocker wallet endpoints (`GET /api/documents/sync-wallet`).
- **Dual-Benefit Deduplication:** `checkSchemeEligibility` middleware blocks a second active/approved application for the same `otrId`.
- **JAGO Chatbot:** In-app assistant widget (`frontend/lib/widgets/jago_chatbot.dart`) backed by `POST /api/chat/jago`.

## Tech Stack

- **Frontend:** Flutter (Dart `>=3.0.0 <4.0.0`), `flutter_riverpod`, `go_router`, `dio`, `shared_preferences`, `url_launcher`
- **Backend:** Node.js, Express 5 (`backend/src/index.js`), JWT (`jsonwebtoken`), `bcryptjs`, `cors`, `dotenv`
- **Database:** SQLite via Prisma ORM (`backend/prisma/schema.prisma`, `provider = "sqlite"`)

## My Contribution (Team HackOrbit)

Built as part of Team HackOrbit for SIH 2026 (PS 26238). Modules authored and integrated across mobile, web, and backend:
- **Flutter client (`frontend/lib/`):** Navigation via `go_router`, Riverpod auth/settings providers, welcome/login/OTR registration screens, student dashboard, application wizard, L1/L2 admin dashboard, and GoI top bar widget.
- **JAGO Chatbot widget (`frontend/lib/widgets/jago_chatbot.dart`):** Interactive in-app assistant UI with quick replies and backend chat endpoint integration.
- **Express/Prisma backend (`backend/src/`, `backend/prisma/`):** REST routes for OTR onboarding, scheme eligibility, document wallet sync, chat, and admin verification; SQLite schema, `seed.js`, and `checkSchemeEligibility` deduplication middleware.
- **Deployment builds:** Offline-ready Vercel web demo build and split-per-ABI Android APK packaging.

## Run Locally

### 1. Backend API (port `3000`)

```bash
cd backend
npm install
# Create backend/.env with: JWT_SECRET=<your-local-secret> (and optional PORT=3000)
npx prisma db push
node prisma/seed.js
node src/index.js
```

Verify the health check at `http://localhost:3000/health`.

### 2. Frontend (Flutter Mobile / Web)

```bash
cd frontend
flutter pub get
flutter run            # Mobile / emulator
flutter run -d chrome  # Web
```

If connecting the Flutter app to your local backend, update `baseUrl` in `frontend/lib/services/api_client.dart` (currently set to a local LAN IP from device testing).

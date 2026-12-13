# CertiVerify AI

**AI-Powered Academic Certificate Authentication and Verification Platform**

CertiVerify AI bridges educational institutions and verifiers (recruiters, employers, and the public) to detect forged, tampered, or revoked academic credentials using **Ed25519 asymmetric cryptography**, **QR code verification**, and **OpenCV + RapidOCR field matching**.

---

## Live Deployment

- **Frontend (Netlify)**: https://certiverify-ai.netlify.app
- **Public Verification Page**: https://certiverify-ai.netlify.app/verify
- **Backend API (Render)**: https://certiverify-backend-rmvy.onrender.com
- **API Docs (Swagger UI)**: https://certiverify-backend-rmvy.onrender.com/docs

> **Note:** The backend runs on Render's free tier and may sleep when idle. The first request after inactivity can take up to ~50 seconds to wake up.

---

## Core Features

### Public Verification (No Login Required)
Anyone can verify a certificate at `/verify` or directly via a QR deep link (`/verify/<certificate_id>`) using three methods:
1. **Camera QR Scanner** — Client-side QR scanner (`html5-qrcode`) with rear camera preference, multi-camera switching, and photo fallback.
2. **Certificate ID Lookup** — Validates `CERT-<CODE>-<YEAR>-<NUMBER>` format and fetches the signed institutional record.
3. **Certificate Image Upload (AI / OCR Pipeline)** — Reads the embedded QR code via OpenCV, extracts printed fields (`student_name`, `roll_number`, `graduation_year`, `course`, `department`) via **RapidOCR (ONNX)**, and compares them field-by-field against the database.

**Verification Outcomes:**
- `VERIFIED` — Certificate exists, Ed25519 signature is valid, status is active, and extracted fields match the official record.
- `MISMATCH` — QR certificate ID exists in the database, but printed details on the uploaded image differ from the official record (tampered document).
- `REVOKED` — Certificate was officially revoked by the issuing institution.
- `NOT_FOUND` — Certificate ID is not registered in the official database.
- `INVALID_SIGNATURE` — Ed25519 cryptographic signature validation failed.
- `MANUAL_REVIEW_REQUIRED` — Certificate ID could not be read from the uploaded document.

### Institutional & Super Admin Portals
- **College Admin (`/college/*`)**: Enroll students individually or via CSV bulk upload (`student_name,roll_number,department,course,graduation_year`), issue Ed25519-signed certificates with downloadable QR codes, and revoke credentials.
- **Super Admin (`/admin/*`)**: Create/manage colleges and college admins, inspect platform analytics and verification audit logs, and manage demo data.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 14 (Pages Router), React 18, TypeScript, Tailwind CSS, Headless UI, Heroicons, Axios, `html5-qrcode` |
| **Backend** | FastAPI, Python 3.11.9, Async SQLAlchemy 2.0, Pydantic v2, Uvicorn |
| **Database** | PostgreSQL (`asyncpg`) in production / SQLite (`aiosqlite`) supported for local development |
| **Security** | Argon2 password hashing (`passlib`), JWT (`python-jose`), Ed25519 signatures (`cryptography`) |
| **QR & OCR** | `qrcode`, `opencv-python-headless`, `rapidocr-onnxruntime`, Pillow, NumPy |
| **Hosting** | Netlify (`@netlify/plugin-nextjs`) + Render (`render.yaml`) |

---

## Project Structure

```text
mini Project/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── analytics.py          # Admin metrics, audit logs, company history
│   │   │   ├── auth.py               # Login, register-company, current user
│   │   │   ├── certificates.py       # Issue signed certificates, QR image, revoke
│   │   │   ├── colleges.py           # College CRUD & college admin creation
│   │   │   ├── demo_data.py          # Synthetic demo reset & seed endpoints
│   │   │   ├── students.py           # Student creation & CSV bulk upload
│   │   │   └── verification.py       # Public GET verify & POST image OCR upload
│   │   ├── core/
│   │   │   ├── config.py             # Environment settings & DB URL normalization
│   │   │   ├── database.py           # Async SQLAlchemy engine & session dependency
│   │   │   ├── deps.py               # JWT auth guards & optional user dependency
│   │   │   └── security.py           # Argon2 hashing, JWT, Ed25519 signing/verify
│   │   ├── models/                   # SQLAlchemy ORM models
│   │   ├── schemas/                  # Pydantic request/response schemas
│   │   ├── services/
│   │   │   └── ocr_service.py        # OpenCV QR decoding & RapidOCR extraction
│   │   └── main.py                   # FastAPI entrypoint, lifespan tables & CORS
│   ├── db/
│   │   ├── seed_demo_data.py         # Seeds 3 colleges, 50 students & 50 certs
│   │   ├── generate_test_certificates.py  # Generates real/tampered/revoked/fake PNGs
│   │   ├── setup_demo.py             # Runs seed + test certificate generation
│   │   └── manage_users.py           # User management utility
│   └── requirements.txt
├── frontend/
│   ├── components/
│   │   ├── DashboardLayout.tsx       # Role-guarded admin/college shell
│   │   ├── Footer.tsx
│   │   ├── LoginForm.tsx
│   │   ├── Navbar.tsx
│   │   ├── QrScanner.tsx             # Client-only html5-qrcode camera & file scanner
│   │   └── VerificationResult.tsx    # Status badge + side-by-side field comparison
│   ├── hooks/
│   ├── pages/
│   │   ├── admin/                    # Super admin dashboard, colleges, certs, logs
│   │   ├── college/                  # College dashboard, students, certificates
│   │   ├── portal/                   # Portal entry pages
│   │   ├── verify/
│   │   │   ├── index.tsx             # Public QR scan, image upload & ID lookup
│   │   │   └── [certificate_id].tsx  # Public deep-link verification page
│   │   ├── index.tsx                 # Landing page
│   │   ├── login.tsx                 # Administrator sign-in
│   │   └── about.tsx / contact.tsx / privacy.tsx / terms.tsx
│   ├── utils/
│   │   ├── api.ts                    # Axios client with retry for cold starts
│   │   ├── certificate.ts            # Certificate ID parsing & regex helpers
│   │   ├── image.ts                  # Client-side image downscaling before upload
│   │   └── verifyApi.ts              # Verification API helpers
│   ├── netlify.toml
│   ├── next.config.js
│   └── package.json
├── .env.example
├── DEPLOY.md                         # Render backend deployment & seeding guide
├── docker-compose.yml
├── render.yaml
└── README.md
```

---

## Local Development Setup

### Prerequisites
- **Python 3.11.9** (recommended for pinned backend packages)
- **Node.js 18+** & npm
- **PostgreSQL 15+** (or SQLite via `aiosqlite` for quick local runs)

### 1. Environment Configuration
Copy `.env.example` to `.env` in the project root (or set environment variables directly):

```bash
cp .env.example .env
```

Key environment variables:
- `DATABASE_URL` — PostgreSQL (`postgresql+asyncpg://...`) or SQLite (`sqlite+aiosqlite:///./certiverify.db`)
- `SECRET_KEY` — JWT signing secret
- `ED25519_PRIVATE_KEY_HEX` — 64-character hex private key (must remain consistent across restarts/seeding so stored signatures validate)
- `FRONTEND_URL` — Frontend origin for CORS and generated QR URLs (e.g., `http://localhost:3000`)

### 2. Backend Setup

```bash
cd backend
python -m venv venv

# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
pip install --no-deps rapidocr-onnxruntime
```

> `--no-deps` prevents `rapidocr-onnxruntime` from pulling non-headless OpenCV (`opencv-python`), keeping `opencv-python-headless` intact for server/cloud environments.

Seed local demo data and generate sample test certificates (`test_certificates/` + `manifest.csv`):

```bash
python db/setup_demo.py
```

Start the FastAPI server:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

- Health check: `http://localhost:8000/api/health`
- Swagger API docs: `http://localhost:8000/docs`

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`. In development, `frontend/utils/api.ts` uses `NEXT_PUBLIC_API_URL` if set, or falls back to the configured API base URL (override with `NEXT_PUBLIC_API_URL=http://localhost:8000` in `frontend/.env.local` to target your local backend).

### Docker Compose (Alternative)

```bash
cp .env.example .env
docker-compose up --build
```

---

## Key API Endpoints

| Method | Endpoint | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Backend health check |
| `GET` | `/api/verification/verify/{certificate_id}` | Public | Verify certificate ID & Ed25519 signature |
| `POST` | `/api/verification/upload` | Public (optional user) | Upload PNG/JPG/JPEG/WEBP (max 5 MB) for QR + OCR verification |
| `POST` | `/api/auth/login` | Public | Obtain JWT access token |
| `GET` | `/api/auth/me` | Authenticated | Current authenticated user profile |
| `GET/POST` | `/api/students` | College Admin | List or add student records |
| `POST` | `/api/students/bulk-upload` | College Admin | Bulk import students from CSV |
| `GET/POST` | `/api/certificates` | College Admin | List or issue signed certificates |
| `GET` | `/api/certificates/{certificate_id}/qr` | College Admin | Download certificate QR PNG |
| `PATCH` | `/api/certificates/{certificate_id}/revoke` | College Admin | Revoke an issued certificate |
| `GET/POST/DELETE` | `/api/colleges` | Super Admin | Manage colleges & college admins |
| `GET` | `/api/analytics/admin/analytics` | Super Admin | Platform verification statistics |
| `GET` | `/api/analytics/admin/audit-logs` | Super Admin | Verification audit trail |

---

## Demo Accounts & Sample Certificate IDs

Seeded by `backend/db/seed_demo_data.py`:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Super Admin** | `admin@certiverify.ai` | `Admin@123456` |
| **College Admin (AIT)** | `admin@ait.edu` | `College@123` |
| **College Admin (BSU)** | `admin@bsu.edu` | `College@123` |
| **College Admin (CNC)** | `admin@cnc.edu` | `College@123` |
| **Company / Recruiter** | `recruiter@google.com` | `Recruiter@123` |

Sample certificate IDs in the seeded dataset:
- **Valid (`VERIFIED`)**: `CERT-AIT-2024-00001`, `CERT-BSU-2025-00002`, `CERT-CNC-2026-00003`
- **Revoked (`REVOKED`)**: `CERT-CNC-2026-00036`
- **Unknown (`NOT_FOUND`)**: `CERT-AIT-2026-99999`

---

## Deployment

- **Frontend (Netlify)**: Configured via `frontend/netlify.toml` using `@netlify/plugin-nextjs`. Automatically deploys from `main` with `NEXT_PUBLIC_API_URL` pointing to the Render backend.
- **Backend (Render)**: Configured via `render.yaml`. See [DEPLOY.md](./DEPLOY.md) for step-by-step Render setup, environment variables, and remote database seeding instructions.

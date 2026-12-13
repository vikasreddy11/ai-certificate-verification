# CertiVerify AI

AI-powered academic certificate verification using **Ed25519 digital signatures**, **QR codes**, and **OCR field comparison**.

- **Frontend**: https://certiverify-ai.netlify.app
- **Public Verification**: https://certiverify-ai.netlify.app/verify
- **Backend API**: https://certiverify-backend-rmvy.onrender.com/docs

---

## How It Works

### 1. Certificate Issuance (College Admin)
1. A college admin adds students (individually or via CSV upload) and issues a certificate.
2. The backend generates a unique ID (`CERT-<CODE>-<YEAR>-<NUMBER>`) and signs the student payload (`certificate_id`, `student_name`, `roll_number`, `college_code`, `graduation_year`) using an **Ed25519** private key.
3. The record and signature are stored in PostgreSQL, and a QR code linking to `https://<frontend>/verify/<certificate_id>` is generated.

### 2. QR Scan or ID Lookup (Public)
1. Anyone can scan the QR code with their camera (`html5-qrcode`) or enter the certificate ID at `/verify`.
2. The frontend calls `GET /api/verification/verify/{certificate_id}` (no login required).
3. The backend checks the database and verifies the stored Ed25519 signature:
   - `VERIFIED` — ID exists, active, and signature is valid.
   - `REVOKED` — Revoked by the issuing institution.
   - `NOT_FOUND` — ID is not in the database.
   - `INVALID_SIGNATURE` — Signature check failed.

### 3. Image Upload & OCR Tamper Check (Public)
1. Uploading a certificate image (`PNG`, `JPG`, `WEBP`, max 5 MB) calls `POST /api/verification/upload`.
2. **QR + OCR Extraction**: OpenCV reads the QR code to get the certificate ID, and **RapidOCR (ONNX)** reads printed text (`student_name`, `roll_number`, `graduation_year`, `course`, `department`).
3. **Database Comparison**: Extracted text is normalized and compared field-by-field against the official database record:
   - `VERIFIED` — Printed details match the database.
   - `MISMATCH` — QR ID is real, but printed text was altered (tampered).
   - `REVOKED` / `NOT_FOUND` / `MANUAL_REVIEW_REQUIRED` — Revoked, fake ID, or unreadable ID.

---

## Tech Stack
- **Frontend**: Next.js 14 (Pages Router), TypeScript, Tailwind CSS, `html5-qrcode`, Axios
- **Backend**: FastAPI (Python 3.11.9), Async SQLAlchemy, PostgreSQL (`asyncpg`) / SQLite (`aiosqlite`), Argon2 + JWT, Ed25519 (`cryptography`), OpenCV (`opencv-python-headless`), RapidOCR (`rapidocr-onnxruntime`)

---

## Local Setup

### Backend
```bash
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1   # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
pip install --no-deps rapidocr-onnxruntime

# Optional: seed local demo DB & generate sample test certificates
python db/setup_demo.py

uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Set `NEXT_PUBLIC_API_URL=http://localhost:8000` in `frontend/.env.local` to point the frontend to your local backend. See [DEPLOY.md](./DEPLOY.md) for Render deployment and environment variables.

---

## Demo Credentials & Sample IDs
- **Super Admin**: `admin@certiverify.ai` / `Admin@123456`
- **College Admin**: `admin@ait.edu` / `College@123`
- **Sample IDs**: `CERT-AIT-2024-00001` (`VERIFIED`), `CERT-CNC-2026-00036` (`REVOKED`), `CERT-AIT-2026-99999` (`NOT_FOUND`)

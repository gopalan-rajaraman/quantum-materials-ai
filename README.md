# Quantum Materials AI — Thermal CVD Bayesian Optimization

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/Frontend-React_18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Build-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Styling-TailwindCSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

A full-stack active-learning platform for optimizing **Chemical Vapor Deposition (CVD)** synthesis of 2D quantum materials (such as $\text{WS}_2$ and $\text{MoS}_2$). It uses **Gaussian Process (GP)** surrogate modeling and **Expected Improvement (EI)** Bayesian Optimization to recommend next synthesis parameters that minimize photoluminescence Full-Width at Half-Maximum (**PL FWHM**, in meV).

---

## Table of Contents

1. [Key Features](#key-features)
2. [How the Optimization Loop Works](#how-the-optimization-loop-works)
3. [Project Structure](#project-structure)
4. [Tech Stack](#tech-stack)
5. [Prerequisites](#prerequisites)
6. [Local Setup & Running](#local-setup--running)
7. [Environment Variables](#environment-variables)
8. [API Overview](#api-overview)
9. [Docker](#docker)
10. [Testing](#testing)

---

## Key Features

- **Two-Step Spreadsheet Ingestion:** Upload `.xlsx`, `.xls`, or `.csv` files (`/api/datasets/upload/parse`), preview and map columns to process variables/constants, save reusable import templates, and confirm import (`/api/datasets/upload/confirm`) with asynchronous GP training.
- **Per-Dataset Bayesian Optimization:** Each uploaded dataset trains an isolated `ThermalCVDOptimizer` combining categorical label encoding, numeric variable scaling, Latin Hypercube candidate sampling (5,000 points), a Matérn/WhiteKernel Gaussian Process surrogate, and Expected Improvement acquisition.
- **Interactive Visualizations:**
  - Dashboard metrics, dataset overview, and per-user activity log.
  - 1D sequential GP mean + confidence bands and Expected Improvement landscape (`Plotly`).
  - 2D response surface explorer (`/thermal-cvd/surface-data`).
  - Printable/PDF optimization reports and Excel exports (`ExcelJS` / `jsPDF`).
- **Authentication & Sessions:** Cookie-based JWT access + refresh tokens (`qm_access`, `qm_refresh`), `bcrypt` password hashing, Google OAuth login, email verification/password reset via SMTP, and per-device session management.

---

## How the Optimization Loop Works

1. **Upload & Map Columns:** Upload historical synthesis runs with 4 selected optimization variables (e.g., `GTE`, `GTI`, `FRA`, `Pressure`), categorical/numerical constants, and the target (`PL_FWHM`).
2. **Train Surrogate Model:** `ThermalCVDEncoder` encodes categorical constants and scales features; `ThermalCVDGPModel` fits a Gaussian Process Regressor on standardized targets.
3. **Generate Search Space & Suggest:** `ThermalCVDOptimizer` samples 5,000 candidate recipes inside observed variable bounds (with a 2% margin) using Latin Hypercube Sampling and ranks candidates by Expected Improvement.
4. **Iterate:** Researchers run suggested conditions in the lab (or simulate a run via `/thermal-cvd/simulate-run`), log measured `PL_FWHM` via `/thermal-cvd/submit-experiment`, and retrain the GP for the next iteration.

---

## Project Structure

```text
quantum-materials-ai/
├── backend/
│   ├── app/
│   │   ├── auth.py                        # JWT cookies, session checks, user-agent parsing
│   │   ├── config.py                      # Pydantic settings loaded from backend/.env
│   │   ├── email_utils.py                 # Async SMTP email helpers (verification, reset, support)
│   │   ├── database/
│   │   │   ├── mongodb_config.py          # Motor async client, collection getters, indexes
│   │   │   └── mongodb_models.py          # Pydantic schemas (datasets, activity log, etc.)
│   │   ├── ml_models/
│   │   │   └── thermal_cvd/
│   │   │       ├── bayesian_optimization.py  # Expected Improvement acquisition engine
│   │   │       ├── data_encoder.py        # Encoding, imputation, scaling, variable bounds
│   │   │       ├── gp_model.py            # Scikit-learn Gaussian Process wrapper
│   │   │       └── optimizer.py           # ThermalCVDOptimizer orchestrator
│   │   ├── routes/
│   │   │   ├── dataset_routes.py          # Dataset activation, summary, experiments, activity log
│   │   │   ├── experiment_routes.py       # Experiment listing, creation, variable schemas
│   │   │   ├── notification_routes.py     # User notifications CRUD
│   │   │   ├── support_routes.py          # Contact / support form submission
│   │   │   ├── template_routes.py         # Saved column-mapping import templates
│   │   │   ├── thermal_cvd_routes.py      # GP & BO endpoints (/thermal-cvd/*)
│   │   │   ├── upload_routes.py           # Parse, confirm, JSON upload, dashboard stats
│   │   │   └── user_routes.py             # Auth, Google OAuth, password reset, sessions
│   │   └── services/
│   │       ├── alias_registry.py          # Column alias definitions
│   │       └── matching_engine.py         # Auto-matching uploaded spreadsheet headers
│   ├── .dockerignore
│   ├── .env.example
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── server.py                          # FastAPI application entrypoint
│   └── THERMAL_CVD_README.md
├── frontend/
│   ├── public/                            # Static images & logos
│   ├── src/
│   │   ├── App.jsx                        # Router & protected route layout
│   │   ├── main.jsx                       # App bootstrap & ErrorBoundary
│   │   ├── config/api.js                  # API base URL resolution
│   │   ├── services/api.js                # Fetch client with automatic token refresh
│   │   ├── utils/
│   │   │   ├── auth.js                    # Local user state & logout helpers
│   │   │   └── excelExport.js             # Workbook export helper
│   │   ├── components/                    # Header, Sidebar, Footer, OptimizationReport, auth UI
│   │   └── pages/                         # Home, Dashboard, Datasets, Upload, Experiments,
│   │                                      # Variables, Optimization, Results, Models, Docs,
│   │                                      # Settings, Support, Login, Signup, VerifyEmail, ResetPassword
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
├── tests/
│   └── test_user_email_isolation.py       # Cross-user email privacy check
├── WS2_ThermalCVD_BlankCells_17points.xlsx  # Default startup sample dataset
└── README.md
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, `bcrypt`, `python-jose` |
| **Database** | MongoDB + Motor (`AsyncIOMotorClient`) |
| **ML / Optimization** | `scikit-learn` (GaussianProcessRegressor, StandardScaler, SimpleImputer), `scipy` (Latin Hypercube Sampling, normal CDF/PDF), `pandas`, `numpy`, `openpyxl` |
| **Frontend** | React 18, Vite, React Router v6, Tailwind CSS, `plotly.js` / `react-plotly.js`, `recharts`, `exceljs`, `xlsx`, `jspdf`, `html2canvas`, `@react-oauth/google` |

---

## Prerequisites

- **Python** 3.10+ (3.11 recommended)
- **Node.js** 18+ and `npm`
- **MongoDB** (local instance or MongoDB Atlas URI)

---

## Local Setup & Running

### 1. Clone the repository
```bash
git clone https://github.com/gopalan-rajaraman/quantum-materials-ai.git
cd quantum-materials-ai
```

### 2. Backend setup
```bash
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1

pip install -r backend/requirements.txt
```

Create `backend/.env` from [`backend/.env.example`](backend/.env.example) and fill in your credentials, then start the API from inside `backend/`:
```bash
cd backend
uvicorn server:app --host 127.0.0.1 --port 8000 --reload
```
- API root: `http://127.0.0.1:8000`
- Health check: `http://127.0.0.1:8000/health`
- Interactive Swagger docs: `http://127.0.0.1:8000/docs`

### 3. Frontend setup
In a separate terminal:
```bash
cd frontend
npm install
```
Create `frontend/.env` from [`frontend/.env.example`](frontend/.env.example), then run:
```bash
npm run dev
```
- App URL: `http://localhost:5173`

To build for production:
```bash
npm run build
```

---

## Environment Variables

### Backend (`backend/.env` — see [`backend/.env.example`](backend/.env.example))
| Variable | Purpose |
|---|---|
| `ENV` | `development` or `production` |
| `VERSION` | API version string (default `1.0.0`) |
| `JWT_SECRET_KEY` | Secret key used to sign JWT access/refresh cookies |
| `JWT_ALGORITHM` | JWT algorithm (default `HS256`) |
| `MONGODB_URL` | MongoDB connection string |
| `DATABASE_NAME` | Target MongoDB database name (default `bo_loop_db`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | SMTP credentials for verification, password reset, and support emails |
| `FROM_NAME`, `FROM_EMAIL` | Sender identity for outgoing emails |
| `FRONTEND_URL` | Allowed frontend origin (e.g., `http://localhost:5173`) |
| `BACKEND_URL` | Public backend URL (default `http://localhost:8000`) |
| `ALLOWED_ORIGINS` | Optional comma-separated extra CORS origins |
| `GOOGLE_CLIENT_ID` | Google OAuth 2.0 Client ID |

### Frontend (`frontend/.env` — see [`frontend/.env.example`](frontend/.env.example))
| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend API base URL (default `http://localhost:8000`) |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth 2.0 Client ID |

---

## API Overview

| Group | Key Endpoints |
|---|---|
| **Health** | `GET /`, `GET /health`, `GET /ready` |
| **Auth & Users** | `POST /api/users/register`, `POST /api/users/login`, `POST /api/users/google-login`, `POST /api/users/refresh`, `POST /api/users/logout`, `GET /api/users/me`, `GET /api/users/sessions`, `DELETE /api/users/sessions/{jti}`, `POST /api/users/forgot-password`, `POST /api/users/reset-password`, `POST /api/users/verify-email` |
| **Datasets & Upload** | `GET /api/datasets/dashboard-stats`, `GET /api/datasets/list`, `POST /api/datasets/upload/parse`, `POST /api/datasets/upload/confirm`, `POST /api/datasets/upload-json`, `POST /api/datasets/{dataset_id}/activate`, `POST /api/datasets/{dataset_id}/lock`, `POST /api/datasets/{dataset_id}/unlock`, `GET /api/datasets/{dataset_id}`, `DELETE /api/datasets/{dataset_id}` |
| **Thermal CVD ML & BO** | `GET /thermal-cvd/info`, `GET /thermal-cvd/constants`, `POST /thermal-cvd/constants/batch`, `POST /thermal-cvd/predict`, `POST /thermal-cvd/suggest`, `POST /thermal-cvd/optimize`, `POST /thermal-cvd/simulate-run`, `POST /thermal-cvd/submit-experiment`, `GET /thermal-cvd/plot-data`, `POST /thermal-cvd/surface-data`, `GET /thermal-cvd/timeline`, `GET /thermal-cvd/bo-progress`, `GET /thermal-cvd/results`, `POST /thermal-cvd/reload` |
| **Experiments / Templates / Other** | `/api/experiments/*`, `/api/datasets/import-templates`, `/api/notifications/*`, `POST /api/support/contact` |

---

## Docker

The backend includes [`backend/Dockerfile`](backend/Dockerfile) configured for `uvicorn` on `${PORT:-8080}`:
```bash
cd backend
docker build -t quantum-materials-api .
docker run -p 8080:8080 --env-file .env quantum-materials-api
```

---

## Testing

- **Backend compilation check:**
  ```bash
  python -m compileall backend/app backend/server.py
  ```
- **Cross-user email isolation check** (with the backend running):
  ```bash
  python tests/test_user_email_isolation.py
  ```
- **Frontend production build:**
  ```bash
  cd frontend && npm run build
  ```

# GridPulse — Real-Time Utility Outage Reporting & Dispatch Platform

**GridPulse** is a full-stack mobile, web, and API platform for reporting, clustering, prioritizing, and resolving electricity and water utility outages in real time.

## Key Features

- **Citizen Mobile App (Expo + React Native + TypeScript):**
  - Phone + password authentication with persistent session storage
  - Live nearby outage map and cluster join suggestions
  - Fault reporting with GPS coordinates, severity/impact selection, and photo/video evidence uploads
  - Real-time report timeline, technician ETA & resolution estimates, visit availability/reschedule updates, 4-digit completion verification, and technician reviews
- **Operations Command Dashboard (React + Vite + Leaflet + Tailwind):**
  - Interactive live map with outage cluster markers and heatmap visualization
  - Priority queue sorted by urgency, impact, or recency with filtering by utility type and status
  - Photo/video evidence inspection, technician assignment with ETA/resolution estimates, and cluster status updates
- **Clustering & Scoring Backend (Python FastAPI + scikit-learn + SQLite):**
  - Automatic spatial clustering of active reports using `DBSCAN` (Haversine distance with dynamic radius)
  - Priority scoring based on severity, report density, recency, hazard indicators, and utility type
  - Automated report timeline events, completion verification codes, and user notifications

## Architecture

```text
GridPulse/
├── backend/              # FastAPI server + SQLite + DBSCAN clustering
│   ├── app/
│   │   ├── main.py       # API routes & static media serving
│   │   ├── auth.py       # Authentication & session helpers
│   │   ├── db.py         # SQLite schema & seed initialization
│   │   ├── ml.py         # DBSCAN clustering & priority scoring
│   │   ├── schemas.py    # Pydantic request/response models
│   │   ├── services.py   # Clustering, assignment & verification logic
│   │   └── uploads/      # Uploaded photo/video evidence
│   └── requirements.txt
│
├── mobile/               # Expo + React Native citizen app
│   ├── src/
│   │   ├── screens/      # Home, ReportFault, MyReports, Notifications, Login, Register
│   │   ├── components/   # LiveClusterMap, SeveritySlider, ProgressCircle, etc.
│   │   ├── context/      # AuthContext
│   │   ├── api/          # API client & dynamic host resolution
│   │   └── theme.ts
│   ├── scripts/
│   │   └── start-expo.cjs
│   ├── App.tsx
│   └── package.json
│
├── admin/                # React + Vite operations dashboard
│   ├── src/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── styles.css
│   ├── index.html
│   └── package.json
│
└── README.md
```

## Prerequisites

- **Python 3.11+** (`python --version`)
- **Node.js 20+** (`node --version`, `npm --version`)
- **Expo Go** (optional, for testing the mobile app on a physical device)

## Quick Start

### 1. Clone the Repository

```powershell
git clone https://github.com/mayur777-ui/GridPulse.git
cd GridPulse
```

### 2. Start the Backend (FastAPI)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

- Health check: `http://127.0.0.1:8000/health` (`{"status":"ok"}`)
- Database: `backend/gridpulse.db` (auto-created on startup)

### 3. Start the Operations Dashboard (React + Vite)

```powershell
cd admin
npm install
npm run dev
```

- Dashboard URL: `http://127.0.0.1:5173`
- Connects to the backend at `http://127.0.0.1:8000` (configured in `admin/src/App.tsx`)

### 4. Start the Mobile App (Expo + React Native)

```powershell
cd mobile
npm install
npm start
```

- `mobile/scripts/start-expo.cjs` clears port `8081`, detects your host IP, sets `EXPO_PUBLIC_API_BASE_URL`, and launches Expo (trying tunnel first, then LAN).
- Optional overrides in PowerShell:
  ```powershell
  $env:EXPO_HOST_IP="192.168.1.8"
  $env:EXPO_PUBLIC_API_BASE_URL="http://192.168.1.8:8000"
  npm start
  ```

## API Overview

- **Health & Auth:** `GET /health`, `POST /auth/register`, `POST /auth/login`, `GET /me`
- **Citizen Reporting:** `POST /upload`, `POST /reports`, `GET /reports/me`, `GET /reports/nearby`, `GET /reports/suggestions`, `GET /technicians/options`
- **Resolution & Feedback:** `PATCH /reports/{report_id}/availability`, `POST /reports/{report_id}/confirm-resolution`, `POST /reports/{report_id}/review`, `GET /notifications`
- **Operations Dispatch:** `GET /admin/technicians`, `GET /admin/clusters`, `POST /admin/clusters/{cluster_id}/assign`, `PATCH /admin/clusters/{cluster_id}/status`

## Tech Stack

- **Mobile:** React Native, Expo, TypeScript, React Navigation, `react-native-maps`, `expo-location`, `expo-image-picker`, `expo-camera`
- **Web:** React, TypeScript, Vite, Tailwind CSS, Leaflet (`react-leaflet`, `leaflet.heat`), Framer Motion, Recharts
- **Backend:** Python, FastAPI, Uvicorn, Pydantic, scikit-learn, SQLite

## Sub-Project Documentation

- [Backend README](backend/README.md)
- [Admin Dashboard README](admin/README.md)
- [Mobile App README](mobile/README.md)

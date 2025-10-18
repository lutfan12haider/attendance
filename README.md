# PrimeAi Enterprise Cloud Attendance – Admin (React + MUI)

Production‑ready admin web app for Attendance & Payroll.  
Built with **React 18 + Vite + TS**, **MUI v5**, **React Query**, **React Router v6**, **Zod**, **DataGrid**, **Recharts**, and **socket.io‑client** (with mock/fallback).

## 🔥 Features

- Dashboard, Live Monitoring, Attendance, Devices, Employees, Payroll, Settings
- KPI cards, summary charts, and DataGrids w/ filters & export
- Payroll Excel export (SheetJS) + Payslip PDF stub (jsPDF)
- Mock auth with JWT‑like object & RoleGuard (ADMIN/HR/BRANCH_MANAGER)
- MUI theme (rounded 16px cards, blue accents), chips, and status pills
- WebSocket mock / polling fallback for *Live*
- i18next scaffold (en), dayjs with `Asia/Karachi` TZ
- Vitest + RTL smoke tests
- .env‑driven base URLs, Axios interceptors (with notistack errors)
- Absolute imports via `@/*`

## 🚀 Quickstart

```bash
npm i
npm run dev
# Production
npm run build
npm run preview
```

## ▶️ Mock Mode (default)

All pages load realistic data from `/src/mocks/*.json` through `api/mockService.ts`.  
Live page pushes periodic fake events.

## 🔁 Switch mocks ↔ real API

Open **`src/api/index.ts`** and toggle:

```ts
export const USE_MOCK = false; // use Axios + real backend
```

Set env:

```
# .env
VITE_API_URL=https://api.primeai.cloud
VITE_WS_URL=wss://api.primeai.cloud/live
```

## 🔗 Switch to FastAPI endpoints

When `USE_MOCK=false`, the adapters call the following server routes:

- `GET /attendance/live`
- `GET /attendance/logs`
- `GET /attendance/summary`
- `GET /devices/status`
- `GET /employees`
- `GET /payroll/monthly`
- `POST /devices`
- `POST /employees`

The Axios base URL is `VITE_API_URL` from `.env`.

## 🧩 Roles & Access

- Roles scaffolded: **ADMIN**, **HR**, **BRANCH_MANAGER**
- `RoleGuard` protects routes; unauthenticated → `/auth/login`
- Mock login writes a JWT‑like object to `localStorage` with a `role` claim

## 📐 Design System

- White base with blue accents, success=green, warning=yellow, error=red, info=blue
- Chips: CHECK_IN=green, CHECK_OUT=red; FACE=blue outline, FINGERPRINT=grey outline
- Cards radius `16px`, soft elevation
- Status dots/pills (green online / grey offline)
- Responsive layout

## ✅ Tests

- Smoke tests: Dashboard, Live, PayrollTable
- Excel export test ensures a valid `.xlsx` buffer is produced

Run tests:

```bash
npm run test
```

## 🌐 Deploy (Vercel)

1. Create a Vercel project and import this repo.
2. Add environment variables `VITE_API_URL`, `VITE_WS_URL`.
3. Build command: `npm run build`; Output: `dist/`.

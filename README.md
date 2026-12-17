# MangroveGuard Dashboard

A coastal mangrove monitoring platform that turns field scans into actionable
stability assessments. The system pairs a mobile YOLOv8-based vision pipeline
with a live web dashboard for conservation teams to review observations,
monitor activity, and trigger intervention protocols.

## Features

- React dashboard with field activity, stability trends, observation logs, and
  intervention protocols.
- Express backend with SQLite persistence (`better-sqlite3`), REST API, and
  Server-Sent Events streams for live updates.
- Device pairing via QR code, device registration, and session tracking.
- Rate limiting on abuse-sensitive endpoints (pairing, batch ingest).
- Graceful shutdown on SIGTERM/SIGINT.
- YOLOv8 integration from a Flutter mobile client that captures and
  classifies mangrove scans in the field.

## System Architecture

Flutter Mobile App          Web Dashboard (this repo)+---------------------+     +----------------------------+| Camera capture      |     | React + Vite SPA           || YOLOv8 inference    | --> | (Dashboard, Logs, Calendar)|| Stability scoring   |     +----------------------------++----------+----------+                 ^|                            | GET /api/scans|  POST /api/scans           | GET /api/scans/events (SSE)v                            ||  POST /api/devices         | GET /api/devices|  POST /api/sessions        | GET /api/sessions|  POST /api/scans/batch     | GET /api/devices/events|  GET  /api/pair/qr         | GET /api/sessions/events|  POST /api/pair/confirm    | GET /api/pair/status|  POST /api/pair/unpair     | GET /api/health+----------------------------------------------+| Express server (server.js)                   || - SQLite persistence in DATA_DIRECTORY       || - REST endpoints + SSE streams               || - Rate limiting + graceful shutdown          |+----------------------------------------------+
### Components

- **React frontend** (`src/`) — Vite + React 19.2.8 SPA with sections for the
  stability index chart, field monitoring card, observation logs, and a
  calendar view. Uses plain CSS (no UI framework) and Server-Sent Events for
  live updates.
- **Express backend** (`server.js`) — REST API and live event streams backed
  by SQLite (`better-sqlite3`) under `DATA_DIRECTORY`. Serves the built
  frontend in production (`dist/`).
- **Flutter mobile client** (`mangroveguardapp/`) — separate repository.
  Captures photos in the field, runs YOLOv8 inference to assess mangrove
  stability, pairs via QR code, and POSTs results to the Express backend.

## API Reference

Full field-level contract (camelCase vs snake_case aliases, idempotency,
error envelopes) is in [`CONTRACT.md`](./CONTRACT.md).

### Scans

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/scans` | List all recorded scans (newest first) |
| `POST` | `/api/scans` | Record a single scan from the Flutter client |
| `POST` | `/api/scans/batch` | Upload a batch of scans (max 50, 25 MB total) |
| `GET` | `/api/scans/events` | SSE stream of scan updates |

### Devices

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/devices` | List registered devices (`isPaired` boolean; token never exposed) |
| `POST` | `/api/devices` | Register or update a device |
| `GET` | `/api/devices/events` | SSE stream of device updates |

### Sessions

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/sessions` | List all sessions (newest first) |
| `POST` | `/api/sessions` | Create or ensure a session |
| `POST` | `/api/sessions/:sessionId/end` | End a session (sets `endedAt`) |
| `GET` | `/api/sessions/events` | SSE stream of session updates |

### Pairing

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/pair/qr` | Generate pairing token + QR code data URL |
| `GET` | `/pair?token=` | Pairing form (HTML) |
| `POST` | `/api/pair/confirm` | Confirm pairing (stores SHA-256 hash of token) |
| `POST` | `/api/pair/unpair` | Unpair a device |
| `GET` | `/api/pair/status?token=` | Check pairing status (dashboard polls this) |

### Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Liveness probe (`{ status: 'ok', db: true }`) |

## Local Setup

### Prerequisites

- Node.js 20+ (Node 22 recommended)
- npm

### Install and run (development)

```bash
npm install
npm run dev          # Vite dev server on http://localhost:5173
The dev server proxies API calls to the Express backend. In another terminalstart the backend:Bashnpm start            # Express on http://localhost:8080
Environment VariablesVariableDefaultDescriptionPORT8080Express server portDATA_DIRECTORY<root>/dataDirectory for SQLite DB and scan imagesPUBLIC_BASE_URL(derived from request headers)Base URL for pairing QR codesSSE_HEARTBEAT_INTERVAL_MS15000SSE heartbeat interval in millisecondsProduction buildBashnpm run build        # outputs static assets to dist/
npm start            # serves dist/ + API on http://localhost:8080
Project Layoutmangroveguardweb/
  src/             React application (App.jsx, components, CSS)
  server.js        Express API + SSE streams + graceful shutdown
  index.html       Vite entry point
  styles.css       Global styles
  vite.config.js
  eslint.config.js
  routes/
    scans.js       Scan CRUD + SSE stream
    devices.js     Device registration + SSE stream
    sessions.js    Session lifecycle + SSE stream
    pair.js        QR pairing, confirm, unpair, status
  services/
    scans.js       Scan normalization, image saving, validation helpers
    validation.js  Request validation middleware + payload limits
    qr.js          Pair token creation/hashing, QR data URL generation
    rate-limit.js  Rate limiter factory
    logger.js      Structured logger
    subscribers.js SSE subscriber sets + notifiers
  db/
    migrate.js     SQLite schema init, v1→v2 migration, seeding, JSON import
  test/            Test suite (node --test)
  data/            SQLite DB + scan-images (created at runtime)
  dist/            Built frontend (production)
  CONTRACT.md      Mobile ⇄ dashboard API contract (source of truth)
DatabaseSQLite (better-sqlite3) with WAL journal mode. Schema v2 enforces foreignkeys between scans, sessions, and devices, with an 'unknown' sentineldevice for orphaned references. Migration runs automatically on startup.Seed data: ~1,008 scans across 40 tree IDs over 12 months, plus 3 demodevices and 3 sessions (seeded only on empty databases).Legacy JSON scan files can be imported via migrateFromJson().LicenseMIT
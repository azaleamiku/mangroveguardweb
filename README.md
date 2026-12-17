# MangroveGuard Dashboard

A coastal mangrove monitoring platform that turns field scans into actionable
stability assessments. The system pairs a mobile YOLOv8-based vision pipeline
with a live web dashboard for conservation teams to review observations,
monitor activity, and trigger intervention protocols.

## Features

- React dashboard with field activity, stability trends, observation logs,
  intervention protocols, device/session monitoring, and a calendar view.
- Express backend with SQLite persistence (`better-sqlite3`), REST API, and
  Server-Sent Events streams for live updates.
- Device pairing via QR code, device registration, and session tracking.
- Rate limiting on abuse-sensitive endpoints: `/api/pair` (30 requests/min)
  and `/api/scans/batch` (60 requests/min) per IP.
- Graceful shutdown on SIGTERM/SIGINT, with a 10-second forced-exit fallback.
- YOLOv8 integration from the Flutter mobile client that captures and
  classifies mangrove scans in the field.

## System Architecture

```text
Flutter app (mangroveguardapp)                 Express dashboard (this repo)
┌──────────────────────────────┐  HTTPS/JSON   ┌────────────────────────────────┐
│ Camera capture / QR pairing  │ ─────────────► │ Express API (server.js)        │
│ YOLOv8 inference             │                │ SQLite (better-sqlite3)        │
│ Stability classification     │                │ REST endpoints + SSE streams   │
└──────────────┬───────────────┘                └──────────────┬─────────────────┘
               │ local SQLite + sync queue                     │
               └──── pending scans upload ─────────────────────┘
```

### Components

- **React frontend** (`src/`) — Vite + React 19.2.8 SPA with Dashboard, Logs,
  Calendar, Devices, and Sessions pages. Components include the header,
  sidebar, stability chart, health score, and icon set. Uses plain CSS (no
  UI framework) and Server-Sent Events for live updates.
- **Express backend** (`server.js`) — REST API and live event streams backed
  by SQLite (`better-sqlite3`) under `DATA_DIRECTORY`. Serves the built
  frontend in production (`dist/`), exposes `/scan-images`, applies rate
  limiting, and handles graceful shutdown.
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
| `POST` | `/api/scans/batch` | Upload a batch of scans (max 50, 25 MB total, 5 MB per scan) |
| `GET` | `/api/scans/events` | SSE stream of scan updates |

Batch ingest skips invalid entries rather than rejecting the whole request
(the response is still `201`), and all valid inserts run in one transaction.

### Devices

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/devices` | List registered devices (`isPaired` boolean; token never exposed; the `unknown` sentinel is excluded) |
| `POST` | `/api/devices` | Register or update a device |
| `GET` | `/api/devices/events` | SSE stream of device updates |

### Sessions

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/sessions` | List all sessions (newest first) |
| `POST` | `/api/sessions` | Create or ensure a session (returns the session record) |
| `POST` | `/api/sessions/:sessionId/end` | End a session (sets `endedAt`; `404` if missing or already ended) |
| `GET` | `/api/sessions/events` | SSE stream of session updates |

### Pairing

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/pair/qr` | Generate pairing token + QR code data URL |
| `GET` | `/pair?token=` | Pairing form (HTML) |
| `POST` | `/api/pair/confirm` | Confirm pairing (stores SHA-256 hash of token) |
| `POST` | `/api/pair/unpair` | Unpair a device |
| `GET` | `/api/pair/status?token=` | Check pairing status (dashboard polls this) |

Pairing tokens are raw UUIDs shown once in the QR payload, stored only as
SHA-256 hashes, and purged when unused for 5 minutes.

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
```

The dev server proxies `/api` requests to the Express backend. In another
terminal, start the backend:

```bash
npm start            # Express on http://localhost:8080
```

### Production build

```bash
npm run build        # outputs static assets to dist/
npm start            # serves dist/ + API on http://localhost:8080
```

### Useful commands

```bash
npm run lint
npm test
```

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8080` | Express server port |
| `DATA_DIRECTORY` | `<repo>/data` | Directory for the SQLite DB (`mangrove.db`) and scan images |
| `PUBLIC_BASE_URL` | derived from request headers | Base URL used in pairing QR codes |
| `SSE_HEARTBEAT_INTERVAL_MS` | `15000` | SSE heartbeat interval in milliseconds |

Request payloads are capped globally at 10 MB by the JSON parser, with
per-route limits of 5 MB per scan, 25 MB per batch, and 8 MB decoded images.

### Project layout

```text
mangroveguardweb/
  src/             React application (pages, components, CSS)
  server.js        Express API + SSE streams + static files + graceful shutdown
  index.html       Vite entry point
  styles.css       Global styles
  vite.config.js   Dev server + /api proxy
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
    migrate.js     Schema init, v1→v2 migration, seeding, JSON import
  test/            Test suite (node --test)
  data/            SQLite DB + scan-images (created at runtime)
  dist/            Built frontend (production)
  CONTRACT.md      Mobile ⇄ dashboard API contract (source of truth)
```

## Database

SQLite (`better-sqlite3`) with WAL journal mode. Schema v2 enforces foreign
keys between scans, sessions, and devices; orphaned references are nulled and
an `unknown` sentinel device is inserted only when such references exist.
`initDb` runs on startup, adds missing columns, backfills scan `deviceId`
from sessions, hashes legacy plaintext pair tokens, and applies the
v1→v2 migration automatically.

Seed data: `seedDatabase(db)` creates about 1,008 scans (12 months × 84),
40 tree IDs, 3 devices, and 3 sessions when the scans table is empty. It is
disabled by default in `server.js` (`//seedDatabase(db)`); uncomment it to
seed an empty database.

Legacy JSON scan files can be imported with the exported
`migrateFromJson(db, root, scansFile)` helper in `db/migrate.js` for one-off
use.

## License

Copyright (c) 2026 Ivan Kly B. Lamason, Elzen Rein Marco Maceda, Dan Coby G. Tabao, and Vincent N. Pensader. All rights reserved.

This repository is made available for viewing and evaluation purposes only. No permission is granted to copy, modify, distribute, or use this software or its associated assets, trademarks, or designs without prior written permission from the copyright holders.
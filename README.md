# HerPath – Women’s Safety Network

**Community-informed safety context for every journey.**

HerPath is an Android-first mobile application for privacy-conscious incident reporting, community verification, reported-risk route comparison, and journey tracking. It is built with React Native (Expo) and an Express + MongoDB API, both written in TypeScript.

[![Backend CI](https://github.com/theShihamAhamed/herpath-womens-safety-network/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/theShihamAhamed/herpath-womens-safety-network/actions/workflows/backend-ci.yml)
[![Frontend CI](https://github.com/theShihamAhamed/herpath-womens-safety-network/actions/workflows/frontend-ci.yml/badge.svg)](https://github.com/theShihamAhamed/herpath-womens-safety-network/actions/workflows/frontend-ci.yml)
![Expo SDK](https://img.shields.io/badge/Expo_SDK-57-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)

> [!IMPORTANT]
> HerPath is an academic/portfolio project, not an emergency service. It does not guarantee that any route or place is safe, and it does not contact police, emergency services, or trusted contacts. In an emergency, contact your local emergency number.

[Documentation](docs/README.md) · [Backend guide](backend/README.md) · [API contracts](docs/05-api-and-auth-contracts.md) · [Architecture decisions](docs/decisions)

---

## Table of Contents

- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Screenshots](#screenshots)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Core Workflows](#core-workflows)
- [Database Design](#database-design)
- [API Documentation](#api-documentation)
- [Authentication, Security and Privacy](#authentication-security-and-privacy)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Testing and Quality Checks](#testing-and-quality-checks)
- [Technical Design Decisions](#technical-design-decisions)
- [Challenges and Limitations](#challenges-and-limitations)
- [Future Enhancements](#future-enhancements)
- [Contributors](#contributors)
- [License](#license)

---

## About the Project

People choosing a route often have little local context about what others have experienced there, and reporting an incident can feel risky if it exposes the reporter’s identity or exact location.

HerPath explores a software response to both problems:

- **Share context without exposing precise places.** Public incident locations are generalised to hexagonal map cells.
- **Treat reports as claims, not facts.** Other users can support, dispute, or mark reports as resolved, and moderators can review them.
- **Inform route choices.** Alternative routes are compared using nearby community reports.
- **Follow a journey.** Users can track progress, check in, receive local deviation alerts, and record an outcome.

**Intended users** are women and other people who want community safety context while travelling, plus moderators who maintain report quality. Anonymous use is supported, so an account is not required to get started.

**Scope:** a mobile client and a REST API, developed by a four-person team. There is no hosted deployment or published app-store build.

---

## Key Features

### Accounts and access

- Anonymous-first startup: a session is created without a name or email
- Optional registration and sign-in with email and password
- Session restoration, refresh-token rotation, and logout
- `USER` and `MODERATOR` roles, with role-protected screens and API routes

### Incident reporting

- Three-step report flow: what happened, where, and review
- Categories: harassment, theft, assault, stalking, other
- Severity levels from low to critical, with an optional 500-character description
- Choice of **exact private location** or **approximate area only**
- Personal “My Reports” history with cursor pagination
- Idempotent submission, so a retried request does not create a duplicate

### Community safety map

- Public incident markers with approximate area polygons
- Filters for category, severity, date, and time of day
- Area summary with totals and category/severity breakdowns
- Nearby support places (police, medical, emergency, women’s support, counselling) from OpenStreetMap

### Route planning and journeys

- Destination and nearby-place search
- Walking, driving, and cycling routing in the API
- Route comparison and recommendation based on reported risk, with a plain-language explanation
- Foreground location tracking, manual check-ins, and arrival confirmation
- Local notifications for route deviation and arrival
- Journey history, outcomes (`SAFE_CONFIRMED`, `INCIDENT_REPORTED`, `UNKNOWN`), and personal analytics

### Community verification and moderation

- `SUPPORT`, `RESOLVED`, `DISPUTE`, and `UNSURE` feedback with a deterministic evidence model
- Abuse flagging with priority levels (privacy violations are `URGENT`, harmful content is `HIGH`)
- Moderator queue: claim, release, decide, and reopen cases
- Decisions: no action, hide, restore, archive, or archive as duplicate
- Append-only audit history and optimistic concurrency checks

> The **Safety Updates** screen is currently an empty-state placeholder. Push notifications, SOS alerts, and emergency-contact sharing are **not** implemented.

---

## Screenshots

Screenshots have not been added yet. The repository contains only application icon and splash assets.

| Map and reports | Report flow | Route comparison |
|:---:|:---:|:---:|
| _Placeholder: community map_ | _Placeholder: location privacy step_ | _Placeholder: recommended route_ |

| Journey tracking | Safety analytics | Moderator review |
|:---:|:---:|:---:|
| _Placeholder: active journey_ | _Placeholder: analytics screen_ | _Placeholder: case review_ |

<!--
To add screenshots:
1. Save PNG files in docs/screenshots/ (use test data and a location that is not your home or campus).
2. Replace each placeholder cell with, for example:
   <img src="docs/screenshots/map.png" width="240" alt="Community safety map">
Suggested names: map.png, report-location.png, route-comparison.png,
journey-tracking.png, analytics.png, moderator-case.png
-->

---

## Technology Stack

Versions are those declared in [`frontend/package.json`](frontend/package.json) and [`backend/package.json`](backend/package.json).

| Area | Technologies |
|---|---|
| **Mobile client** | React Native 0.86.3, React 19.2.3, Expo SDK 57, Expo Router ~57.0 |
| **Maps and device** | react-native-maps 1.27.2, expo-location, expo-notifications |
| **Styling and UI** | React Native `StyleSheet`, shared theme tokens, `@expo/vector-icons`, Reanimated 4.5, Gesture Handler |
| **State management** | React Context, hooks, and reducers (no external state library) |
| **Backend** | Node.js ≥ 22, Express 5.2, TypeScript 6.0 (ES modules) |
| **Database** | MongoDB with Mongoose 9.9 |
| **Authentication** | `jose` 6 (HS256 JWT), rotating opaque refresh tokens, `argon2` 0.45, Expo SecureStore |
| **Validation and protection** | Zod 4, Helmet 8, CORS, express-rate-limit 8 |
| **Geospatial** | h3-js 4.5, MongoDB `2dsphere` queries |
| **External services** | Geoapify (tiles, geocoding, places), OSRM-based OpenStreetMap routing, Overpass API |
| **Logging** | Pino 10, pino-http 11 |
| **Testing** | Vitest 4, Supertest 7, mongodb-memory-server 11, Jest 29, React Native Testing Library 13 |
| **Tooling and CI** | ESLint, `tsc`, tsx, GitHub Actions |
| **Real-time transport** | None; the client uses HTTP requests |
| **Deployment** | No deployment or container configuration in the repository |

---

## System Architecture

The system is a **modular monolith**: one Expo client and one Express API organised into feature modules, backed by one MongoDB database.

```mermaid
flowchart LR
    subgraph Client["Expo React Native app"]
        UI["Screens (Expo Router)"]
        Features["Features: auth, map, incidents,<br/>routing, journeys, moderation"]
        APIClient["API client<br/>with token recovery"]
        Device["Location, local notifications,<br/>SecureStore"]
        UI --> Features
        Features --> APIClient
        Features --> Device
    end

    subgraph Server["Express API (/api/v1)"]
        MW["Helmet, CORS, rate limits,<br/>validation, auth"]
        Auth["auth and users"]
        Inc["incidents"]
        Comm["community verification"]
        Mod["moderation"]
        Map["map"]
        Route["routes"]
        Journey["journeys"]
        MW --> Auth & Inc & Comm & Mod & Map & Route & Journey
    end

    DB[("MongoDB<br/>replica set")]
    Geo["Geoapify"]
    OSRM["OSRM routing servers"]
    Overpass["Overpass API"]

    APIClient -->|"HTTP + JSON, Bearer token"| MW
    UI -->|"Android map tiles"| MW
    Auth & Inc & Comm & Mod & Map & Route & Journey --> DB
    Map -->|"raster tiles"| Geo
    Route -->|"search and places"| Geo
    Route -->|"directions"| OSRM
    Map -->|"support places"| Overpass
```

The Geoapify API key stays on the server. On Android, map tiles are proxied through the backend. Notifications are generated on the device, with no server-side delivery.

---

## Core Workflows

### 1. Session start and token rotation

```mermaid
sequenceDiagram
    participant App
    participant API
    participant DB as MongoDB
    App->>App: Read refresh token from SecureStore
    alt No stored token
        App->>API: POST /auth/anonymous
        API->>DB: Create user and session
    else Token exists
        App->>API: POST /auth/refresh
        API->>DB: Find session by token hash
        alt Rotated token is reused
            API->>DB: Revoke all active sessions of the user
            API-->>App: 401 INVALID_REFRESH_TOKEN
            App->>API: POST /auth/anonymous
        else Valid
            API->>DB: Create new session, revoke the old one
        end
    end
    API-->>App: Access token, refresh token, user
    App->>App: Store refresh token in SecureStore
    App->>API: GET /auth/me
```

### 2. Privacy-preserving incident report

```mermaid
sequenceDiagram
    actor User
    participant App
    participant API
    participant DB as MongoDB
    User->>App: Choose category, severity, time, location mode
    App->>API: POST /incidents with clientSubmissionId
    API->>API: Authenticate and validate
    API->>DB: Look up reporter and submission ID
    alt Same content already stored
        API-->>App: 200 existing report
    else New report
        API->>API: Apply report quota
        API->>API: Derive H3 resolution 8 cell and its centre
        API->>DB: Store private point (optional) and public location
        API-->>App: 201 created
    end
```

### 3. Community feedback and moderation

```mermaid
sequenceDiagram
    actor Member
    actor Moderator
    participant API
    participant DB as MongoDB
    Member->>API: POST /incidents/:id/feedback
    API->>DB: Transaction: save feedback, recompute evidence
    Member->>API: POST /incidents/:id/flags
    API->>DB: Transaction: save flag, queue case, write audit entry
    Moderator->>API: GET /moderation/cases
    Moderator->>API: POST /moderation/cases/:caseId/claim
    Moderator->>API: POST /moderation/cases/:caseId/decision
    API->>API: Check role, assignment and revisions
    API->>DB: Transaction: update case and incident, append audit entry
    API-->>Moderator: Updated case
```

A reporter cannot give feedback on or flag their own report, and a moderator cannot decide a case about their own report.

### 4. Route comparison and journey tracking

```mermaid
sequenceDiagram
    actor User
    participant App
    participant API
    participant Router as OSRM server
    participant DB as MongoDB
    User->>App: Select destination
    App->>API: GET /routes/recommendation
    API->>Router: Request alternative routes
    API->>DB: Find public reports near sampled route points
    API-->>App: Scored routes and explanation
    User->>App: Accept location consent and start
    App->>API: POST /journeys/start
    loop While the tracking screen is active
        App->>API: PUT /journeys/location
        opt More than 100 m from route, first time only
            App->>User: Local deviation alert
            App->>API: PUT /journeys/deviation
        end
    end
    App->>User: Arrival prompt within 50 m
    User->>App: Confirm arrival
    App->>API: PUT /journeys/finish
    API->>DB: Complete journey and purge tracked points
    App->>API: POST /journeys/outcome
```

### Route risk model

For each route, the API samples up to 15 points and finds public reports within 150 m of each. Each report is counted once:

```text
riskScore = Σ (severityWeight / 5 × e^(−ageInDays / 30)) / max(distanceKm, 0.1)

severityWeight: LOW = 1, MEDIUM = 3, HIGH = 4, CRITICAL = 5
```

The lowest score is recommended. This is a heuristic ranking of *reported* incidents, not a validated prediction of safety.

### Community evidence rules

| Rule | Value |
|---|---|
| Minimum weight for `SUPPORTED` or `LIKELY_RESOLVED` | 3 (each response currently weighs 1) |
| Required share of directional responses | At least two thirds |
| Opposing weight that blocks either state | 2 or more |
| `CONFLICTED` | At least two positions with weight 2 or more |
| Feedback stops counting after | 30 days |
| Cooldown before changing a response | 15 minutes |

---

## Database Design

```mermaid
erDiagram
    USER ||--o{ SESSION : has
    USER ||--o{ INCIDENT : reports
    USER ||--o{ JOURNEY : takes
    USER ||--o{ INCIDENT_FEEDBACK : submits
    USER ||--o{ INCIDENT_FLAG : raises
    INCIDENT ||--o{ INCIDENT_FEEDBACK : receives
    INCIDENT ||--o| EVIDENCE_SNAPSHOT : summarised_by
    INCIDENT ||--o{ INCIDENT_FLAG : receives
    INCIDENT ||--o| MODERATION_CASE : reviewed_in
    MODERATION_CASE ||--o{ AUDIT_LOG : records
    USER |o--o{ MODERATION_CASE : assigned_to

    USER {
        ObjectId _id
        string accountType
        string role
        string status
        string email
        string passwordHash
    }
    SESSION {
        ObjectId userId
        string refreshTokenHash
        date expiresAt
        date revokedAt
    }
    INCIDENT {
        ObjectId reporterId
        string category
        string severity
        date occurredAt
        string visibilityState
        string communityState
        string moderationState
        point privateLocation
        string publicCellId
        point publicLocation
    }
    INCIDENT_FEEDBACK {
        ObjectId incidentId
        ObjectId actorId
        string response
        string state
    }
    EVIDENCE_SNAPSHOT {
        ObjectId incidentId
        object weightedScores
        int evidenceRevision
        date nextEvaluationAt
    }
    INCIDENT_FLAG {
        ObjectId incidentId
        ObjectId actorId
        string reason
    }
    MODERATION_CASE {
        ObjectId incidentId
        ObjectId assignedModeratorId
        string state
        string priority
        int caseRevision
    }
    AUDIT_LOG {
        ObjectId caseId
        ObjectId incidentId
        ObjectId moderatorId
        string action
        string reason
    }
    JOURNEY {
        ObjectId userId
        object origin
        object destination
        object selectedRoute
        string status
        string outcome
    }
```

| Collection | Responsibility | Notable integrity rules |
|---|---|---|
| `User` | Anonymous and registered identities | Unique email for registered accounts; anonymous accounts cannot hold name, email, or password |
| `Session` | Refresh-token sessions | Only the token hash is stored; TTL index removes expired sessions |
| `Incident` | Reports and lifecycle state | Public point must be the centre of the public H3 cell |
| `IncidentFeedback` | Community responses and their history | One `ACTIVE` response per user per incident |
| `IncidentEvidenceSnapshot` | Computed evidence totals | One per incident; totals must be consistent |
| `IncidentFlag` | Abuse or accuracy flags | Immutable; one per user per incident |
| `ModerationCase` | Review queue and resolution | One per incident; revision-checked updates |
| `ModerationAuditLog` | History of system and moderator actions | Append-only, enforced by Mongoose middleware |
| `Journey` | Trip state and outcome | One `ACTIVE` journey per user |

Immutability rules are enforced at the application layer. Someone with direct database access could still change records.

---

## API Documentation

Base path: `/api/v1`. “Token” means an `Authorization: Bearer <accessToken>` header. Anonymous and registered users both receive tokens.

### Health and authentication

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/health` | API and database status | Public |
| POST | `/auth/anonymous` | Create an anonymous session | Public |
| POST | `/auth/register` | Create a registered account | Public |
| POST | `/auth/login` | Sign in | Public |
| POST | `/auth/refresh` | Rotate tokens | Refresh token in body |
| POST | `/auth/logout` | Revoke a session | Refresh token in body |
| GET | `/auth/me` | Current user | Token |

### Incidents, verification and flags

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/incidents` | Submit a report | Token |
| GET | `/incidents/location-cells` | Selectable approximate areas | Token |
| GET | `/incidents/mine` | Own reports, paginated | Token |
| POST | `/incidents/:incidentId/feedback` | Add or replace feedback | Token, not the reporter |
| DELETE | `/incidents/:incidentId/feedback` | Withdraw own feedback | Token |
| GET | `/incidents/:incidentId/verification` | Evidence summary and own response | Token |
| GET | `/incidents/:incidentId/feedback/eligibility` | Whether feedback is allowed now | Token |
| POST | `/incidents/:incidentId/flags` | Flag a report | Token, not the reporter |

### Moderation (role: `MODERATOR`)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/moderation/cases` | Filterable, paginated queue |
| GET | `/moderation/cases/:caseId` | Case detail |
| GET | `/moderation/cases/:caseId/audits` | Audit history |
| POST | `/moderation/cases/:caseId/claim` | Claim a queued case |
| POST | `/moderation/cases/:caseId/release` | Release an assigned case |
| POST | `/moderation/cases/:caseId/decision` | Decide an assigned case |
| POST | `/moderation/cases/:caseId/reopen` | Reopen a resolved case |

### Map and routes

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/map/incidents` | Public reports in a viewport (`swLat`, `swLng`, `neLat`, `neLng`) | Public |
| GET | `/map/area-summary` | Totals around a point (`lat`, `lng`, `radius`) | Public |
| GET | `/map/support-places` | Nearby support places (`latitude`, `longitude`, `radius`) | Public |
| GET | `/map/tiles/:z/:x/:y` | Proxied raster tile | Public |
| GET | `/routes/destinations/search` | Destination search (`q`, optional `lat`, `lng`) | Public |
| GET | `/routes/alternatives` | Alternative routes (`origin`, `destination`, `mode`) | Public |
| GET | `/routes/recommendation` | Risk-scored routes and recommendation | Public |

### Journeys and analytics

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/journeys/start` | Start a journey | Token |
| PUT | `/journeys/location` | Append a location point | Token, owner |
| PUT | `/journeys/checkin` | Record a check-in | Token, owner |
| PUT | `/journeys/deviation` | Record a route deviation | Token, owner |
| PUT | `/journeys/finish` | Complete a journey | Token, owner |
| PUT | `/journeys/cancel` | Cancel an active journey | Token, owner |
| POST | `/journeys/outcome` | Set the outcome | Token, owner |
| GET | `/journeys/history` | Own journeys | Token |
| GET | `/journeys/:id` | Journey detail | Token, owner |
| GET | `/analytics/summary` | Own journey statistics | Token |

### Examples

All values below are illustrative.

**Submit a report**

```http
POST /api/v1/incidents
Authorization: Bearer <accessToken>
Content-Type: application/json
```

```json
{
  "clientSubmissionId": "3f1c2b9a-7d4e-4c1a-9b2f-5e8d6a0c1b23",
  "category": "HARASSMENT",
  "severity": "MEDIUM",
  "occurredAt": "2026-01-15T18:30:00+05:30",
  "description": "Example description",
  "location": {
    "mode": "EXACT_PRIVATE",
    "privateLocation": { "type": "Point", "coordinates": [79.8612, 6.9271] }
  }
}
```

GeoJSON coordinates are ordered `[longitude, latitude]`. For approximate reporting, send `{ "mode": "APPROXIMATE_ONLY", "selectedAreaCellId": "<H3 resolution 8 cell>" }`.

```json
{
  "success": true,
  "data": {
    "id": "665f1c2e9a1b2c3d4e5f6a7b",
    "category": "HARASSMENT",
    "severity": "MEDIUM",
    "status": "PUBLISHED_UNVERIFIED",
    "occurredAt": "2026-01-15T13:00:00.000Z",
    "createdAt": "2026-01-15T13:05:00.000Z",
    "supportCount": 0,
    "locationMode": "EXACT_PRIVATE",
    "description": "Example description"
  },
  "meta": {}
}
```

**Request a route recommendation** (here, coordinates are `lat,lng`)

```http
GET /api/v1/routes/recommendation?origin=6.9271,79.8612&destination=6.9147,79.8730&mode=walking
```

**Error format**

```json
{
  "success": false,
  "error": {
    "code": "AUTHENTICATION_REQUIRED",
    "message": "Authentication is required",
    "details": []
  },
  "requestId": "0b6f2a5e-1c2d-4e3f-8a9b-7c6d5e4f3a2b"
}
```

---

## Authentication, Security and Privacy

### Implemented controls

| Area | Control |
|---|---|
| Passwords | Argon2id (19 MiB memory, 2 iterations); dummy verification reduces login timing differences |
| Access tokens | HS256 JWT, 15 minutes by default, with issuer and audience checks |
| Server-side revocation | Each authenticated request also checks the session, user status, and role in the database |
| Refresh tokens | 48 random bytes, stored as SHA-256 hashes, rotated on use, with reuse detection |
| Device storage | Refresh token kept in Expo SecureStore on native platforms; not persisted on web |
| Authorisation | Role middleware for moderation; ownership checks on journeys and reports |
| Input validation | Zod schemas, mostly strict; 100 KB JSON body limit |
| Abuse resistance | Global, authentication, tile, report, feedback, and flag rate limits |
| HTTP hardening | Helmet headers, CORS allow-list, `X-Powered-By` disabled, request IDs |
| Configuration | Startup validation; token secret of at least 32 characters, 64 in production |
| Error handling | Unexpected errors return a generic message without internal details |

### Location and identity privacy

- Public incident responses omit the reporter, description, and exact coordinates.
- Public locations are the centre of an H3 resolution 8 cell (about 0.74 km² on average).
- Approximate-only reports never store an exact point.
- Tracked path points, check-in points, and deviation coordinates are **purged when a journey is completed or cancelled**. Journeys left active for 24 hours are expired the next time the API touches them or when reconciliation runs.
- Community feedback and flag records are not exposed with the actor’s identity.

### Known gaps to address before real-world use

These are **not** implemented protections:

- **Request URLs are logged with their query strings and client IP address.** Map and route requests carry coordinates in the query string, so those coordinates reach the server logs.
- The minimum password length is only 4 characters.
- Exact private incident locations, and journey origins, destinations, and planned routes, are stored without field-level encryption. The journey fields remain after completion.
- There is no email verification, password reset, account deletion, or data export.
- Map and routing endpoints are public and can consume third-party quota.
- Coordinates and search text are sent to third-party map and routing services.
- Anonymous does not mean untraceable: reports are linked to an internal user ID, and servers see IP addresses.
- `npm audit` reports vulnerable dependencies in both projects, including critical findings. These need review before any deployment.

### Secrets

Keep `.env` files out of version control. Variables prefixed with `EXPO_PUBLIC_` are bundled into the app and must never contain secrets.

---

## Project Structure

```text
herpath-womens-safety-network/
├── .github/workflows/          # Backend and frontend CI
├── backend/
│   ├── src/
│   │   ├── common/             # Errors, middleware, response helpers
│   │   ├── config/             # Environment, database, logger
│   │   ├── modules/
│   │   │   ├── auth/                    # Sessions, tokens, passwords
│   │   │   ├── users/                   # User model and roles
│   │   │   ├── incidents/               # Reports, location privacy, lifecycle
│   │   │   ├── community-verification/  # Feedback and evidence rules
│   │   │   ├── moderation/              # Flags, cases, audit log
│   │   │   ├── map/                     # Viewport data, tiles, support places
│   │   │   ├── routes/                  # Search, directions, risk scoring
│   │   │   └── journeys/                # Tracking lifecycle and analytics
│   │   ├── scripts/            # Migration, reconciliation, role promotion
│   │   ├── app.ts              # Express composition
│   │   └── server.ts           # Startup and graceful shutdown
│   └── tests/                  # unit/ and integration/
├── frontend/
│   ├── app/                    # Expo Router routes
│   │   ├── (auth)/             # Sign in, sign up
│   │   ├── (tabs)/             # Map, Report, Profile
│   │   ├── journey/            # Intro, tracking, history, analytics
│   │   └── moderator/          # Queue and case review
│   └── src/
│       ├── features/           # alerts, auth, community-verification, incidents,
│       │                       # journeys, map, moderation, routing
│       ├── services/api/       # HTTP client and token recovery
│       ├── components/         # Shared UI
│       └── config/             # Environment and journey thresholds
└── docs/                       # Product, architecture, privacy, ADRs, UX
```

---

## Getting Started

### Prerequisites

- **Node.js 22 or later** and npm
- **Git**
- **MongoDB running as a replica set** (MongoDB Atlas works). Feedback, flagging, and moderation use transactions, which fail on a standalone server.
- **Expo Go** compatible with SDK 57 on an Android device, or an Android emulator
- A **Geoapify API key** for Android map tiles and destination search

### 1. Clone the repository

```bash
git clone https://github.com/theShihamAhamed/herpath-womens-safety-network.git
cd herpath-womens-safety-network
```

### 2. Set up the database

Use an Atlas connection string, or start a local single-node replica set with Docker:

```bash
docker run -d --name herpath-mongo -p 127.0.0.1:27017:27017 mongo:7 --replSet rs0 --bind_ip_all
docker exec herpath-mongo mongosh --eval "rs.initiate({_id:'rs0',members:[{_id:0,host:'localhost:27017'}]})"
```

If the second command fails, wait a few seconds for MongoDB to start and run it again.

### 3. Configure and start the backend

```bash
cd backend
npm ci
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
```

Generate a token secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Edit `backend/.env`:

```dotenv
MONGODB_URI=mongodb://localhost:27017/herpath?replicaSet=rs0
ACCESS_TOKEN_SECRET=<paste-the-generated-value>
GEOAPIFY_API_KEY=<your-geoapify-key>
```

Start the API:

```bash
npm run dev
```

The API runs at `http://localhost:4000/api/v1`. Check it at `http://localhost:4000/api/v1/health`.

<details>
<summary><strong>All backend environment variables</strong></summary>

| Variable | Default | Purpose |
|---|---|---|
| `NODE_ENV` | `development` | `development`, `test`, or `production` |
| `PORT` | `4000` | API port |
| `MONGODB_URI` | _required_ | MongoDB connection string |
| `ACCESS_TOKEN_SECRET` | _required_ | JWT signing secret |
| `ACCESS_TOKEN_TTL` | `15m` | 60 seconds to 1 hour |
| `REFRESH_TOKEN_TTL_DAYS` | `30` | 1 to 90 |
| `JWT_ISSUER` / `JWT_AUDIENCE` | `herpath-api` / `herpath-mobile` | Token claims |
| `CORS_ORIGINS` | `http://localhost:8081` | Comma-separated allow-list |
| `LOG_LEVEL` | `info` | Pino log level |
| `TRUST_PROXY` | `false` | Enable behind a trusted reverse proxy |
| `GEOAPIFY_API_KEY` | _unset_ | Tiles and search are unavailable without it |
| `OVERPASS_API_URL` | Public Overpass endpoint | Support-place provider |
| `RATE_LIMIT_WINDOW_MS` / `RATE_LIMIT_MAX` | `900000` / `200` | Global limit |
| `AUTH_RATE_LIMIT_MAX` | `10` | Must be lower than the global limit |
| `MAP_TILE_RATE_LIMIT_WINDOW_MS` / `_MAX` | `900000` / `2000` | Tile requests |
| `REPORT_RATE_LIMIT_WINDOW_MS` / `_MAX` | `900000` / `5` | New reports per user |
| `FEEDBACK_RATE_LIMIT_WINDOW_MS` / `_MAX` | `900000` / `10` | Feedback changes per user |
| `FLAG_RATE_LIMIT_WINDOW_MS` / `_MAX` | `900000` / `5` | Flags per user |

</details>

### 4. Configure and start the mobile app

In a second terminal, from the repository root:

```bash
cd frontend
npm ci
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
```

Set the API address in `frontend/.env` for your target:

```dotenv
# Physical device on the same network (use your computer's LAN IP)
EXPO_PUBLIC_API_BASE_URL=http://192.168.1.20:4000/api/v1

# Android emulator
# EXPO_PUBLIC_API_BASE_URL=http://10.0.2.2:4000/api/v1
```

```bash
npm run start
```

Scan the QR code with Expo Go, or press `a` for an Android emulator. The development server typically uses `http://localhost:8081`.

The repository records physical-device verification on Android with Expo Go. iOS has not been verified, web is not a primary target, and a standalone Android build still needs native Google Maps configuration and signing.

### 5. Create a moderator (optional)

Register an account in the app, then run:

```bash
cd backend
npm run user:promote -- moderator@example.com
```

### Maintenance commands

Run these from `backend/`. There is no built-in scheduler.

| Command | Purpose |
|---|---|
| `npm run community:evidence:reconcile -- --dry-run` | Preview evidence that is due for ageing; use `--apply` to update |
| `npm run reconcile:moderation-intake` | Queue conflicted incidents for moderation |
| `npm run journey:lifecycle:reconcile` | Clean up stale or inconsistent journeys |
| `npm run incident:lifecycle:migrate` | Migrate older incident records |

Check each script in [`backend/src/scripts`](backend/src/scripts) for its flags before applying changes.

---

## Testing and Quality Checks

**Backend**

```bash
cd backend
npm run typecheck
npm run lint
npm test
npm run build
```

Integration tests use `mongodb-memory-server`, which downloads a MongoDB binary on first use. CI runs test files serially (`npm test -- --no-file-parallelism`).

**Frontend**

```bash
cd frontend
npm run typecheck
npm run lint
npm test
```

The test suites cover authentication, location privacy, rate limiting, idempotency, moderation concurrency, transaction rollback, the API client, and journey tracking. The project’s [status record](docs/status/implementation-status.md) lists 323 backend tests and 63 frontend tests passing in CI at the completion checkpoint. There is no end-to-end suite or coverage threshold.

---

## Technical Design Decisions

The “Why” column combines documented intent with reasoning inferred from the code. The [architecture decision records](docs/decisions) are the authoritative source for documented decisions.

| Decision | Why | Trade-off |
|---|---|---|
| Expo and React Native | One TypeScript codebase with device location, notifications, and secure storage | Native features are constrained by Expo and Expo Go |
| Feature-based modular monolith | Clear ownership for a four-person team without distributed-system overhead | All modules deploy and scale together |
| MongoDB | GeoJSON indexing and flexible documents for geospatial data | Cross-document consistency needs transactions and a replica set |
| H3 cells for public locations | Consistent, predictable generalisation | Less precise map and route analysis |
| Separate visibility, community, and moderation states | Community opinion and moderator action can change independently | More transition rules to maintain |
| Short-lived JWTs with database session checks | Allows immediate revocation and role changes | A database lookup on every authenticated request |
| Client-generated idempotency IDs | Safe retries on unreliable mobile networks | Extra indexes and conflict handling |
| Revision checks in moderation | Prevents moderators overwriting each other’s work | Clients must refresh after a conflict |
| Backend proxy for Geoapify | Keeps the provider key out of the app | Tile traffic passes through the API |
| Rule-based risk score | Explainable and testable without training data | Not validated against real-world outcomes |
| HTTP updates instead of WebSockets | Sufficient while no one else follows a journey live | Would not support live location sharing as is |

---

## Challenges and Limitations

**Data quality and accuracy**

- Results depend on user reports. No reports does **not** mean an area is safe, and under-reporting is likely.
- Public points are H3 cell centres, while the route corridor is only 150 m. A nearby report can be missed, or a farther one included.
- Only 15 points are sampled per route, so long routes can have uncovered gaps.
- Route scores do not discount disputed or likely-resolved reports.
- The route explanation says “recent reports”, but all public reports are included, with older ones weighted less.

**Journey reliability**

- Tracking runs in the foreground only and can stop if the screen is closed or the operating system suspends the app.
- Failed location uploads are not queued, so those points are lost.
- The deviation alert fires once per journey.
- Notifications stay on the user’s device. Nobody else is alerted.
- GPS accuracy varies with surroundings and device.

**Operations and scale**

- No offline mode.
- Rate limits and the support-place cache are held in memory, so they reset on restart and are not shared between instances.
- Evidence ageing and conflict intake depend on manually run scripts.
- Public routing and Overpass servers have usage limits and no availability guarantee for this project.
- There is no monitoring, alerting, deployment pipeline, or load testing.

Security and privacy gaps are listed [above](#known-gaps-to-address-before-real-world-use).

---

## Future Enhancements

All items below are **proposals** and are not implemented.

**Priority: privacy and security**

- Redact coordinates and search text from request logs
- Strengthen the password policy; add email verification and password reset
- Add account and data deletion, retention periods, and encryption of sensitive location fields
- Resolve dependency audit findings and add automated dependency scanning

**Safety features**

- Trusted contacts with explicit, time-limited, revocable location sharing
- An SOS action that clearly communicates its delivery limits
- Background tracking with consent and a visible active indicator
- Queued location updates and offline report drafts
- Push notifications with delivery status

**Quality and operations**

- Time-window and community-state weighting in route scoring
- Scheduled reconciliation jobs
- Shared rate-limit store, caching, and map marker clustering
- End-to-end tests, coverage reporting, and broader accessibility testing (including TalkBack)
- Containerisation, deployment automation, error tracking, and metrics
- Self-hosted or contracted routing and place-data providers

---

## Contributors

HerPath is a **team project**. Component assignments follow [`docs/03-component-ownership.md`](docs/03-component-ownership.md).

| Contributor | Primary area |
|---|---|
| **[Shiham Ahamed](https://github.com/theShihamAhamed)** | Incident reporting, community verification, and moderation (frontend and backend); initial authentication and backend foundation; final stabilisation and integration |
| **Naji Ahmad Javahir** | Community safety map, support places, and shared geospatial utilities |
| **Pasan Sandaruwan** | Destination search, route alternatives, reported-risk comparison, and journey handoff |
| **Rachitha Eshan** | Journey tracking, outcomes, and analytics |

Contributors sometimes worked across these boundaries during integration. See the [commit history](https://github.com/theShihamAhamed/herpath-womens-safety-network/commits/main) for details.

---

## License

This repository does not currently include a license file. No permission to reuse, modify, or redistribute the code is granted by default; contact the contributors first.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Map tiles and geocoding by [Geoapify](https://www.geoapify.com/).

# SafePing

[![License](https://img.shields.io/badge/license-MIT-green.svg)](#license)
[![Frontend](https://img.shields.io/badge/frontend-React%20%2B%20Vite-61dafb.svg)](#tech-stack)
[![Backend](https://img.shields.io/badge/backend-FastAPI-009688.svg)](#tech-stack)
[![Architecture](https://img.shields.io/badge/architecture-real--time%20%2B%20event--driven-111827.svg)](#system-architecture)
[![Status](https://img.shields.io/badge/status-production%20ready-0f766e.svg)](#production-considerations)

> Real-time personal safety and emergency tracking platform for live location sharing, trusted contacts, missed check-in alerts, and instant SOS escalation. 🛡️📍

## Project Overview

SafePing is a full-stack safety platform that helps users start protected safety sessions, share live GPS tracking with trusted contacts, and trigger alerts when a check-in is missed or an emergency occurs. The system is designed for real-time reliability, clear escalation paths, and secure public sharing through tokenized live tracking links.

The product combines a responsive React frontend, a FastAPI backend, event-driven background workers, and push channels such as WhatsApp, SMS, email, and optional push notifications. It is intended to feel lightweight for users while still behaving like a production-grade safety system behind the scenes.

## Problem Statement

Personal safety tools often fail in one of three ways: they are too slow to update, too difficult to use in an emergency, or too fragile to trust when network quality drops. Many solutions also overcomplicate location sharing, leaving users and trusted contacts confused at the exact moment clarity matters most.

SafePing addresses this by focusing on:

* immediate activation of safety sessions
* real-time location visibility for trusted contacts
* automatic check-in enforcement
* multi-channel emergency alerts
* a secure, low-friction public live tracking experience

## Why This Project Matters

SafePing is built around a real operational problem: the time between a user becoming unsafe and someone acting on it is often too long. The system reduces that gap by automating detection, broadcasting status changes instantly, and giving trusted contacts one reliable source of truth.

It also demonstrates a modern SaaS-grade engineering pattern for high-trust products: real-time state synchronization, queue-backed notifications, secure public access tokens, auditable session flows, and a backend architecture that can scale without sacrificing responsiveness.

## Features

### Core Safety Features

* JWT-based user authentication and session management
* Trusted contact onboarding and management
* Safety sessions with configurable check-in timers
* Real-time GPS tracking for active sessions
* Public live tracking page secured with a unique token
* Instant SOS emergency trigger and escalation flow
* Automatic missed check-in detection and alerting

### Real-Time Communication

* WebSocket-powered live updates across the app
* Live session state synchronization
* Immediate status changes for contacts and responders
* Background worker dispatch for delayed or scheduled alerts

### Notification Channels

* WhatsApp alerts via Twilio
* SMS alerts via Twilio
* Email alerts via SendGrid or Resend
* Optional push notification integration
* AI-generated risk summaries and alert context using Groq API

### Safety and Device Signals

* Battery level tracking for the user's device
* Timestamped check-ins and escalation audit trail
* Secure backend event processing for sensitive actions

## System Architecture

SafePing uses a layered, event-driven architecture so the frontend stays responsive while the backend handles reliability, scheduling, and delivery guarantees.

```mermaid
flowchart LR
    U[User Mobile/Web Client] --> FE[React + Vite Frontend]
    C[Trusted Contacts] --> P[Public Live Tracking Page]

    FE -->|JWT + REST| API[FastAPI API Layer]
    P -->|Secure Token| API
    FE <-->|WebSocket| WS[WebSocket Gateway]
    P <-->|WebSocket| WS

    API --> DB[(PostgreSQL)]
    API --> R[(Redis)]
    API --> Q[Celery Workers]
    Q --> N[Twilio / SendGrid / Resend]
    Q --> A[Groq AI Analysis]
    API --> M[Maps: OpenStreetMap + Leaflet]
    WS --> DB
    WS --> R
```

### Request Flow

1. The user starts a safety session from the frontend.
2. The backend creates a session, stores state in PostgreSQL, and publishes live updates.
3. GPS position updates stream over WebSockets and are persisted in the database.
4. Redis helps coordinate session timers, event fanout, and transient state.
5. Celery workers send reminders, missed check-in alerts, and SOS notifications.
6. Trusted contacts receive updates by WhatsApp, SMS, email, and optional push channels.

## Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS
* Zustand
* React Query
* React Leaflet
* WebSockets

### Backend

* FastAPI
* PostgreSQL
* Redis
* Celery
* SQLAlchemy
* JWT Authentication
* WebSockets

### Third-Party Services

* Twilio for WhatsApp and SMS delivery
* SendGrid or Resend for transactional email
* OpenStreetMap and Leaflet for map rendering
* Groq API for optional AI-based risk analysis and alert summaries

## Folder Structure

The repository is organized as a two-part full-stack app.

```text
SafePing/
├── Backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── workers/
│   │   └── main.py
│   ├── alembic/
│   ├── tests/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env
└── Frontend/
    └── safeping/
        ├── public/
        ├── src/
        │   ├── assets/
        │   ├── components/
        │   ├── hooks/
        │   ├── pages/
        │   ├── services/
        │   ├── store/
        │   ├── styles/
        │   ├── App.tsx
        │   └── main.tsx
        ├── index.html
        ├── vite.config.ts
        └── package.json
```

## Installation and Setup

### Prerequisites

* Node.js 20+
* Python 3.11+
* PostgreSQL 15+
* Redis 7+
* A Twilio account for WhatsApp/SMS
* A SendGrid or Resend account for email

### Frontend Setup

```bash
cd Frontend/safeping
npm install
npm run dev
```

### Backend Setup

```bash
cd Backend
python -m venv env
env\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Run the Worker

```bash
cd Backend
celery -A app.workers.celery_app worker --loglevel=info
```

### Run the Scheduler

```bash
cd Backend
celery -A app.workers.celery_app beat --loglevel=info
```

## Environment Variables Example

Create separate `.env` files for the backend and frontend if needed.

### Backend `.env`

```env
APP_NAME=SafePing
ENVIRONMENT=production
DEBUG=false
SECRET_KEY=replace-with-a-strong-secret
JWT_SECRET_KEY=replace-with-a-different-strong-secret
ACCESS_TOKEN_EXPIRE_MINUTES=30

DATABASE_URL=postgresql+psycopg2://postgres:password@localhost:5432/safeping
REDIS_URL=redis://localhost:6379/0

TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
TWILIO_SMS_FROM=+15550001111

SENDGRID_API_KEY=your_sendgrid_key
RESEND_API_KEY=your_resend_key
EMAIL_FROM=safety@safeping.com

GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.1-70b-versatile

PUBLIC_TRACKING_BASE_URL=https://track.safeping.com
FRONTEND_BASE_URL=https://app.safeping.com
```

### Frontend `.env`

```env
VITE_API_BASE_URL=http://localhost:8000
VITE_WS_BASE_URL=ws://localhost:8000
VITE_PUBLIC_TRACKING_BASE_URL=https://track.safeping.com
```

## Docker Setup

SafePing is designed to run cleanly in containers with separate services for the API, worker, scheduler, PostgreSQL, and Redis.

```yaml
services:
  backend:
    build: ./Backend
    env_file:
      - ./Backend/.env
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - redis

  worker:
    build: ./Backend
    command: celery -A app.workers.celery_app worker --loglevel=info
    env_file:
      - ./Backend/.env
    depends_on:
      - postgres
      - redis

  beat:
    build: ./Backend
    command: celery -A app.workers.celery_app beat --loglevel=info
    env_file:
      - ./Backend/.env
    depends_on:
      - postgres
      - redis

  frontend:
    build: ./Frontend/safeping
    ports:
      - "5173:5173"

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: safeping
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

### Docker Commands

```bash
docker compose up --build
```

## API Overview

The backend exposes a REST API for authentication, sessions, contacts, alerts, and public tracking pages.

### Example Routes

| Method | Route | Description |
| --- | --- | --- |
| POST | `/api/v1/auth/register` | Register a new user |
| POST | `/api/v1/auth/login` | Authenticate and return JWT tokens |
| POST | `/api/v1/auth/refresh` | Refresh an access token |
| GET | `/api/v1/users/me` | Get current user profile |
| POST | `/api/v1/trusted-contacts` | Add a trusted contact |
| GET | `/api/v1/trusted-contacts` | List trusted contacts |
| POST | `/api/v1/safety-sessions` | Start a new safety session |
| GET | `/api/v1/safety-sessions/{session_id}` | Get session details |
| POST | `/api/v1/safety-sessions/{session_id}/check-in` | Mark a successful check-in |
| POST | `/api/v1/safety-sessions/{session_id}/sos` | Trigger an SOS alert |
| GET | `/api/v1/public/live/{token}` | Resolve a public live tracking session |
| POST | `/api/v1/public/live/{token}/location` | Publish a location update |

### Example Payloads

```json
POST /api/v1/safety-sessions
{
  "title": "Late night ride home",
  "check_in_interval_minutes": 15,
  "end_time": "2026-05-12T22:30:00Z",
  "trusted_contact_ids": ["contact_1", "contact_2"]
}
```

```json
POST /api/v1/safety-sessions/{session_id}/sos
{
  "reason": "Immediate danger",
  "share_location": true,
  "notify_all_contacts": true
}
```

## WebSocket Overview

WebSockets power live session state, location updates, alert propagation, and contact-side visibility.

```mermaid
sequenceDiagram
    participant Client as User App
    participant WS as WebSocket Gateway
    participant API as FastAPI
    participant Worker as Celery Worker
    participant Contact as Trusted Contact

    Client->>WS: Connect with session token
    WS-->>Client: Connection accepted
    Client->>WS: Send GPS update
    WS->>API: Persist and validate event
    API-->>WS: Session state updated
    WS-->>Contact: Broadcast live location
    Worker-->>WS: Missed check-in alert event
    WS-->>Client: Alert / escalation status
```

### WebSocket Events

* `session.connected`
* `session.location.updated`
* `session.check_in.success`
* `session.check_in.missed`
* `session.sos.triggered`
* `session.alert.sent`
* `session.status.changed`

## Database Schema Overview

The schema is centered around users, their trusted contacts, live safety sessions, location events, and notification records.

```mermaid
erDiagram
    USERS ||--o{ TRUSTED_CONTACTS : manages
    USERS ||--o{ SAFETY_SESSIONS : creates
    SAFETY_SESSIONS ||--o{ LOCATION_EVENTS : records
    SAFETY_SESSIONS ||--o{ CHECK_INS : tracks
    SAFETY_SESSIONS ||--o{ ALERTS : triggers
    ALERTS ||--o{ NOTIFICATIONS : dispatches

    USERS {
        uuid id
        string full_name
        string email
        string phone_number
        string password_hash
        boolean is_verified
        datetime created_at
    }

    TRUSTED_CONTACTS {
        uuid id
        uuid user_id
        string name
        string email
        string phone_number
        string relationship
    }

    SAFETY_SESSIONS {
        uuid id
        uuid user_id
        string title
        string public_token
        string status
        datetime starts_at
        datetime ends_at
    }

    LOCATION_EVENTS {
        uuid id
        uuid session_id
        decimal latitude
        decimal longitude
        decimal accuracy
        integer battery_level
        datetime captured_at
    }

    CHECK_INS {
        uuid id
        uuid session_id
        datetime checked_in_at
        string status
    }

    ALERTS {
        uuid id
        uuid session_id
        string alert_type
        string severity
        string message
        datetime triggered_at
    }

    NOTIFICATIONS {
        uuid id
        uuid alert_id
        string channel
        string provider_status
        datetime sent_at
    }
```

### Suggested Database Indexes

* `users.email` for unique login lookup
* `safety_sessions.public_token` for public tracking resolution
* `safety_sessions.user_id, status` for active-session queries
* `location_events.session_id, captured_at desc` for live replay and audit trails
* `alerts.session_id, triggered_at desc` for alert history

## Security Features

SafePing is designed as a high-trust application, so security is a first-class product requirement.

* JWT authentication with access and refresh token separation
* Password hashing with strong one-way algorithms
* Tokenized public live tracking links instead of exposed user identifiers
* Role-aware and ownership-aware API authorization
* WebSocket session validation before event exchange
* Input validation for alerts, contacts, and GPS updates
* Rate limiting and abuse protection for auth and public endpoints
* Environment-based secret management
* Background job isolation for notification delivery
* Audit-friendly event history for sensitive safety actions

## Challenges Solved

* Real-time GPS updates without making the UI feel heavy or delayed
* Reliable emergency escalation even when the user cannot interact with the app anymore
* Safe public tracking through unguessable access tokens
* Coordinating timers, reminders, and escalations across API, Redis, and Celery
* Delivering alerts across multiple channels while keeping state consistent
* Designing a system that remains understandable for trusted contacts during stressful moments

## Scalability

SafePing scales by separating latency-sensitive interactions from asynchronous work.

* FastAPI handles lightweight API and WebSocket traffic
* PostgreSQL stores durable safety state and audit history
* Redis supports ephemeral coordination, rate limits, and worker orchestration
* Celery offloads alert delivery, retry logic, and scheduled check-ins
* WebSocket broadcasts can be horizontally scaled with shared pub/sub infrastructure
* Notification providers are abstracted so delivery channels can be swapped without rewriting the product flow

This structure supports growth from a single-instance deployment to a horizontally scaled multi-service setup with load balancing, worker autoscaling, and provider redundancy.

## Screenshots

Add product screenshots here once the UI is finalized.

### Dashboard

> Placeholder: dashboard view showcasing active safety sessions, trusted contacts, and real-time status.

### Live Tracking

> Placeholder: public live tracking page with secure token-based access and live location updates.

### SOS Flow

> Placeholder: SOS escalation flow with emergency alert confirmation and contact notifications.

## Deployment Guide

### Frontend Deployment

* Build the app with `npm run build`
* Deploy the generated static assets to Vercel, Netlify, Cloudflare Pages, or an Nginx static host
* Point `VITE_API_BASE_URL` and `VITE_WS_BASE_URL` to the production backend

### Backend Deployment

* Deploy FastAPI behind a reverse proxy such as Nginx or Caddy
* Run PostgreSQL and Redis as managed services where possible
* Scale Celery workers independently from the API service
* Configure TLS for all public endpoints
* Use a process manager or container platform that supports health checks and automatic restarts

### Recommended Production Topology

* `app.safeping.com` for the frontend
* `api.safeping.com` for the backend REST and WebSocket API
* `track.safeping.com` for public live tracking links
* Managed PostgreSQL for persistence
* Managed Redis for low-latency worker coordination

## Production Considerations

* Add centralized logging and alerting for failed notification jobs
* Monitor missed check-in processing latency and WebSocket disconnect rates
* Use idempotency keys for SOS and alert dispatch flows
* Keep provider credentials in a secret manager rather than plain environment files
* Add database migrations for all schema changes
* Back up PostgreSQL regularly and verify restore procedures
* Use observability tooling for traces, metrics, and structured logs
* Review privacy requirements for location retention and contact data

## Contributing

Contributions are welcome. If you want to improve SafePing:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes with clear, focused commits.
4. Add or update tests where appropriate.
5. Open a pull request with a concise summary of the change and any operational impact.

Suggested areas for contribution:

* improved mobile UX for emergency flows
* richer map overlays and route history
* analytics and alert reliability dashboards
* provider abstractions for new notification channels
* stronger admin tooling and audit export features

## Future Improvements

* native mobile apps for iOS and Android
* offline-first emergency capture mode
* geofencing and unsafe-zone detection
* incident timeline exports for trusted contacts
* multi-language support
* voice-triggered SOS activation
* smarter AI summaries for emergency context
* device-level fall detection and sensor integrations
* organizational/team safety plans for enterprise usage

## License

This project is intended to be released under the MIT License.

---

SafePing is designed to look and behave like a serious safety product: calm in the interface, strict in the backend, and fast when it matters most. 🛡️

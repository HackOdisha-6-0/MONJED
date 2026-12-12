<div align="center">

# MONJED AI

### Multi-Hazard Early Warning & Community Resilience Platform

**From Risk Intelligence to Resilient Action**

MONJED transforms flood, earthquake, community, and accessibility data into explainable, zone-specific actions and alerts.

</div>

## Overview

MONJED AI is a full-stack disaster resilience platform that connects:

> Risk -> Understanding -> Decision -> Communication -> Action -> Human Support

The system keeps risk calculation and emergency decisions deterministic. AI is used for controlled communication and is validated against protected backend values.

## Key Capabilities

- Independent flood and earthquake risk assessment
- Community disaster reports and evidence correlation
- Deterministic, explainable decision making
- Accessibility-aware assistance
- Volunteer and rescue-robot workflows
- SMS and email alert delivery
- JWT authentication and OTP verification
- Interactive maps and risk dashboards

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite 8, React Router, Leaflet, React Leaflet, Three.js, Tailwind CSS |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Data | MongoDB, PyMongo |
| AI and Communications | OpenAI API, Resend email, Africa's Talking SMS |
| Authentication | JWT, OTP verification |
| External Intelligence | GDACS, NASA POWER, USGS |
| Deployment | Render and Vercel |

## Project Structure

```text
backend/     FastAPI application, API routers, risk services, and decision logic
frontend/    React and Vite web application
AI/          AI alerts and independent risk-engine modules
database/    MongoDB repositories and database initialization
docs/        Rescue robot reports and documentation
Hardware/    Arduino rescue robot transmitter and receiver firmware
```

## Getting Started

### Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
DEMO_MODE=true ENVIRONMENT=development python3 -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

API documentation: http://127.0.0.1:8000/docs

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_BASE_URL=http://127.0.0.1:8000` in `frontend/.env` for local API access.

## Environment Configuration

Copy `backend/.env.example` to `backend/.env` and configure:

- MongoDB connection and database name
- JWT secret and authentication settings
- OpenAI API credentials
- SMTP email credentials
- Africa's Talking SMS credentials
- Optional demo mode settings

Use demo mode only for local development or controlled presentations. Disable demo fallbacks and use a strong JWT secret in production.

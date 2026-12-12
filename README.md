<div align="center">
  <img src="./frontend/public/logo.svg" alt="MONJED AI logo" width="120"/>

# MONJED AI

### Multi-Hazard Early Warning & Community Resilience Platform

**From Risk Intelligence to Resilient Action**

[![Live Demo](https://img.shields.io/badge/Live-Demo-2563eb?style=for-the-badge&logo=vercel)](https://monjed.vercel.app)
[![API](https://img.shields.io/badge/API-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://monjed.onrender.com/docs)

</div>

## About

MONJED AI is a full-stack disaster resilience platform that transforms flood, earthquake, community, and accessibility information into clear, zone-specific decisions and alerts.

The platform follows one core principle:

> **The system decides. AI communicates.**

Deterministic risk engines and backend rules remain the source of truth, while controlled AI communicates validated decisions to people, volunteers, administrators, and emergency channels.

## Technology Stack

### Frontend

![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwindcss&logoColor=white)

### Backend and Data

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![PyMongo](https://img.shields.io/badge/PyMongo-47A248?logo=mongodb&logoColor=white)

### AI, Communications, and Deployment

![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?logo=resend&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite 8, React Router, Leaflet, React Leaflet, Three.js, Tailwind CSS |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Database | MongoDB, PyMongo |
| AI | OpenAI API with protected decision values and validated outputs |
| Alerts | Africa's Talking SMS, Resend email, SMTP |
| Authentication | JWT, OTP verification |
| External Data | GDACS, NASA POWER, USGS |
| Hardware | Arduino rescue robot transmitter and receiver |
| Deployment | Render and Vercel |

## Key Features

- Independent flood and earthquake risk assessment
- Community disaster reports and evidence correlation
- Deterministic, explainable decision-making
- Accessibility-aware assistance and communication
- Volunteer registration and volunteer matching
- SMS and email alert delivery
- Rescue robot digital twin and command interface
- Admin dashboard, interactive maps, and risk trends
- JWT authentication and OTP verification

## How It Works

```text
Environmental and Seismic Sources
              |
              v
Flood and Earthquake Risk Engines
              |
              v
Community Evidence and Situation Intelligence
              |
              v
Deterministic Decision Engine
              |
              v
Accessibility Context
              |
              v
Validated AI Communication
              |
       +------+------+
       v             v
 Web Platform   SMS and Email
```

## Project Structure

```text
backend/     FastAPI API, routers, risk services, and decision logic
frontend/    React and Vite web application
AI/          AI alert integration and independent risk-engine modules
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
- SMTP or Resend email credentials
- Africa's Talking SMS credentials
- Optional demo mode settings

Use demo mode only for local development or controlled demonstrations. Production deployments should disable demo fallbacks and use a strong JWT secret.

## Links

- [Live application](https://monjed.vercel.app)
- [Backend API](https://monjed.onrender.com)
- [API documentation](https://monjed.onrender.com/docs)

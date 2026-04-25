# System Architecture

## Overview
Wasel Palestine follows a layered RESTful architecture built on Node.js + Express.js.

## Architecture Diagram
Client (API-Dog / Mobile App / Web)
↓
Express.js Application
┌─────────────────────────────┐
│  Rate Limiter + Helmet      │
│  JWT Authentication         │
│  CORS                       │
└─────────────────────────────┘
↓
┌─────────────────────────────┐
│         Routes              │
│  /api/v1/auth               │
│  /api/v1/incidents          │
│  /api/v1/reports            │
│  /api/v1/routes             │
│  /api/v1/alerts             │
└─────────────────────────────┘
↓
┌─────────────────────────────┐
│       Controllers           │
│  Business Logic Layer       │
└─────────────────────────────┘
↓
┌──────────────┬──────────────┐
│   MySQL DB   │External APIs │
│  (Sequelize  │  OSRM        │
│  + Raw SQL)  │  OpenWeather │
└──────────────┴──────────────┘

## Project Structure
src/
├── config/         # Database and Redis config
├── controllers/    # Business logic
├── middleware/     # Auth, rate limiting, error handling
├── models/         # Sequelize ORM models
├── routes/         # API route definitions
├── services/       # External API integrations
└── db/             # SQL schema and migrations

## Tech Stack Justification

| Technology | Reason |
|------------|--------|
| Node.js + Express.js | Lightweight, fast, ideal for REST APIs |
| MySQL | Reliable relational DB, supports complex queries |
| Sequelize ORM | Type-safe queries, migrations support |
| Raw SQL | Performance-critical queries |
| JWT | Stateless authentication, scalable |
| Docker | Consistent deployment across environments |

## Security Layers
- **Helmet** — HTTP security headers
- **JWT** — Access token (15min) + Refresh token (7 days)
- **bcrypt** — Password hashing with salt rounds 12
- **Rate Limiting** — 100 requests per 15 minutes
- **Role-based Authorization** — citizen / moderator / admi
# System Architecture

## Overview
Wasel Palestine follows a layered RESTful architecture built on Node.js + Express.js.

## Architecture Diagram

**Request Flow:**

`Client` → `Express.js` → `Middleware (JWT + RateLimit + Helmet)` → `Routes` → `Controllers` → `MySQL DB`

**External Services:**

`Controllers` → `routingService.js` → `OSRM API`

`Controllers` → `weatherService.js` → `OpenWeatherMap API`

## Project Structure

| Folder | Purpose |
|--------|---------|
| `src/config/` | Database and Redis configuration |
| `src/controllers/` | Business logic for each feature |
| `src/middleware/` | Auth, rate limiting, error handling |
| `src/models/` | Sequelize ORM models |
| `src/routes/` | API route definitions |
| `src/services/` | External API integrations |
| `src/db/` | SQL schema and seed data |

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
- **Role-based Authorization** — citizen / moderator / admin
#  Welcome to Wasel Palestine Wiki! 🗺️

<img width="1600" height="500" alt="ChatGPT Image Apr 25, 2026, 09_19_25 PM" src="https://github.com/user-attachments/assets/1eb0f98e-0479-444e-82d3-cea93eba0118" />

## Overview

Wasel Palestine is a RESTful API backend platform built to support Palestinians in navigating daily movement challenges caused by military checkpoints, road closures, and mobility restrictions.

The platform aggregates real-time data about checkpoints, road incidents, and environmental conditions, exposing this information through a well-structured versioned API that can be consumed by mobile applications, web dashboards, or third-party systems.

Wasel focuses on making mobility intelligence accessible, reliable, and community-driven — even under unstable conditions. Through crowdsourced reporting, intelligent route estimation, and real-time alerts, Wasel helps Palestinians make informed travel decisions and navigate their daily lives more safely.

---

## Core Features

### F1. Authentication & Authorization
JWT-based authentication with access and refresh tokens. Three user roles: citizen, moderator, and admin — each with different permissions and access levels.

### F2. Checkpoint Management
Centralized registry of all military and civilian checkpoints across the West Bank with real-time status tracking and location data.

### F3. Incident Management
Road incidents categorized by type and severity with full status history. Moderators can create, verify, update, and close incidents with complete audit trail.

### F4. Crowdsourced Reports
Citizens submit real-time mobility disruption reports. System includes automatic duplicate detection, community voting, confidence scoring, and full moderation workflow.

### F5. Route Estimation & Mobility Intelligence
Intelligent route estimation between two GPS coordinates. Accounts for active incidents and weather conditions to provide accurate travel time estimates.

### F6. Alerts & Regional Notifications
Users subscribe to regional alerts by area and category. Verified incidents automatically trigger alerts for all matching subscriptions.

---

## Additional Features

### External API Integrations
- **OSRM** — OpenStreetMap routing for accurate distance and duration
- **OpenWeatherMap** — Real-time weather affecting travel time

### Security & Abuse Prevention
- Rate limiting, bcrypt password hashing, Helmet HTTP headers
- Duplicate report detection, moderation audit log
- Role-based authorization (citizen / moderator / admin)

### Docker Deployment
Full containerized deployment with docker-compose including app container and MySQL container.

---
## Project Architecture

The backend follows a layered architecture designed for scalability, security, and clean separation of concerns.

### Overall Flow
```
Client → Routes → Middleware → Controllers → Database / External APIs → Response
```

### Architecture Layers

#### 1 — Routes Layer
Defines API endpoints and handles incoming HTTP requests.
📁 `/routes`

#### 2 — Middleware Layer
Handles cross-cutting concerns:
- **JWT Authentication** — verifies user identity on every request
- **Helmet** — adds security headers
- **Rate Limiting** — prevents abuse and DDoS

📁 `/middleware`

#### 3 — Controllers Layer
Processes requests, validates input, and executes business logic.
📁 `/controllers`

#### 4 — Data Layer
Manages MySQL database connections, queries, and transactions.
📁 `/config`

#### 5 — External Services Layer
- **OSRM API** → routing and navigation
- **OpenWeatherMap API** → weather data

### Architecture Highlights
- Clear separation between layers improves maintainability
- Middleware ensures centralized security and request handling
- Controllers keep business logic organized and reusable
- External APIs extend functionality without complicating core logic
- Scalable structure suitable for production environments

---

## Tools Used

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white)
![API Dog](https://img.shields.io/badge/API_Dog-4A90D9?style=for-the-badge&logo=swagger&logoColor=white)

---

## Why Node.js?

Node.js was chosen for Wasel because of its non-blocking architecture, which allows the server to handle thousands of concurrent API requests efficiently. This is essential for a platform where many users may be checking checkpoint status or submitting reports simultaneously.

Node.js also provides a rich ecosystem (npm), fast JSON handling, and excellent support for RESTful API development. Its modular structure fits Wasel's layered architecture, making future expansion clean and maintainable.

---

## File Structure
```
WASEL-PALESTINE-API/
│
├── src/
│   ├── config/         # Database and Redis configuration
│   ├── controllers/    # Business logic for each feature
│   ├── middleware/     # Auth, rate limiting, error handling
│   ├── models/         # Sequelize ORM models
│   ├── routes/         # API route definitions
│   ├── services/       # External API integrations
│   └── db/             # SQL schema and seed data
│
├── tests/
│   └── k6/             # Load testing scripts
│
├── .env                # Environment variables
├── .env.example        # Sample environment configuration
├── .gitignore          # Git ignored files
├── package.json        # Project dependencies
├── Dockerfile          # Docker configuration
├── docker-compose.yml  # Multi-container setup
├── api-dog-collection.json  # API documentation export
├── README.md           # Project documentation
└── index.js            # Application entry point
```

---

## Database ERD

<img width="817" height="1144" alt="ERD_WASEL" src="https://github.com/user-attachments/assets/619e7434-fbd5-4489-a980-d50ddab247b1" />


---

## API Documentation

Full API documentation available in the [API-Dog Collection](../blob/main/api-dog-collection.json)

---

## 🎬 Demo

[▶️ Watch Full Demo on Google Drive](https://drive.google.com/drive/folders/164GM2ijuPPxh7cIHGksI5_pbeTNJvVRq?usp=drive_link)

---

## Wiki Pages

- [[01 - Architecture]]
- [[02 - Database Schema]]
- [[F1 - Authentication & Authorization]]
- [[F2 - Checkpoint Management]]
- [[F3 - Incident Management]]
- [[F4 - Crowdsourced Reports]]
- [[F5 - Route Estimation]]
- [[F6 - Alerts & Notifications]]
- [[F7 - External APIs]]
- [[F8 - Performance Testing]]
- [[Progress Report]]

---

## Team

| Name | Role |
|------|------|
| Nadia Blaibleh | Auth, Route Estimation, Alerts, External APIs, Docker |
| Walaa Abu Jafar| Incidents, Reports, Database Schema |

> Built with ❤️ for Palestinian communities 🇵🇸!
# 1. Authentication & Authorization

## Description
Wasel uses JWT-based authentication with access and refresh tokens. Three user roles control access to different parts of the system.

## User Roles
| Role | Permissions |
|------|------------|
| citizen | Register, login, submit reports, vote, subscribe to alerts |
| moderator | All citizen permissions + verify incidents, moderate reports |
| admin | All moderator permissions + delete incidents, manage users |

## Endpoints
| # | Method | Endpoint | Description | Auth |
|---|--------|----------|-------------|------|
| 1 | POST | /api/v1/auth/register | Register new user | ❌ |
| 2 | POST | /api/v1/auth/login | Login and get tokens | ❌ |
| 3 | POST | /api/v1/auth/refresh | Refresh access token | ❌ |
| 4 | POST | /api/v1/auth/logout | Logout | ✅ |
| 5 | GET | /api/v1/auth/me | Get current user profile | ✅ |

## Token Strategy
- **Access Token** — expires in 15 minutes
- **Refresh Token** — expires in 7 days, stored in DB
- **Password Hashing** — bcrypt with 12 salt rounds
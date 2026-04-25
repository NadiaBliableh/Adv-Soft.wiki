# 3. Incident Management

## Description
Road incidents are categorized by type and severity. Authorized moderators can create, verify, update, and close incidents. Every status change is recorded in the incident history for full auditability.

## Incident Types
| Type | Description |
|------|-------------|
| closure | Complete road or checkpoint closure |
| delay | Significant delays or long queues |
| accident | Traffic accidents |
| weather_hazard | Weather-related road hazards |
| other | Other mobility disruptions |

## Severity Levels
| Level | Description |
|-------|-------------|
| low | Minor disruption |
| medium | Moderate impact on travel |
| high | Significant delays expected |
| critical | Complete blockage |

## Incident Lifecycle
`active` → `verified` → `resolved` → `closed`

Every status change is logged in `incident_history` with the moderator ID, old status, new status, and notes.

## Endpoints
| # | Method | Endpoint | Description | Auth |
|---|--------|----------|-------------|------|
| 1 | GET | /api/v1/incidents | Get all incidents | ❌ |
| 2 | GET | /api/v1/incidents/:id | Get incident by ID | ❌ |
| 3 | POST | /api/v1/incidents | Create incident | ✅ |
| 4 | PUT | /api/v1/incidents/:id | Update incident | ✅ Moderator |
| 5 | PATCH | /api/v1/incidents/:id/status | Update status + log history | ✅ Moderator |
| 6 | DELETE | /api/v1/incidents/:id | Delete incident | ✅ Admin |

## Filtering & Pagination
Supports filtering by: `status`, `type`, `severity`
Supports sorting by: `created_at`, `severity`, `type`
Supports pagination: `page`, `limit`
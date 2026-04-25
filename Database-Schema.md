# Database Schema

## Overview
Wasel Palestine uses MySQL relational database with 9 tables.

## Tables

### 1. users
Stores all system users with role-based access.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| name | VARCHAR(100) | Full name |
| email | VARCHAR(150) | Unique email |
| password_hash | VARCHAR(255) | bcrypt hashed |
| role | ENUM | citizen / moderator / admin |
| is_active | BOOLEAN | Account status |
| refresh_token | TEXT | JWT refresh token |
| created_at | TIMESTAMP | Creation time |

### 2. checkpoints
Registry of all military and civilian checkpoints.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| name | VARCHAR(150) | Checkpoint name |
| latitude | DECIMAL(10,7) | GPS latitude |
| longitude | DECIMAL(10,7) | GPS longitude |
| type | ENUM | military / civilian / temporary |
| current_status | ENUM | open / closed / delayed / unknown |
| description | TEXT | Additional details |

### 3. incidents
Road incidents linked to checkpoints.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| checkpoint_id | INT FK | Related checkpoint |
| type | ENUM | closure / delay / accident / weather_hazard / other |
| severity | ENUM | low / medium / high / critical |
| title | VARCHAR(200) | Incident title |
| description | TEXT | Full description |
| latitude | DECIMAL(10,7) | Location |
| longitude | DECIMAL(10,7) | Location |
| status | ENUM | active / verified / resolved / closed |
| reported_by | INT FK | User who reported |
| verified_by | INT FK | Moderator who verified |

### 4. incident_history
Full audit trail of incident status changes.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| incident_id | INT FK | Related incident |
| old_status | VARCHAR(50) | Previous status |
| new_status | VARCHAR(50) | New status |
| changed_by | INT FK | Moderator |
| note | TEXT | Change reason |

### 5. reports
Crowdsourced mobility reports from citizens.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| user_id | INT FK | Reporter |
| latitude | DECIMAL(10,7) | Report location |
| longitude | DECIMAL(10,7) | Report location |
| category | ENUM | closure / delay / accident / checkpoint / weather / other |
| description | TEXT | Report details |
| status | ENUM | pending / approved / rejected / duplicate |
| confidence_score | DECIMAL(4,2) | Community credibility score |
| duplicate_of | INT FK | Reference to original report |

### 6. report_votes
Community voting on reports.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| report_id | INT FK | Related report |
| user_id | INT FK | Voter |
| vote | ENUM | up / down |

### 7. moderation_log
Audit log for all moderation actions.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| moderator_id | INT FK | Moderator |
| action_type | VARCHAR(50) | Action performed |
| target_type | ENUM | incident / report / user |
| target_id | INT | Target record |
| reason | TEXT | Action reason |

### 8. alert_subscriptions
User subscriptions for regional alerts.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| user_id | INT FK | Subscriber |
| area_name | VARCHAR(100) | Area name |
| latitude | DECIMAL(10,7) | Center point |
| longitude | DECIMAL(10,7) | Center point |
| radius_km | DECIMAL(6,2) | Alert radius |
| category | VARCHAR(50) | Incident category filter |
| is_active | BOOLEAN | Subscription status |

### 9. alerts
Generated alerts for users.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Auto increment |
| subscription_id | INT FK | Related subscription |
| incident_id | INT FK | Triggering incident |
| is_read | BOOLEAN | Read status |

## Relationships
- `incidents` → `checkpoints` (many to one)
- `incidents` → `users` (reported_by, verified_by)
- `incident_history` → `incidents` (many to one)
- `reports` → `users` (many to one)
- `report_votes` → `reports` + `users`
- `alerts` → `alert_subscriptions` + `incidents`
- `moderation_log` → `users`

## Indexes
- `idx_incidents_status` — Fast filtering by status
- `idx_incidents_type` — Fast filtering by type
- `idx_reports_status` — Fast filtering by status
- `idx_reports_location` — Fast geo queries
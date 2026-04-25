# Alerts & Regional Notifications

## Description
Users can subscribe to regional alerts based on geographic area and incident category. When a new incident is verified, alerts are automatically triggered for all matching subscriptions.

## How Alerts Work
1. User subscribes with area coordinates, radius, and category
2. When moderator verifies an incident, `triggerAlerts()` runs automatically
3. System finds all matching subscriptions within radius
4. Alert records are created for each matching subscription
5. Users can read and mark alerts as read

## Endpoints
| # | Method | Endpoint | Description | Auth |
|---|--------|----------|-------------|------|
| 1 | POST | /api/v1/alerts/subscriptions | Subscribe to alerts | ✅ |
| 2 | GET | /api/v1/alerts/subscriptions | Get my subscriptions | ✅ |
| 3 | DELETE | /api/v1/alerts/subscriptions/:id | Unsubscribe | ✅ |
| 4 | GET | /api/v1/alerts | Get my alerts | ✅ |
| 5 | PATCH | /api/v1/alerts/:id/read | Mark alert as read | ✅ |
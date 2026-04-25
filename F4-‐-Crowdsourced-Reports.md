# 4. Crowdsourced Reports

## Description
Citizens can submit real-time mobility disruption reports. The system includes duplicate detection, community voting, confidence scoring, and a full moderation workflow.

## Report Categories
| Category | Description |
|----------|-------------|
| closure | Road or checkpoint closure |
| delay | Significant delays |
| accident | Traffic accident |
| checkpoint | Checkpoint-related issue |
| weather | Weather hazard |
| other | Other disruptions |

## Duplicate Detection
Reports within 0.005 degrees (~500m) of the same category submitted within 2 hours are automatically marked as duplicates.

## Confidence Score
Community votes determine the confidence score:
- `score = upvotes / (upvotes + downvotes)`
- Score ranges from 0.00 to 1.00

## Moderation Workflow
`pending` → `approved` / `rejected` / `duplicate`

All moderation actions are logged in `moderation_log`.

## Endpoints
| # | Method | Endpoint | Description | Auth |
|---|--------|----------|-------------|------|
| 1 | GET | /api/v1/reports | Get all reports | ✅ Moderator |
| 2 | GET | /api/v1/reports/:id | Get report by ID | ✅ |
| 3 | POST | /api/v1/reports | Submit new report | ✅ |
| 4 | POST | /api/v1/reports/:id/vote | Vote on report | ✅ |
| 5 | PATCH | /api/v1/reports/:id/moderate | Moderate report | ✅ Moderator |
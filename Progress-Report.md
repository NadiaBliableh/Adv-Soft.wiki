# Progress Report

## Project Timeline

| Phase | Tasks | Status |
|-------|-------|--------|
| Week 1 | Project setup, DB schema, Auth | ✅ Done |
| Week 2 | Incidents, Reports, Routes | ✅ Done |
| Week 3 | Alerts, External APIs, Docker | ✅ Done |
| Week 4 | k6 Testing, API-Dog, Wiki, README | ✅ Done |

## Completed Features
- ✅ JWT Authentication with refresh tokens
- ✅ Checkpoint registry
- ✅ Incident CRUD with status history
- ✅ Crowdsourced reports with duplicate detection
- ✅ Community voting and confidence scoring
- ✅ Moderation audit log
- ✅ Route estimation with OSRM integration
- ✅ Weather-aware travel intelligence
- ✅ Alert subscriptions and notifications
- ✅ Docker deployment
- ✅ k6 load testing (5 scenarios)
- ✅ API-Dog documentation
- ✅ Git workflow with feature branches

## Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| OSRM unavailability | Implemented Haversine fallback |
| JWT expiry in load tests | Per-request token refresh |
| Merge conflicts in Git | Resolved manually per file |
| Rate limiting blocking k6 | Increased limit for testing |

## Team Contributions

| Name | Contribution |
|------|-------------|
| Nadia Blaibleh | Auth, Route Estimation, Alerts, External APIs, Docker, Wiki |
| Walaa Abu Jafar| Incidents, Reports, Database Schema |
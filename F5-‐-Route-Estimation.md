# 5. Route Estimation & Mobility Intelligence

## Description
Wasel provides intelligent route estimation between two GPS coordinates. The estimated duration accounts for active incidents and weather conditions along the route.

## How It Works
1. Fetch base route from OSRM (OpenStreetMap Routing Machine)
2. Get weather at route midpoint from OpenWeatherMap
3. Query active incidents within route bounding box
4. Adjust duration based on incident severity and weather
5. Return full metadata explaining factors affecting the route

## Duration Adjustments
| Factor | Added Duration |
|--------|---------------|
| Critical incident | +30 minutes |
| High severity incident | +15 minutes |
| Medium severity incident | +5 minutes |
| Bad weather (rain/fog/snow) | +15 minutes |

## Fallback
When OSRM is unavailable, Haversine formula calculates straight-line distance with 40 km/h average speed assumption.

## Endpoints
| # | Method | Endpoint | Description | Auth |
|---|--------|----------|-------------|------|
| 1 | GET | /api/v1/routes/estimate | Estimate route with factors | ❌ |

## Query Parameters
| Parameter | Description |
|-----------|-------------|
| from_lat | Starting latitude |
| from_lng | Starting longitude |
| to_lat | Destination latitude |
| to_lng | Destination longitude |
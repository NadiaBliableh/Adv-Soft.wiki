# External API Integrations

## 1. OSRM — OpenStreetMap Routing Machine

**Purpose:** Route distance and duration estimation

**Endpoint used:**
GET [https://router.project-osrm.org/route/v1/driving/{lng1},{lat1};{lng2},{lat2}](https://router.project-osrm.org/route/v1/driving/%7Blng1%7D,%7Blat1%7D;%7Blng2%7D,%7Blat2%7D)

**Implementation:**
- Located in `src/services/routingService.js`
- Timeout: 8 seconds
- Cache TTL: 10 minutes (in-memory)
- Fallback: Haversine formula when unavailable

**Response used:**
- `routes[0].distance` → converted to km
- `routes[0].duration` → converted to minutes

---

## 2. OpenWeatherMap API

**Purpose:** Real-time weather conditions affecting travel

**Endpoint used:**
GET [https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={key}](https://api.openweathermap.org/data/2.5/weather?lat=%7Blat%7D&lon=%7Blon%7D&appid=%7Bkey%7D)

**Implementation:**
- Located in `src/services/weatherService.js`
- Timeout: 5 seconds
- Cache TTL: 30 minutes (in-memory)
- Fallback: Returns `{ condition: 'Unknown', affects_travel: false }`

**Weather conditions that affect travel:**
- Thunderstorm, Snow, Fog, Rain → adds 15 minutes to route estimate

**Rate Limiting Handling:**
- Responses cached for 30 minutes to minimize API calls
- Graceful fallback when API is unavailable
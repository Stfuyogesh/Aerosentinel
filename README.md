# AeroSentinel

**Pre-Flight GPS Safety & Space-Weather Risk Operations for Commercial Drones in India**

AeroSentinel is a zero-hardware B2B SaaS platform and wide-area REST API that translates live space-weather telemetry into actionable **SAFE / CAUTION / HOLD** pre-flight decisions, automated WhatsApp crew alerts, and printable GNSS clearance certificates for commercial drone fleets.

---

## The Problem: Operational Blindness

Commercial drone crews check wind speed, rain, battery, and airspace before takeoff—but have **zero visibility into invisible ionospheric GPS interference** overhead.

- **Ruined Surveys:** A single high-precision LiDAR or mining survey in India costs **₹60,000–₹3.5 Lakh** (avg. **₹75,000/trip**). A 20–50 cm vertical GPS drift forces clients to reject the map and triggers expensive re-flights.
- **Stockpile Billing Errors:** On a standard $100\text{ m} \times 100\text{ m}$ coal or quarry yard, a 20 cm vertical drift miscounts ~1,700 tonnes of material—skewing contractor billing by tens of lakhs.
- **Crash & Liability Risk:** Sudden satellite lock drops during geomagnetic storms or equatorial scintillation put ₹10–15 Lakh aircraft into uncontrolled wind-drift mode.
- **Why Global Apps Fail India:** Generic consumer Kp apps track high-latitude global averages and miss localized post-sunset plasma turbulence across India's **Equatorial Ionization Anomaly (EIA)** belt.

---

## Key Features (`AeroSentinel.html`)

1. **Flight Check Console (Tab 1):**
   - **100% India Coverage:** 12 major Indian states (48 operational districts) with real geomagnetic EIA zoning (*Equatorial Belt*, *EIA Crest*, *Northern Plain*) plus **Custom Wide-Area Coordinate & Radius (`5–100 km`)** evaluation for highways, mines, and solar corridors.
   - **Job-Specific Precision Thresholds:** Evaluates risk against mission tolerance—`RTK LiDAR / Mining (2 cm)`, `Precision Agri (20 cm)`, and `Visual Inspection (2 m)`.
   - **3-Clock Forecast Horizons:** Live L1 satellite window (15–60 min), Solar Telescope CME forecast (1–3 days), and 27-day Sun rotation outlook (4–7 days).
   - **Printable Clearance Certificates:** One-click pre-flight GNSS Risk Clearance Slip with Audit ID, coordinates, Kp reading, and valid daylight window for client and compliance records.

2. **Automated WhatsApp Alerts & Fleet SaaS (Tab 2):**
   - Configures automated WhatsApp hold notifications pushed to field pilots 60 minutes before takeoff.
   - Interactive B2B ROI calculator tied to fleet survey volume and re-flight costs.

3. **Wide-Area Developer API (Tab 3):**
   - Interactive `POST /v1/area-clearance` request/response preview for flight-control platforms (**DJI FlightHub 2**, **Pixhawk / MAVLink**, **FlytBase**, and **UTM / Digital Sky** portals).

4. **Historical Stress-Test Modes:**
   - Default view runs on **Live NOAA SWPC telemetry** (fetched once on load and cached in memory with zero redundant calls).
   - Built-in stress-test replays for the **May 2024 G5 Storm** and **India EIA Post-Sunset Scintillation** to verify alert workflows on calm days.

---

## Wide-Area API Example

```json
POST [https://api.aerosentinel.in/v1/area-clearance](https://api.aerosentinel.in/v1/area-clearance)
{
  "area_bounds": {
    "center_lat": 23.80,
    "center_lon": 86.43,
    "radius_km": 25
  },
  "mission_type": "rtk_lidar_mining",
  "window_ist": "06:00-18:00"
}
```

**Sample Response:**

```json
{
  "clearance_status": "CLEAR",
  "data_source": "NOAA_SWPC_LIVE",
  "eia_zone": "EIA Crest (High Sensitivity)",
  "max_drift_in_area_cm": 1.4,
  "safe_window_ist": "06:00-18:00",
  "confidence": "95% (L1 Live)"
}
```

---

## Architecture, Scaling & Data Licensing

- **Zero Upstream Rate-Limit Risk:** In production, a single AeroSentinel cloud worker fetches NOAA SWPC feeds and AWS Open Data mirrors (`s3://noaa-swpc-pds`) once every 5 minutes (**12 calls/hour total**), caches the processed risk grid in memory, and serves 100,000+ drones from our own API.
- **Commercial Data Legality:** Live telemetry is sourced from **NOAA SWPC** (U.S. federal public-domain open data, explicitly free for commercial use with attribution and server-side caching—the same legal foundation used by commercial weather platforms like AccuWeather and Tomorrow.io). AeroSentinel is an independent commercial product and is not affiliated with or endorsed by NOAA or NASA.

---

## Business Model & Unit Economics

| Plan | Price | Target Buyer | Included |
| :--- | :--- | :--- | :--- |
| **Fleet Pro SaaS** | ₹15,000 / month (₹1.8L/yr) | Commercial DaaS, Mining & Infra Survey Fleets | Unlimited India sites/corridors, WhatsApp pilot alerts, printable clearance slips |
| **Enterprise / App API** | ₹1,50,000 / month | Drone OEMs, FlightHub/UTM Apps, CORS Networks | Embedded `POST /v1/area-clearance` API (up to 100k checks/mo), custom SLA |

- **Gross Margin:** ~90%+ (pure software, zero hardware CapEx).
- **Customer ROI:** Avoiding just **10 bad-GPS days/year** at ₹75,000/survey saves **₹7.5 Lakh/year** against a ₹1.8 Lakh subscription (**4.2x ROI** — breaks even after 2.4 prevented re-flights).

---

## Roadmap

- **Phase 1 (Current Prototype):** Single-fetch live NOAA SWPC telemetry + India geomagnetic EIA latitude model + wide-area coordinate/radius evaluation.
- **Phase 2 (Production India Layer):** Ingest **NOAA GloTEC** global ionospheric GeoJSON grids, **ISRO Aditya-L1** solar feeds, and calibrate local error curves against **Survey of India's 1,100+ permanent CORS stations** and pilot customers' RTK flight logs.
- **Phase 3 (Horizontal Expansion):** Scale the same space-weather risk engine into aviation corridors, offshore maritime positioning, autonomous ports, and power-grid storm protection.

---

## Quick Start

Zero build step, zero dependencies, and zero API keys required.

1. Download or clone this repository.
2. Open `AeroSentinel.html` directly in Chrome, Edge, or Brave—or deploy instantly by dragging the file onto **Netlify Drop** / **GitHub Pages** to enable live browser fetches from NOAA SWPC.
3. Use the top-right **Feed Mode** selector to toggle between `Live NOAA Feed` and historical storm stress-tests.

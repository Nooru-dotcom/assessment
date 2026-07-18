# 🚛 SpotterLog

**Automated Hours-of-Service (HOS) Compliance & ELD Log Generation**

SpotterLog takes a driver's current location, pickup point, and drop-off point, plans the route, simulates FMCSA Hours-of-Service rules against that route, and generates the resulting duty-status schedule and paper log images — automatically.

<p align="left">
  <img alt="Django" src="https://img.shields.io/badge/Backend-Django%205.2-092E20?style=flat-square&logo=django&logoColor=white">
  <img alt="DRF" src="https://img.shields.io/badge/API-Django%20REST%20Framework-red?style=flat-square">
  <img alt="React" src="https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img alt="Vite" src="https://img.shields.io/badge/Bundler-Vite-646CFF?style=flat-square&logo=vite&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green?style=flat-square">
</p>

---

## 🌐 Live Demo

| | |
|---|---|
| **Frontend** | [spotterassesment.netlify.app](https://spotterassesment.netlify.app) |
| **Backend API** | [nooru.pythonanywhere.com](https://nooru.pythonanywhere.com) |

Just open the frontend link, enter a current location, pickup, drop-off, and cycle hours used — no local setup required to try it out.

---

## 📑 Table of Contents

- [What It Does](#-what-it-does)
- [How It Works](#-how-it-works)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started (Local Development)](#-getting-started-local-development)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Deployment](#-deployment)
- [API Reference](#-api-reference)
- [HOS Rules Implemented](#-hos-rules-implemented)
- [Known Limitations](#-known-limitations--things-to-fix)
- [Contributing](#-contributing)

---

## 🎯 What It Does

A driver enters three locations and how many hours of their 70-hour/8-day cycle they've already used. SpotterLog then:

1. **Geocodes** all three locations to coordinates
2. **Calculates a route** (current → pickup → drop-off) with real distance and duration
3. **Simulates the trip minute-by-minute** against FMCSA Hours-of-Service regulations, automatically inserting rest breaks, 30-minute breaks, and fuel stops wherever the rules require them
4. **Generates a duty-status schedule** (Off Duty / Sleeper Berth / Driving / On Duty Not Driving) with exact timestamps
5. **Draws ELD-style paper log images** for each day of the trip
6. **Renders the route on an interactive map** in the browser

<details>
<summary><strong>▶ Example request/response flow (click to expand)</strong></summary>

```
Current Location:  Los Angeles, CA
Pickup Location:   Phoenix, AZ
Dropoff Location:  Dallas, TX
Cycle Used:        45 hrs
        │
        ▼
 geocode() × 3  →  get_route()  →  generate_schedule()  →  draw_schedule_on_log()
        │                                                          │
        ▼                                                          ▼
  Map with route polyline                          Paper-log images returned to frontend
```

</details>

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[React Frontend<br/>Netlify] -- POST /api/route-log/ --> B[Django REST API<br/>PythonAnywhere]
    B --> C[services.geocode<br/>Nominatim/OSM]
    B --> D[services.get_route<br/>OSRM]
    C --> E[hos_engine.generate_schedule]
    D --> E
    E --> F[log_drawer.draw_schedule_on_log]
    F --> G[JSON response:<br/>route + schedule + log images]
    G --> A
```

| Stage | Module | Responsibility |
|---|---|---|
| Geocoding | `core/services.py` → `geocode()` | Converts a location string into `(lat, lon)` via the **Nominatim** API |
| Routing | `core/services.py` → `get_route()` | Gets distance, duration, and route geometry via the **OSRM** public routing API |
| HOS Simulation | `core/hos_engine.py` → `HOSSimulator` | Walks the route hour-by-hour, enforcing the 11h/14h/70h/8h/30-min/fuel rules and inserting rest periods automatically |
| Log Rendering | `core/log_drawer.py` | Draws the simulated schedule onto an ELD-style grid image using Pillow |
| API Layer | `core/views.py` → `RouteLogView` | Single `POST` endpoint tying the above together |
| Frontend | `frontend/src/App.jsx`, `Map.jsx` | Trip form, results panel, and Leaflet map |

---

## 🧰 Tech Stack

**Backend**
- Django 5.2 + Django REST Framework
- `django-cors-headers` (CORS configured for the deployed Netlify origin)
- `python-dotenv` (loads environment variables locally)
- `whitenoise` (serves static files in production)
- `gunicorn` (production WSGI server)
- Pillow (log image generation)
- `requests` (external API calls)
- SQLite (default database)

**Frontend**
- React 19 + Vite
- `axios` for API calls
- `react-leaflet` / `leaflet` for the interactive map
- `oxlint` for linting

**External APIs**
- [Nominatim (OpenStreetMap)](https://nominatim.openstreetmap.org/) — geocoding
- [OSRM](http://router.project-osrm.org/) — routing

**Hosting**
- Frontend: **Netlify** (`netlify.toml` at repo root)
- Backend: **PythonAnywhere**

---

## 📁 Project Structure

```
assessment/
├── backend/                 # Django project config
│   ├── settings.py          # Env-driven SECRET_KEY, DEBUG, ALLOWED_HOSTS, CORS
│   ├── urls.py
│   ├── assets/               # blank-paper-log.png template used by log_drawer.py
│   └── wsgi.py / asgi.py
├── core/                    # Main Django app
│   ├── views.py             # RouteLogView (POST /api/route-log/)
│   ├── services.py          # geocode() + get_route()
│   ├── hos_engine.py        # HOSSimulator — the HOS rules engine
│   ├── log_drawer.py        # Paper log image generation
│   ├── models.py
│   └── migrations/
├── frontend/                 # React + Vite app
│   └── src/
│       ├── App.jsx           # Trip form + results
│       └── components/
│           └── Map.jsx       # Leaflet route map
├── manage.py
├── requirements.txt
├── netlify.toml              # Netlify build config (frontend subfolder + SPA redirects)
├── render.yaml                # Alternate deployment config
├── .env.example
└── README.md
```

---

## 🚀 Getting Started (Local Development)

### Backend Setup

<details open>
<summary><strong>1. Create and activate a virtual environment</strong></summary>

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```
</details>

<details open>
<summary><strong>2. Install dependencies</strong></summary>

```bash
pip install -r requirements.txt
```
</details>

<details open>
<summary><strong>3. Set up environment variables</strong></summary>

Copy `.env.example` to `.env` and fill in your own values (secret key, allowed hosts, CORS origins):

```bash
copy .env.example .env      # Windows
cp .env.example .env         # macOS/Linux
```
</details>

<details open>
<summary><strong>4. Run migrations</strong></summary>

```bash
python manage.py migrate
```
</details>

<details open>
<summary><strong>5. Start the server</strong></summary>

```bash
python manage.py runserver 8001
```

> The frontend defaults to calling the API on port **8001** unless `VITE_API_URL` is set — see Frontend Setup below.
</details>

### Frontend Setup

```bash
cd frontend
npm install
```

Copy `frontend/.env.example` to `frontend/.env` and set:
```
VITE_API_URL=http://localhost:8001
```

Then run:
```bash
npm run dev
```

Open the printed local URL (typically `http://localhost:5173`).

---

## ☁️ Deployment

- **Frontend (Netlify):** configured via `netlify.toml` — build base is `frontend/`, command `npm run build`, publish directory `dist`, with an SPA fallback redirect. Set `VITE_API_URL` in the Netlify dashboard's environment variables to point at the deployed backend.
- **Backend (PythonAnywhere):** run `python manage.py collectstatic --noinput` after any static-file-related change, and reload the web app from the **Web** tab for changes to take effect. Set `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, and `CORS_ALLOWED_ORIGINS` via environment variables rather than hardcoding them.

---

## 🔌 API Reference

### `POST /api/route-log/`

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `current_location` | string | ✅ | Driver's current location (e.g. `"Los Angeles, CA"`) |
| `pickup_location` | string | ✅ | Pickup location |
| `dropoff_location` | string | ✅ | Drop-off location |
| `current_cycle_used` | number | optional | Hours already used in the driver's current 70-hour/8-day cycle (default `0`) |

**Example**

```json
{
  "current_location": "Los Angeles, CA",
  "pickup_location": "Phoenix, AZ",
  "dropoff_location": "Dallas, TX",
  "current_cycle_used": 45
}
```

**Response**

```json
{
  "route": { "type": "LineString", "coordinates": [...] },
  "schedule": [
    {
      "status": "DRIVING",
      "start_time": "...",
      "end_time": "...",
      "duration_hrs": 8.2,
      "description": "Driving"
    }
  ],
  "images": [ "..." ],
  "distance_meters": 1234567,
  "duration_seconds": 45000,
  "waypoints": [[lat, lon], [lat, lon], [lat, lon]]
}
```

**Error responses** — `400 Bad Request` if any location is missing, can't be geocoded, or a route can't be calculated.

---

## 📜 HOS Rules Implemented

The `HOSSimulator` in `core/hos_engine.py` enforces:

- ✅ **11-hour driving limit** — max 11 hours of driving after a 10-hour rest
- ✅ **14-hour shift window** — driving must stop 14 hours after coming on duty, regardless of breaks taken
- ✅ **30-minute break rule** — required after 8 cumulative hours of driving
- ✅ **70-hour/8-day cycle limit** — triggers a mandatory 34-hour restart when reached
- ✅ **10-hour reset** — resets the driving/shift clocks
- ✅ **34-hour restart** — fully resets the 70-hour cycle
- ✅ **Fueling stops** — inserted every 1,000 miles
- ✅ **On-duty time** for pickup/drop-off (1 hour each, added automatically)

---

## 🐞 Known Limitations / Things to Fix

- Geocoding/routing depend on free public APIs (Nominatim, OSRM) with rate limits — not suited for high-volume production use as-is
- No authentication on the API endpoint currently
- SQLite is used as the database — fine for this scale, but a managed Postgres instance would be preferable for a production deployment

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Push and open a pull request

---

## 📄 License

MIT

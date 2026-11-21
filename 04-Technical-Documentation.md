# 4. Technical Documentation

PortalPulse is structured following clean architectural patterns, maintaining a strict separation of concerns between asynchronous backend routing, local data persistence, and a dynamic single-page frontend interface.

---

## 4.1 Complete Repository Directory Structure

The project follows a modular file organization, grouping connectors, business logic services, and frontend assets into clean, dedicated directories:

`
PortalPulse/
├── 📄 app.py                     # FastAPI application entrypoint & ASGI router
├── 📄 config.py                  # Environment configuration loader & JQL mapper
├── 📄 requirements.txt           # Python package dependencies manifest
├── 📄 run_windows.bat            # Windows execution convenience batch script
├── 📁 data/
│   └── 🗄️ jira_cache.db          # Local SQLite database cache (auto-generated)
├── 📁 connectors/
│   └── 🔌 jira_client.py         # Atlassian Jira REST API v3 client wrapper
├── 📁 services/
│   ├── 🗄️ db.py                  # SQLite database connection & snapshot persistence
│   ├── ⏱️ sync_service.py        # APScheduler background synchronization manager
│   └── ⚙️ ticket_service.py      # Data normalization, deduplication & business logic
└── 📁 frontend/
    ├── 🌐 index.html             # Single-page application HTML skeleton & layout
    ├── 📊 dashboard.js           # Frontend client controller & Chart.js renderer
    └── 🎨 dashboard.css          # Modern dark-mode enterprise stylesheet
`

---

## 4.2 Backend Architecture & Routing Specifications

### A. FastAPI Application Core (pp.py)
* **ASGI Server & Runner:** Powered by uvicorn with automatic reloading enabled (eload=True) for local development.
* **Lifecycle Management:** Utilizes FastAPI event hooks (@app.on_event("startup") and shutdown) to initialize and terminate the APScheduler background thread cleanly.
* **Static Asset Mounting:** Mounts the rontend/ directory directly onto /static, serving UI components at high performance.

### B. RESTful API Endpoints
| Endpoint | Method | Response Type | Core Logic & Exception Handling |
| :--- | :--- | :--- | :--- |
| **/** | GET | FileResponse | Serves the root single-page interface (rontend/index.html). |
| **/api/health** | GET | JSON | Returns system health status ({"status": "ok", "application": "PortalPulse"}). |
| **/api/dashboard** | GET | JSON | Loads the latest cached snapshot via load_snapshot() and computes open/total summary metrics. |
| **/api/additional-dashboard** | GET | JSON | Accepts optional query parameter site (SITE_A, SITE_B, SITE_C, or ALL), returning filtered secondary request streams. |
| **/api/refresh** | POST | JSON | Triggers synchronous re-execution of efresh_all(), forcing immediate remote Jira polling and cache update. |

---

## 4.3 Frontend Single-Page Application (SPA) Architecture

### A. Core Controller (dashboard.js)
* **State Management:** Maintains global frontend state (llTickets, chart instances chart, statusChart, and regional assignee charts).
* **Polling Loop:** Automatically invokes loadDashboard() every 30 seconds (setInterval) to ensure near real-time synchronization without manual intervention.
* **Event-Driven Navigation:** Handles sidebar workspace tab switching (overview vs dditional-dashboard), dynamically updating page titles, subtitles, and CSS transition classes (ctive-section).

### B. Styling & Design System (dashboard.css)
* Built with a cohesive **CSS Custom Properties** design system (:root), defining enterprise dark-mode tokens (--bg: #0b1020, --panel: #121a2d, --line: #26334d, --text: #e8eefb, --muted: #91a0bb).
* Utilizes **CSS Grid** and **Flexbox** to guarantee fully responsive layouts across wide desktop monitors, tablets, and mobile displays.

---
*Maintained by **Dewan Dinata — System Analyst***

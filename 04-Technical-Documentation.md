# 4. Technical Documentation

PortalPulse is structured following clean architectural patterns, maintaining a strict separation of concerns between asynchronous backend routing, local data persistence, and a dynamic single-page frontend interface.

---

## 4.1 Complete Repository Structure & File Manifest

The project follows a modular file organization, grouping connectors, business logic services, and frontend assets into clean, dedicated directories:

| File / Directory Path | Component Type | Primary Technical Responsibility |
| :--- | :--- | :--- |
| app.py | FastAPI Entrypoint | ASGI application initialization, HTTP routing, and server lifecycle hooks. |
| config.py | Configuration Manager | Loads environment variables and builds dynamic JQL query maps. |
| requirements.txt | Dependency Manifest | Lists required third-party Python packages (fastapi, uvicorn, requests, etc.). |
| run_windows.bat | Execution Script | Windows convenience batch script for rapid local application launch. |
| data/jira_cache.db | SQLite Database | Local point-in-time snapshot cache for instantaneous data retrieval. |
| connectors/jira_client.py | REST API Connector | Atlassian Jira v3 HTTP client wrapper with Basic Auth & pagination handling. |
| services/db.py | Persistence Service | Manages SQLite connection pooling and atomic JSON snapshot writes. |
| services/sync_service.py | Background Scheduler | APScheduler worker orchestrating automated background sync intervals. |
| services/ticket_service.py | Business Logic Engine | Normalizes raw Jira responses, deduplicates keys, and computes metrics. |
| frontend/index.html | SPA Skeleton | Single-page application HTML layout embedding Chart.js and CSS assets. |
| frontend/dashboard.js | Client Controller | Asynchronous fetch controller, chart rendering engine, and live search. |
| frontend/dashboard.css | Enterprise Stylesheet | Modern dark-mode design system utilizing CSS custom properties and grid layouts. |

---

## 4.2 Backend Architecture & Routing Specifications

### A. FastAPI Application Core (app.py)
* **ASGI Server & Runner:** Powered by uvicorn with automatic reloading enabled for local development.
* **Lifecycle Management:** Utilizes FastAPI event hooks to initialize and terminate background thread scheduling cleanly.
* **Static Asset Mounting:** Mounts the frontend directory directly onto static routes, serving UI components at high performance.

### B. RESTful API Endpoints
| Endpoint | Method | Response Type | Core Logic & Exception Handling |
| :--- | :--- | :--- | :--- |
| / | GET | FileResponse | Serves the root single-page interface (frontend/index.html). |
| /api/health | GET | JSON | Returns system health status response dictionary. |
| /api/dashboard | GET | JSON | Loads latest cached snapshot and computes open/total summary metrics. |
| /api/additional-dashboard | GET | JSON | Accepts optional query parameter site for filtered secondary request streams. |
| /api/refresh | POST | JSON | Triggers synchronous re-execution, forcing immediate remote Jira polling. |

---

## 4.3 Frontend Single-Page Application (SPA) Architecture

### A. Core Controller (dashboard.js)
* **State Management:** Maintains global frontend state and regional assignee chart instances.
* **Polling Loop:** Automatically invokes loadDashboard every 30 seconds to ensure near real-time synchronization.
* **Event-Driven Navigation:** Handles sidebar workspace tab switching and dynamic view transitions.

### B. Styling & Design System (dashboard.css)
* Built with a cohesive CSS Custom Properties design system defining enterprise dark-mode color tokens.
* Utilizes CSS Grid and Flexbox to guarantee fully responsive layouts across wide desktop monitors, tablets, and mobile displays.

---
*Maintained by Dewan Dinata — System Analyst*

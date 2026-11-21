# 4. Technical Documentation

PortalPulse is structured following clean architectural patterns, maintaining a strict separation of concerns between asynchronous backend routing, local data persistence, and a dynamic single-page frontend interface.

---

## 4.1 Complete Repository Structure & File Manifest

The project follows a modular file organization, grouping connectors, business logic services, and frontend assets into clean, dedicated directories:

| File / Directory Path | Component Type | Primary Technical Responsibility |
| :--- | :--- | :--- |
| **\pp.py\** | FastAPI Entrypoint | ASGI application initialization, HTTP routing, and server lifecycle hooks. |
| **\config.py\** | Configuration Manager | Loads \.env\ environment variables and builds dynamic JQL query maps. |
| **\equirements.txt\** | Dependency Manifest | Lists required third-party Python packages (\astapi\, \uvicorn\, \equests\, etc.). |
| **\un_windows.bat\** | Execution Script | Windows convenience batch script for rapid local application launch. |
| **\data/jira_cache.db\** | SQLite Database | Local point-in-time snapshot cache for instantaneous data retrieval. |
| **\connectors/jira_client.py\** | REST API Connector | Atlassian Jira v3 HTTP client wrapper with Basic Auth & pagination handling. |
| **\services/db.py\** | Persistence Service | Manages SQLite connection pooling and atomic JSON snapshot writes. |
| **\services/sync_service.py\** | Background Scheduler | APScheduler worker orchestrating automated background sync intervals. |
| **\services/ticket_service.py\** | Business Logic Engine | Normalizes raw Jira responses, deduplicates keys, and computes metrics. |
| **\rontend/index.html\** | SPA Skeleton | Single-page application HTML layout embedding Chart.js and CSS assets. |
| **\rontend/dashboard.js\** | Client Controller | Asynchronous fetch controller, chart rendering engine, and live search. |
| **\rontend/dashboard.css\** | Enterprise Stylesheet | Modern dark-mode design system utilizing CSS custom properties and grid layouts. |

---

## 4.2 Backend Architecture & Routing Specifications

### A. FastAPI Application Core (\pp.py\)
* **ASGI Server & Runner:** Powered by \uvicorn\ with automatic reloading enabled (\eload=True\) for local development.
* **Lifecycle Management:** Utilizes FastAPI event hooks (\@app.on_event("startup")\ and \shutdown\) to initialize and terminate the APScheduler background thread cleanly.
* **Static Asset Mounting:** Mounts the \rontend/\ directory directly onto \/static\, serving UI components at high performance.

### B. RESTful API Endpoints
| Endpoint | Method | Response Type | Core Logic & Exception Handling |
| :--- | :--- | :--- | :--- |
| **\/\** | \GET\ | \FileResponse\ | Serves the root single-page interface (\rontend/index.html\). |
| **\/api/health\** | \GET\ | \JSON\ | Returns system health status (\{"status": "ok", "application": "PortalPulse"}\). |
| **\/api/dashboard\** | \GET\ | \JSON\ | Loads the latest cached snapshot via \load_snapshot()\ and computes open/total summary metrics. |
| **\/api/additional-dashboard\** | \GET\ | \JSON\ | Accepts optional query parameter \site\ (\SITE_A\, \SITE_B\, \SITE_C\, or \ALL\), returning filtered secondary request streams. |
| **\/api/refresh\** | \POST\ | \JSON\ | Triggers synchronous re-execution of \efresh_all()\, forcing immediate remote Jira polling and cache update. |

---

## 4.3 Frontend Single-Page Application (SPA) Architecture

### A. Core Controller (\dashboard.js\)
* **State Management:** Maintains global frontend state (\llTickets\, chart instances \chart\, \statusChart\, and regional assignee charts).
* **Polling Loop:** Automatically invokes \loadDashboard()\ every 30 seconds (\setInterval\) to ensure near real-time synchronization without manual intervention.
* **Event-Driven Navigation:** Handles sidebar workspace tab switching (\overview\ vs \dditional-dashboard\), dynamically updating page titles, subtitles, and CSS transition classes (\ctive-section\).

### B. Styling & Design System (\dashboard.css\)
* Built with a cohesive **CSS Custom Properties** design system (\:root\), defining enterprise dark-mode tokens (\--bg: #0b1020\, \--panel: #121a2d\, \--line: #26334d\, \--text: #e8eefb\, \--muted: #91a0bb\).
* Utilizes **CSS Grid** and **Flexbox** to guarantee fully responsive layouts across wide desktop monitors, tablets, and mobile displays.

---
*Maintained by **Dewan Dinata — System Analyst***

<!-- Verified by Senior Engineer -->

<!-- Clean refresh -->

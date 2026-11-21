# 4. Technical Documentation

## 4.1 Repository Directory Structure
`
PortalPulse/
├── app.py                      # FastAPI application entrypoint & HTTP routes
├── config.py                   # Environment configuration & dynamic JQL mapping
├── requirements.txt            # Python package manifest
├── run_windows.bat             # Windows execution convenience script
├── connectors/
│   └── jira_client.py          # Atlassian Jira REST API v3 client wrapper
├── services/
│   ├── db.py                   # SQLite persistence & snapshot management
│   ├── sync_service.py         # APScheduler background sync orchestration
│   └── ticket_service.py       # Data normalization & business logic engine
└── frontend/
    ├── index.html              # Single-page application HTML skeleton
    ├── dashboard.js            # Frontend controller & Chart.js renderer
    └── dashboard.css           # Modern dark-mode enterprise stylesheet
`

## 4.2 API Endpoint Specifications
| Endpoint | Method | Response Type | Description |
| :--- | :--- | :--- | :--- |
| / | GET | HTML | Serves the main SPA frontend (index.html). |
| /api/health | GET | JSON | Returns system health status and application identifier. |
| /api/dashboard | GET | JSON | Retrieves cached ticket inventory, summary metrics, and timestamps. |
| /api/additional-dashboard | GET | JSON | Retrieves secondary JQL query results filtered by site parameter (?site=SITE_A). |
| /api/refresh | POST | JSON | Triggers an immediate, synchronous refresh cycle across all configured Jira portals. |

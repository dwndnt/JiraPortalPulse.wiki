# 2. System Architecture

PortalPulse is engineered using a decoupled, asynchronous client-server architecture optimized for local execution and seamless third-party API integration.

## 2.1 High-Level Architecture Topology
`
┌─────────────────────┐       REST API v3 (HTTPS)       ┌──────────────────────────┐
│                     │ ──────────────────────────────> │                          │
│   Jira Cloud Server │                                 │  JiraClient (Python)     │
│  (Site A / B / C)   │ <────────────────────────────── │  - HTTP Basic Auth       │
│                     │        JSON Payload             │  - Pagination Handler    │
└─────────────────────%                                 └────────────┬─────────────┘
                                                                     │
                                                                     ▼
┌─────────────────────<──────────────────────────────── ┌──────────────────────────┐
│  FastAPI Backend Server                               │  SQLite Persistence Layer│
│  - RESTful Endpoints (/api/*)                       │  - Atomic JSON Snapshots │
│  - APScheduler Background Worker                      │  - Local Cache DB        │
└──────────┬──────────┘                                 └──────────────────────────┘
           │
           │ Static Asset & JSON Delivery
           ▼
┌──────────────────────────────────────────────────────┐
│  Frontend Client Interface                           │
│  - Single-Page Application (HTML5 / Modern CSS)      │
│  - Dynamic Chart.js Analytics Engine                 │
│  - Real-time Client-Side Filtering & Live Search     │
└──────────────────────────────────────────────────────┘
`

## 2.2 Subsystem Breakdown
1. **API Gateway & Routing (pp.py):** Built on FastAPI for high throughput, asynchronous support, and automatic OpenAPI documentation generation.
2. **Background Synchronization Engine (sync_service.py):** Powered by APScheduler to poll remote Jira portals at configurable intervals (REFRESH_MINUTES) without blocking user requests.
3. **Data Connector (jira_client.py):** Encapsulates Atlassian REST API v3 interactions, enforcing Basic Authentication and automated 
extPageToken traversal.
4. **Local Persistence Store (db.py):** Manages SQLite connections and stores point-in-time synchronization snapshots.

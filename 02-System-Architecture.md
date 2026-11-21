# 2. System Architecture

PortalPulse is engineered upon a robust, decoupled client-server architecture designed for low latency, fault tolerance, and absolute local control across multiple Atlassian Jira environments.

---

## 2.1 System Architecture Topology

The architectural layers, protocols, and data pathways within the application are structured as follows:

| Layer / Component | Technology / Protocol | Primary Responsibility |
| :--- | :--- | :--- |
| **External Jira Cloud** | Atlassian REST API v3 / JQL | Source systems for project issues (SITE_A, SITE_B, SITE_C). |
| **Data Connector** | equests / HTTP Basic Auth | Secure communication, credential management, and 
extPageToken pagination. |
| **Sync Scheduler** | APScheduler (Background Worker) | Periodic background synchronization governed by REFRESH_MINUTES. |
| **Normalization Engine** | Python Business Logic | Data transformation, field mapping, deduplication, and snapshot building. |
| **Persistence Store** | SQLite (jira_cache.db) | Atomic local caching for instantaneous data retrieval. |
| **API Gateway** | FastAPI (pp.py) | RESTful endpoint routing (/api/dashboard, /api/refresh, etc.). |
| **Frontend Client** | HTML5, Modern CSS3, Chart.js | Single-page application UI, real-time filtering, and visual analytics. |

---

## 2.2 Detailed Subsystem Breakdown

### 1. FastAPI Backend Gateway (pp.py)
* Asynchronous RESTful routing and endpoint management.
* Handles HTTP requests for dashboard data, additional requests, and manual refreshes.
* Manages server startup and shutdown hooks for background worker threads.

### 2. Background Synchronization Service (sync_service.py)
* Powered by **APScheduler**.
* Periodically invokes efresh_all() at configured intervals (REFRESH_MINUTES).
* Decouples remote Jira polling from user interface interactions.

### 3. Jira Connector & Pagination Engine (jira_client.py)
* Authenticates requests via HTTP Basic Auth (ATLASSIAN_EMAIL and ATLASSIAN_API_TOKEN).
* Interacts with Atlassian REST API v3 search endpoints (/rest/api/3/search/jql).
* Automates 
extPageToken iteration to prevent result truncation.

### 4. Local Persistence Layer (db.py)
* Zero-configuration SQLite database (data/jira_cache.db).
* Stores point-in-time serialized JSON snapshots of normalized tickets.
* Ensures instantaneous read speeds for client-side queries.

---
*Maintained by **Dewan Dinata — System Analyst***

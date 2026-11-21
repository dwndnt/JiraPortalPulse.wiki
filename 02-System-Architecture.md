# 2. System Architecture

PortalPulse is engineered upon a robust, decoupled client-server architecture. It is specifically designed to guarantee low latency, robust fault tolerance, and absolute local control when aggregating multi-portal Atlassian Jira environments.

---

## 2.1 High-Level Architecture Topology & Data Flow

The ASCII architectural schematic below illustrates the end-to-end component interaction, data flow pipelines, and synchronization boundaries within the PortalPulse ecosystem:

`	ext
+-------------------------------------------------------------------------+
|                      ATLASSIAN JIRA CLOUD ECOSYSTEM                     |
|                                                                         |
|  +--------------------+   +--------------------+   +-----------------+  |
|  | Jira Portal Site A |   | Jira Portal Site B |   | Jira Portal C   |  |
|  | (REST API v3 / JQL)|   | (REST API v3 / JQL)|   | (REST API v3)   |  |
|  +---------+----------+   +---------+----------+   +--------+--------+  |
+------------|------------------------|-----------------------|-----------+
             |                        |                       |
             +------------------------+-----------------------+
                                      | HTTPS (Basic Auth)
                                      v
+-------------------------------------------------------------------------+
|                  PORTALPULSE BACKEND (FastAPI / Python)                 |
|                                                                         |
|   +-----------------------------------------------------------------+   |
|   |                      JiraClient Connector                       |   |
|   |         - HTTP Basic Auth  |  - nextPageToken Pagination        |   |
|   +---------------------------------+-------------------------------+   |
|                                     |                                   |
|   +---------------------------------+-------------------------------+   |
|   |               APScheduler Background Worker Thread              |   |
|   |               (Configured Interval: REFRESH_MINUTES)            |   |
|   +---------------------------------+-------------------------------+   |
|                                     |                                   |
|   +---------------------------------+-------------------------------+   |
|   |                        Ticket Service Engine                    |   |
|   |          - Data Normalization  |  - Deduplication & Merging     |   |
|   +---------------------------------+-------------------------------+   |
|                                     |                                   |
|   +---------------------------------+-------------------------------+   |
|   |                    SQLite Persistence Layer                     |   |
|   |                    (data/jira_cache.db Storage)                 |   |
|   +---------------------------------+-------------------------------+   |
|                                     |                                   |
|   +---------------------------------+-------------------------------+   |
|   |                       FastAPI Gateway Server                    |   |
|   |     (/api/dashboard, /api/additional-dashboard, /api/refresh)   |   |
|   +---------------------------------+-------------------------------+   |
+-------------------------------------|-----------------------------------+
                                      | JSON API Responses
                                      v
+-------------------------------------------------------------------------+
|                  PORTALPULSE FRONTEND CLIENT (Browser UI)               |
|                                                                         |
|   +-----------------------------------------------------------------+   |
|   |                    Single-Page Application                      |   |
|   |  - HTML5 / Modern CSS3 Dark UI  |  - Dynamic Chart.js Analytics   |   |
|   |  - Client-side Live Search      |  - Instant Multi-Criteria Filters|   |
|   +-----------------------------------------------------------------+   |
+-------------------------------------------------------------------------+
`

---

## 2.2 Detailed Subsystem Breakdown

### A. API Gateway & Application Core (pp.py)
* Built upon **FastAPI**, providing high-performance asynchronous request handling and automatic OpenAPI specification generation.
* Manages application lifecycle events (startup and shutdown) to seamlessly initialize and terminate background worker threads.
* Serves static frontend assets and exposes RESTful JSON endpoints for client consumption.

### B. Background Synchronization Service (sync_service.py & 	icket_service.py)
* Powered by **APScheduler**, running an independent background thread that executes efresh_all() at configurable intervals (REFRESH_MINUTES).
* Eliminates the need for manual polling by ensuring local caches are proactively updated in the background.
* Gracefully handles connection timeouts or partial site failures, logging warnings into error buffers without crashing the server.

### C. Jira Connector & Pagination Engine (jira_client.py)
* Implements secure HTTP Basic Authentication using ATLASSIAN_EMAIL and ATLASSIAN_API_TOKEN.
* Communicates exclusively with Atlassian REST API v3 endpoints (/rest/api/3/search/jql).
* Automatically manages pagination via 
extPageToken traversal, ensuring large project inventories (thousands of issues) are fully retrieved without truncation.

### D. Local Persistence Layer (db.py)
* Utilizes **SQLite** (data/jira_cache.db) as a lightweight, zero-configuration local database.
* Stores point-in-time synchronization snapshots in atomic JSON text columns alongside metadata (efreshed_at, error logs, query statistics).
* Guarantees instantaneous read performance for client requests, isolating the UI from remote network latency.

---
*Maintained by **Dewan Dinata — System Analyst***

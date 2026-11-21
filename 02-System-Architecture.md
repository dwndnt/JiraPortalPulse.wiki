# 2. System Architecture

PortalPulse is engineered upon a robust, decoupled client-server architecture. It is specifically designed to guarantee low latency, robust fault tolerance, and absolute local control when aggregating multi-portal Atlassian Jira environments.

---

## 2.1 High-Level Architecture Topology & Data Flow

The diagram below illustrates the end-to-end component interaction, data flow pipelines, and synchronization boundaries within the PortalPulse ecosystem:

`mermaid
graph TD
    subgraph External_Cloud ["Atlassian Jira Cloud Ecosystem"]
        JiraA["Jira Portal — Site A<br/>(REST API v3 / JQL)"]
        JiraB["Jira Portal — Site B<br/>(REST API v3 / JQL)"]
        JiraC["Jira Portal — Site C<br/>(REST API v3 / JQL)"]
    end

    subgraph Local_Backend ["PortalPulse Backend (FastAPI / Python)"]
        Client["JiraClient Connector<br/>- HTTP Basic Auth<br/>- nextPageToken Pagination"]
        Scheduler["APScheduler Background Worker<br/>(Configured Interval: REFRESH_MINUTES)"]
        Service["Ticket Service<br/>- Normalization Engine<br/>- Deduplication & Merging"]
        DB[(SQLite Persistence Layer<br/>data/jira_cache.db)]
        API["FastAPI Gateway<br/>- /api/dashboard<br/>- /api/additional-dashboard<br/>- /api/refresh"]
    end

    subgraph Local_Frontend ["PortalPulse Frontend Client (Browser UI)"]
        UI["Single-Page Application<br/>- HTML5 / Modern CSS3<br/>- Dynamic Chart.js Analytics<br/>- Client-side Live Search & Filters"]
    end

    %% Data Flow Connections
    JiraA -.->|HTTPS / REST v3| Client
    JiraB -.->|HTTPS / REST v3| Client
    JiraC -.->|HTTPS / REST v3| Client

    Scheduler -->|Triggers Refresh| Service
    Service -->|Executes Queries| Client
    Client -->|Raw JSON Issues| Service
    Service -->|Normalized Payload| DB
    
    API -->|Reads Snapshot| DB
    UI -->|Async Fetch API| API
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

<html>
<body>
<!--StartFragment--><h1><span>PortalPulse</span></h1><p><strong><span>A centralized Jira analytics dashboard for monitoring tickets across multiple Jira Cloud sites.</span></strong></p><p><span>PortalPulse is a lightweight, locally hosted dashboard designed to consolidate Jira issues from multiple Jira Cloud sites into a unified monitoring interface.</span></p><p><span>It provides centralized ticket tracking, cross-portal metrics, configurable JQL queries, automated data synchronization, and interactive visualizations to help teams monitor their analytics workload more efficiently.</span></p><div><hr></div><h1><span>Wiki Contents</span></h1><ol start="1"><li><p><a href="#1-overview"><span>Overview</span></a></p></li><li><p><a href="#2-key-features"><span>Key Features</span></a></p></li><li><p><a href="#3-technology-stack"><span>Technology Stack</span></a></p></li><li><p><a href="#4-system-architecture"><span>System Architecture</span></a></p></li><li><p><a href="#5-installation--setup"><span>Installation &amp; Setup</span></a></p></li><li><p><a href="#6-configuration"><span>Configuration</span></a></p></li><li><p><a href="#7-dashboard-modules"><span>Dashboard Modules</span></a></p></li><li><p><a href="#8-api-reference"><span>API Reference</span></a></p></li><li><p><a href="#9-data-synchronization"><span>Data Synchronization</span></a></p></li><li><p><a href="#10-database--data-structure"><span>Database &amp; Data Structure</span></a></p></li><li><p><a href="#11-security-considerations"><span>Security Considerations</span></a></p></li><li><p><a href="#12-troubleshooting"><span>Troubleshooting</span></a></p></li></ol><div><hr></div><h1><span>1. Overview</span></h1><h2><span>1.1 Introduction</span></h2><p><span>PortalPulse is a centralized Jira monitoring solution that integrates ticket information from multiple Jira Cloud environments.</span></p><p><span>Instead of accessing each Jira portal separately, users can monitor ticket inventories, workload distribution, status summaries, and additional requests through a single dashboard.</span></p><p><span>The application is designed to run locally, providing a lightweight solution without requiring a dedicated cloud infrastructure.</span></p><h2><span>1.2 Objectives</span></h2><p><span>PortalPulse aims to:</span></p><ul><li><p><span>Centralize Jira ticket monitoring across multiple Jira Cloud sites.</span></p></li><li><p><span>Provide consolidated visibility into ticket status and workload distribution.</span></p></li><li><p><span>Support configurable JQL queries for different monitoring requirements.</span></p></li><li><p><span>Automate data retrieval and periodic synchronization.</span></p></li><li><p><span>Present ticket information through interactive metrics and visualizations.</span></p></li><li><p><span>Reduce the need for manual navigation between Jira portals.</span></p></li></ul><h2><span>1.3 Supported Environments</span></h2><p><span>The application supports multiple configurable Jira Cloud sites.</span></p><p><span>The default project configuration is structured around three portal environments:</span></p>
Portal | Configuration
-- | --
Site A | JIRA_SITE_A_URL
Site B | JIRA_SITE_B_URL
Site C | JIRA_SITE_C_URL

<h2><span>8.4 POST /api/refresh</span></h2><p><span>Triggers manual data synchronization.</span></p><p><strong><span>Method:</span></strong><span> </span><code><span>POST</span></code></p><p><strong><span>Endpoint:</span></strong></p><pre><code><span>/api/refresh</span></code></pre><p><span>This endpoint initiates a synchronization process to retrieve updated Jira issue information.</span></p><div><hr></div><h1><span>9. Data Synchronization</span></h1><h2><span>9.1 Synchronization Process</span></h2><p><span>PortalPulse retrieves Jira data through a centralized synchronization workflow.</span></p><p><span>The general process consists of:</span></p><ol start="1"><li><p><span>Load configured Jira portal settings.</span></p></li><li><p><span>Execute primary and secondary JQL queries.</span></p></li><li><p><span>Retrieve Jira issues through the REST API.</span></p></li><li><p><span>Process paginated responses.</span></p></li><li><p><span>Normalize retrieved issue fields.</span></p></li><li><p><span>Consolidate results from configured portals.</span></p></li><li><p><span>Deduplicate ticket records.</span></p></li><li><p><span>Record query-level results and errors.</span></p></li><li><p><span>Save the latest snapshot into SQLite.</span></p></li><li><p><span>Make the synchronized data available through dashboard endpoints.</span></p></li></ol><h2><span>9.2 Synchronization Methods</span></h2><p><span>PortalPulse supports two synchronization methods.</span></p><p><strong><span>Automatic Synchronization</span></strong></p><p><span>APScheduler triggers synchronization based on the configured </span><code><span>REFRESH_MINUTES</span></code><span> interval.</span></p><p><strong><span>Manual Synchronization</span></strong></p><p><span>Users can initiate synchronization through the dashboard refresh functionality.</span></p><h2><span>9.3 Synchronization Error Handling</span></h2><p><span>The synchronization process captures errors at the query level.</span></p><p><span>This allows the application to retain information about successful and unsuccessful retrieval operations across configured portals.</span></p><p><span>A synchronization attempt may produce a partial dataset when some queries fail. Therefore, the refresh timestamp should be interpreted as the latest synchronization attempt rather than confirmation that every query completed successfully.</span></p><div><hr></div><h1><span>10. Database &amp; Data Structure</span></h1><h2><span>10.1 Database</span></h2><p><span>PortalPulse uses SQLite for local snapshot persistence.</span></p><p><span>The default database location is:</span></p><pre><code><span>data/jira_cache.db</span></code></pre><h2><span>10.2 Snapshot Storage</span></h2><p><span>The application stores the latest synchronization snapshot in a database record.</span></p><p><span>The snapshot contains:</span></p><ul><li><p><span>Synchronization timestamp.</span></p></li><li><p><span>Consolidated ticket payload.</span></p></li><li><p><span>Query-level errors.</span></p></li><li><p><span>Query counts.</span></p></li></ul><p><span>The ticket payload is stored as JSON.</span></p><h2><span>10.3 Ticket Identification</span></h2><p><span>Each normalized ticket uses a combined identifier based on its portal code and Jira issue key.</span></p><p><span>Conceptually:</span></p><pre><code><span>PORTAL_CODE:ISSUE_KEY</span></code></pre><p><span>This allows tickets from different Jira portals to be distinguished, even when their Jira issue keys are identical.</span></p><h2><span>10.4 Data Persistence Behavior</span></h2><p><span>PortalPulse maintains the latest synchronized snapshot rather than a historical snapshot archive.</span></p><p><span>The dashboard loads the stored snapshot when available, allowing previously retrieved information to remain accessible between synchronization attempts.</span></p><div><hr></div><h1><span>11. Security Considerations</span></h1><p><span>PortalPulse is designed primarily for local use.</span></p><p><span>The following considerations should be observed when configuring or operating the application.</span></p><h2><span>11.1 API Token Protection</span></h2><ul><li><p><span>Store Jira credentials in the local </span><code><span>.env</span></code><span> file.</span></p></li><li><p><span>Do not commit </span><code><span>.env</span></code><span> to the Git repository.</span></p></li><li><p><span>Avoid sharing API tokens in source code, screenshots, or logs.</span></p></li><li><p><span>Revoke and regenerate tokens if they are exposed.</span></p></li></ul><h2><span>11.2 Local Network Exposure</span></h2><p><span>The default application host is:</span></p><pre><code><span>127.0.0.1</span></code></pre><p><span>This restricts the application to the local machine by default.</span></p><p><span>Do not expose the application to a public network or other users without implementing appropriate authentication and access controls.</span></p><h2><span>11.3 Local Database Protection</span></h2><p><span>The SQLite database may contain Jira ticket summaries and other operational information.</span></p><p><span>Ensure that the local database file is protected and is not unintentionally distributed.</span></p><h2><span>11.4 External Frontend Dependencies</span></h2><p><span>The frontend uses external resources, including Chart.js and Google Fonts.</span></p><p><span>Consider dependency version pinning and Subresource Integrity where applicable.</span></p><div><hr></div><h1><span>12. Troubleshooting</span></h1><h2><span>12.1 Jira Authentication Failure</span></h2><p><strong><span>Possible causes:</span></strong></p><ul><li><p><span>Incorrect Atlassian email.</span></p></li><li><p><span>Invalid or expired API token.</span></p></li><li><p><span>Insufficient Jira permissions.</span></p></li></ul><p><strong><span>Recommended actions:</span></strong></p><ol start="1"><li><p><span>Verify </span><code><span>ATLASSIAN_EMAIL</span></code><span>.</span></p></li><li><p><span>Verify </span><code><span>ATLASSIAN_API_TOKEN</span></code><span>.</span></p></li><li><p><span>Confirm that the account can access the configured Jira sites.</span></p></li><li><p><span>Generate a new API token if necessary.</span></p></li></ol><h2><span>12.2 Jira Connection Failure</span></h2><p><strong><span>Possible causes:</span></strong></p><ul><li><p><span>Incorrect portal URL.</span></p></li><li><p><span>Network connectivity issues.</span></p></li><li><p><span>Jira Cloud service unavailability.</span></p></li><li><p><span>Request timeout.</span></p></li></ul><p><strong><span>Recommended actions:</span></strong></p><ol start="1"><li><p><span>Verify each configured Jira base URL.</span></p></li><li><p><span>Check internet connectivity.</span></p></li><li><p><span>Confirm that the Jira portal is accessible.</span></p></li><li><p><span>Review synchronization warnings.</span></p></li></ol><h2><span>12.3 Dashboard Displays No Tickets</span></h2><p><strong><span>Possible causes:</span></strong></p><ul><li><p><span>Incorrect JQL configuration.</span></p></li><li><p><span>No matching Jira issues.</span></p></li><li><p><span>Authentication or permission problems.</span></p></li><li><p><span>Failed synchronization.</span></p></li></ul><p><strong><span>Recommended actions:</span></strong></p><ol start="1"><li><p><span>Validate the configured JQL directly in Jira.</span></p></li><li><p><span>Confirm that the Jira account can view the matching issues.</span></p></li><li><p><span>Trigger a manual refresh.</span></p></li><li><p><span>Review query-level synchronization errors.</span></p></li></ol><h2><span>12.4 Application Fails to Start</span></h2><p><strong><span>Possible causes:</span></strong></p><ul><li><p><span>Missing Python dependencies.</span></p></li><li><p><span>Incorrect Python environment.</span></p></li><li><p><span>Invalid environment configuration.</span></p></li><li><p><span>Port already in use.</span></p></li></ul><p><strong><span>Recommended actions:</span></strong></p><ol start="1"><li><p><span>Activate the correct virtual environment.</span></p></li><li><p><span>Install dependencies from </span><code><span>requirements.txt</span></code><span>.</span></p></li><li><p><span>Verify the </span><code><span>.env</span></code><span> configuration.</span></p></li><li><p><span>Check whether the configured application port is available.</span></p></li></ol><h2><span>12.5 Dashboard Data Is Not Updated</span></h2><p><strong><span>Possible causes:</span></strong></p><ul><li><p><span>Automatic synchronization has not completed.</span></p></li><li><p><span>Jira API requests failed.</span></p></li><li><p><span>A previous snapshot is still being displayed.</span></p></li></ul><p><strong><span>Recommended actions:</span></strong></p><ol start="1"><li><p><span>Trigger manual synchronization.</span></p></li><li><p><span>Check query-level warnings.</span></p></li><li><p><span>Verify Jira connectivity.</span></p></li><li><p><span>Review the latest refresh timestamp.</span></p></li></ol><div><hr></div><h1><span>Documentation Notes</span></h1><p><span>This Wiki describes the current application structure and intended operational behavior.</span></p><p><span>The following capabilities are not part of the documented current implementation:</span></p><ul><li><p><span>User authentication and role-based access management.</span></p></li><li><p><span>Cloud-hosted deployment.</span></p></li><li><p><span>Historical snapshot analytics.</span></p></li><li><p><span>Ticket creation or modification through the dashboard.</span></p></li><li><p><span>Export functionality.</span></p></li></ul><p><span>Any future implementation of these capabilities should be documented separately as part of the corresponding feature updates.</span></p><!--EndFragment-->
</body>
</html># PortalPulse

**A centralized Jira analytics dashboard for monitoring tickets across multiple Jira Cloud sites.**

PortalPulse is a lightweight, locally hosted dashboard designed to consolidate Jira issues from multiple Jira Cloud sites into a unified monitoring interface.

It provides centralized ticket tracking, cross-portal metrics, configurable JQL queries, automated data synchronization, and interactive visualizations to help teams monitor their analytics workload more efficiently.

---

# Wiki Contents

1. [[Overview](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#1-overview)](#1-overview)
2. [[Key Features](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#2-key-features)](#2-key-features)
3. [[Technology Stack](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#3-technology-stack)](#3-technology-stack)
4. [[System Architecture](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#4-system-architecture)](#4-system-architecture)
5. [[Installation & Setup](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#5-installation--setup)](#5-installation--setup)
6. [[Configuration](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#6-configuration)](#6-configuration)
7. [[Dashboard Modules](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#7-dashboard-modules)](#7-dashboard-modules)
8. [[API Reference](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#8-api-reference)](#8-api-reference)
9. [[Data Synchronization](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#9-data-synchronization)](#9-data-synchronization)
10. [[Database & Data Structure](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#10-database--data-structure)](#10-database--data-structure)
11. [[Security Considerations](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#11-security-considerations)](#11-security-considerations)
12. [[Troubleshooting](https://github.com/dwndnt/JiraPortalPulse/wiki/_new#12-troubleshooting)](#12-troubleshooting)

---

# 1. Overview

## 1.1 Introduction

PortalPulse is a centralized Jira monitoring solution that integrates ticket information from multiple Jira Cloud environments.

Instead of accessing each Jira portal separately, users can monitor ticket inventories, workload distribution, status summaries, and additional requests through a single dashboard.

The application is designed to run locally, providing a lightweight solution without requiring a dedicated cloud infrastructure.

## 1.2 Objectives

PortalPulse aims to:

- Centralize Jira ticket monitoring across multiple Jira Cloud sites.
- Provide consolidated visibility into ticket status and workload distribution.
- Support configurable JQL queries for different monitoring requirements.
- Automate data retrieval and periodic synchronization.
- Present ticket information through interactive metrics and visualizations.
- Reduce the need for manual navigation between Jira portals.

## 1.3 Supported Environments

The application supports multiple configurable Jira Cloud sites.

The default project configuration is structured around three portal environments:

| Portal | Configuration |
|---|---|
| Site A | `JIRA_SITE_A_URL` |
| Site B | `JIRA_SITE_B_URL` |
| Site C | `JIRA_SITE_C_URL` |

Each portal can have its own primary and secondary JQL query.

---

# 2. Key Features

## 2.1 Multi-Portal Integration

Connects multiple Jira Cloud sites through a centralized application configuration.

## 2.2 Centralized Ticket Monitoring

Consolidates retrieved Jira issues into a unified ticket inventory.

## 2.3 Configurable JQL Queries

Supports separate JQL configurations for primary ticket monitoring and additional requests.

## 2.4 Overview & Metrics

Provides consolidated monitoring indicators, including:

- Total tickets.
- Active tickets.
- Ticket distribution by status.
- Ticket distribution by Jira site.
- Assignee workload distribution.

## 2.5 Additional Requests

Provides a separate monitoring interface for issues retrieved through secondary JQL queries.

Users can filter additional requests by Jira site.

## 2.6 Automated Synchronization

Supports scheduled synchronization through APScheduler, with a configurable refresh interval.

Manual synchronization is also available through the dashboard.

## 2.7 Local Data Persistence

Uses SQLite to store the latest synchronized snapshot, allowing the dashboard to load previously retrieved data without immediately querying Jira.

## 2.8 Error Monitoring

Displays synchronization warnings and query-level errors to help identify unsuccessful data retrieval operations.

---

# 3. Technology Stack

PortalPulse uses a lightweight Python-based backend with a vanilla JavaScript frontend.

| Component | Technology |
|---|---|
| Backend Framework | FastAPI |
| Application Server | Uvicorn |
| Programming Language | Python |
| Frontend | HTML, CSS, JavaScript |
| Visualization | Chart.js |
| Database | SQLite |
| Jira Integration | Jira Cloud REST API v3 |
| HTTP Client | Requests |
| Environment Management | python-dotenv |
| Task Scheduling | APScheduler |

---

# 4. System Architecture

## 4.1 Architecture Overview

PortalPulse follows a modular architecture that separates API handling, Jira integration, business logic, synchronization, and data persistence.

The main application flow is:

User Interface → FastAPI → Ticket Service → Jira Client → Jira Cloud API

Retrieved data is normalized and stored in SQLite before being presented through the dashboard API.

## 4.2 Project Structure

```text
JiraPortalPulse/
│
├── app.py
├── config.py
├── requirements.txt
├── run_windows.bat
├── .env.example
├── README.md
│
├── connectors/
│   └── jira_client.py
│
├── services/
│   ├── ticket_service.py
│   ├── db.py
│   └── sync_service.py
│
├── frontend/
│   ├── index.html
│   ├── dashboard.js
│   └── dashboard.css
│
└── data/
    └── jira_cache.db
```

## 4.3 Core Components

### app.py

The main application entry point.

Responsibilities:

- Initialize the FastAPI application.
- Register API endpoints.
- Serve the frontend.
- Initialize and terminate the synchronization scheduler.
- Trigger the initial data synchronization.

### config.py

Centralizes application configuration.

Responsibilities:

- Load environment variables.
- Define Jira portal configurations.
- Configure JQL queries.
- Set application host, port, and refresh interval.
- Define the Jira fields retrieved through the API.

### connectors/jira_client.py

Handles communication with Jira Cloud REST API v3.

Responsibilities:

- Authenticate using Jira email and API token.
- Retrieve Jira issues.
- Handle paginated search results.
- Manage HTTP requests and timeouts.

### services/ticket_service.py

Contains the primary ticket processing logic.

Responsibilities:

- Retrieve issues from configured Jira portals.
- Normalize Jira issue data.
- Combine results from multiple queries.
- Deduplicate ticket records.
- Track query-level synchronization results.
- Generate dashboard datasets.

### services/db.py

Handles SQLite database operations.

Responsibilities:

- Initialize database storage.
- Save synchronized snapshots.
- Retrieve previously stored snapshots.

### services/sync_service.py

Manages automated synchronization.

Responsibilities:

- Configure APScheduler.
- Execute periodic synchronization.
- Trigger initial synchronization during application startup.
- Stop the scheduler during application shutdown.

### frontend/

Contains the dashboard interface and client-side logic.

- `index.html`: Dashboard structure and layout.
- `dashboard.js`: API integration, filtering, rendering, and chart interactions.
- `dashboard.css`: Dashboard styling and responsive layout.

---

# 5. Installation & Setup

## 5.1 Prerequisites

Before running PortalPulse, ensure that the following components are available:

- Python 3.10 or later.
- Access to the required Jira Cloud sites.
- A valid Atlassian account email.
- Jira API token with the necessary permissions.
- Git, if cloning the repository.

## 5.2 Clone the Repository

```bash
git clone https://github.com/dwndnt/JiraPortalPulse.git
cd JiraPortalPulse
```

## 5.3 Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

## 5.4 Install Dependencies

```bash
pip install -r requirements.txt
```

## 5.5 Configure Environment Variables

Create a `.env` file in the project root directory.

Use `.env.example` as the configuration reference.

Add the required Jira credentials and portal settings before starting the application.

## 5.6 Run the Application

On Windows, the application can be started using:

```bash
run_windows.bat
```

Alternatively, activate the virtual environment and run:

```bash
python app.py
```

## 5.7 Access the Dashboard

Open the following address in your browser:

```text
http://127.0.0.1:8000
```

---

# 6. Configuration

PortalPulse uses environment variables to manage application settings and Jira connections.

## 6.1 Application Settings

| Variable | Description | Default |
|---|---|---|
| `APP_HOST` | Application host address | `127.0.0.1` |
| `APP_PORT` | Application port | `8000` |
| `REFRESH_MINUTES` | Automatic synchronization interval | `15` |

## 6.2 Jira Authentication

| Variable | Description |
|---|---|
| `ATLASSIAN_EMAIL` | Atlassian account email |
| `ATLASSIAN_API_TOKEN` | Jira API authentication token |

The same credentials are used for the configured Jira portals.

## 6.3 Jira Portal Configuration

Each portal requires a base URL and two JQL configurations.

| Portal | Base URL | Primary JQL | Secondary JQL |
|---|---|---|---|
| Site A | `JIRA_SITE_A_URL` | `JIRA_SITE_A_JQL` | `JIRA_SITE_A_SECONDARY_JQL` |
| Site B | `JIRA_SITE_B_URL` | `JIRA_SITE_B_JQL` | `JIRA_SITE_B_SECONDARY_JQL` |
| Site C | `JIRA_SITE_C_URL` | `JIRA_SITE_C_JQL` | `JIRA_SITE_C_SECONDARY_JQL` |

## 6.4 JQL Configuration

PortalPulse separates its monitoring queries into two categories:

**Primary JQL**

Used to retrieve the main ticket inventory displayed in the Overview & Metrics module.

**Secondary JQL**

Used to retrieve additional requests displayed in the Additional Requests module.

This separation allows the application to monitor different ticket categories independently.

## 6.5 Jira Fields

The application retrieves relevant Jira issue fields, including:

- Summary
- Status
- Assignee
- Created date
- Updated date
- Due date
- Priority
- Issue type
- Project
- Reporter
- Resolution

---

# 7. Dashboard Modules

## 7.1 Overview & Metrics

The main dashboard provides a consolidated view of Jira tickets across configured portals.

Its primary components include:

**KPI Cards**

Display summarized ticket indicators, including total and active ticket counts.

**Ticket Distribution**

Visualizes the distribution of tickets across Jira sites.

**Status Distribution**

Provides a consolidated view of ticket statuses.

**Assignee Distribution**

Displays workload distribution based on ticket assignments for each portal.

**Ticket Inventory**

Provides a searchable and filterable list of retrieved tickets.

**Synchronization Information**

Displays the latest refresh timestamp and query-level warnings.

## 7.2 Additional Requests

The Additional Requests module provides a separate view of tickets retrieved through secondary JQL configurations.

Its functionality includes:

- Site-based filtering.
- Per-site ticket counts.
- Consolidated ticket information.
- Searchable ticket inventory.

This module allows additional request categories to be monitored without mixing them into the primary ticket inventory.

---

# 8. API Reference

PortalPulse exposes REST API endpoints through FastAPI.

## 8.1 GET /api/health

Returns basic application health information.

**Method:** `GET`

**Endpoint:**

```text
/api/health
```

This endpoint provides a basic indication that the application API is responding. It should not be interpreted as a full Jira or database readiness check.

## 8.2 GET /api/dashboard

Retrieves the consolidated dashboard dataset.

**Method:** `GET`

**Endpoint:**

```text
/api/dashboard
```

The response contains the processed ticket information and dashboard metrics required by the frontend.

## 8.3 GET /api/additional-dashboard

Retrieves data for the Additional Requests module.

**Method:** `GET`

**Endpoint:**

```text
/api/additional-dashboard?site=ALL
```

**Query Parameter:**

| Parameter | Description |
|---|---|
| `site` | Selects a specific configured portal or `ALL` |

## 8.4 POST /api/refresh

Triggers manual data synchronization.

**Method:** `POST`

**Endpoint:**

```text
/api/refresh
```

This endpoint initiates a synchronization process to retrieve updated Jira issue information.

---

# 9. Data Synchronization

## 9.1 Synchronization Process

PortalPulse retrieves Jira data through a centralized synchronization workflow.

The general process consists of:

1. Load configured Jira portal settings.
2. Execute primary and secondary JQL queries.
3. Retrieve Jira issues through the REST API.
4. Process paginated responses.
5. Normalize retrieved issue fields.
6. Consolidate results from configured portals.
7. Deduplicate ticket records.
8. Record query-level results and errors.
9. Save the latest snapshot into SQLite.
10. Make the synchronized data available through dashboard endpoints.

## 9.2 Synchronization Methods

PortalPulse supports two synchronization methods.

**Automatic Synchronization**

APScheduler triggers synchronization based on the configured `REFRESH_MINUTES` interval.

**Manual Synchronization**

Users can initiate synchronization through the dashboard refresh functionality.

## 9.3 Synchronization Error Handling

The synchronization process captures errors at the query level.

This allows the application to retain information about successful and unsuccessful retrieval operations across configured portals.

A synchronization attempt may produce a partial dataset when some queries fail. Therefore, the refresh timestamp should be interpreted as the latest synchronization attempt rather than confirmation that every query completed successfully.

---

# 10. Database & Data Structure

## 10.1 Database

PortalPulse uses SQLite for local snapshot persistence.

The default database location is:

```text
data/jira_cache.db
```

## 10.2 Snapshot Storage

The application stores the latest synchronization snapshot in a database record.

The snapshot contains:

- Synchronization timestamp.
- Consolidated ticket payload.
- Query-level errors.
- Query counts.

The ticket payload is stored as JSON.

## 10.3 Ticket Identification

Each normalized ticket uses a combined identifier based on its portal code and Jira issue key.

Conceptually:

```text
PORTAL_CODE:ISSUE_KEY
```

This allows tickets from different Jira portals to be distinguished, even when their Jira issue keys are identical.

## 10.4 Data Persistence Behavior

PortalPulse maintains the latest synchronized snapshot rather than a historical snapshot archive.

The dashboard loads the stored snapshot when available, allowing previously retrieved information to remain accessible between synchronization attempts.

---

# 11. Security Considerations

PortalPulse is designed primarily for local use.

The following considerations should be observed when configuring or operating the application.

## 11.1 API Token Protection

- Store Jira credentials in the local `.env` file.
- Do not commit `.env` to the Git repository.
- Avoid sharing API tokens in source code, screenshots, or logs.
- Revoke and regenerate tokens if they are exposed.

## 11.2 Local Network Exposure

The default application host is:

```text
127.0.0.1
```

This restricts the application to the local machine by default.

Do not expose the application to a public network or other users without implementing appropriate authentication and access controls.

## 11.3 Local Database Protection

The SQLite database may contain Jira ticket summaries and other operational information.

Ensure that the local database file is protected and is not unintentionally distributed.

## 11.4 External Frontend Dependencies

The frontend uses external resources, including Chart.js and Google Fonts.

Consider dependency version pinning and Subresource Integrity where applicable.

---

# 12. Troubleshooting

## 12.1 Jira Authentication Failure

**Possible causes:**

- Incorrect Atlassian email.
- Invalid or expired API token.
- Insufficient Jira permissions.

**Recommended actions:**

1. Verify `ATLASSIAN_EMAIL`.
2. Verify `ATLASSIAN_API_TOKEN`.
3. Confirm that the account can access the configured Jira sites.
4. Generate a new API token if necessary.

## 12.2 Jira Connection Failure

**Possible causes:**

- Incorrect portal URL.
- Network connectivity issues.
- Jira Cloud service unavailability.
- Request timeout.

**Recommended actions:**

1. Verify each configured Jira base URL.
2. Check internet connectivity.
3. Confirm that the Jira portal is accessible.
4. Review synchronization warnings.

## 12.3 Dashboard Displays No Tickets

**Possible causes:**

- Incorrect JQL configuration.
- No matching Jira issues.
- Authentication or permission problems.
- Failed synchronization.

**Recommended actions:**

1. Validate the configured JQL directly in Jira.
2. Confirm that the Jira account can view the matching issues.
3. Trigger a manual refresh.
4. Review query-level synchronization errors.

## 12.4 Application Fails to Start

**Possible causes:**

- Missing Python dependencies.
- Incorrect Python environment.
- Invalid environment configuration.
- Port already in use.

**Recommended actions:**

1. Activate the correct virtual environment.
2. Install dependencies from `requirements.txt`.
3. Verify the `.env` configuration.
4. Check whether the configured application port is available.

## 12.5 Dashboard Data Is Not Updated

**Possible causes:**

- Automatic synchronization has not completed.
- Jira API requests failed.
- A previous snapshot is still being displayed.

**Recommended actions:**

1. Trigger manual synchronization.
2. Check query-level warnings.
3. Verify Jira connectivity.
4. Review the latest refresh timestamp.

---

# Documentation Notes

This Wiki describes the current application structure and intended operational behavior.

The following capabilities are not part of the documented current implementation:

- User authentication and role-based access management.
- Cloud-hosted deployment.
- Historical snapshot analytics.
- Ticket creation or modification through the dashboard.
- Export functionality.

Any future implementation of these capabilities should be documented separately as part of the corresponding feature updates.
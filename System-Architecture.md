<html>
<body>
<!--StartFragment--><h1><span>System Architecture</span></h1><h2><span>1. Architecture Overview</span></h2><p><span>JiraPortalPulse uses a modular client-server architecture. A browser-based frontend communicates with a Python backend, which coordinates Jira integrations, issue processing, and local persistence.</span></p><p><span>The architecture separates the application into six logical components:</span></p><ol start="1"><li><p><span>Presentation layer</span></p></li><li><p><span>Application layer</span></p></li><li><p><span>Service layer</span></p></li><li><p><span>Integration layer</span></p></li><li><p><span>Configuration layer</span></p></li><li><p><span>Persistence layer</span></p></li></ol><p><span>This separation keeps external API communication, data processing, and user interface responsibilities independent.</span></p><h2><span>2. High-Level Architecture</span></h2><pre><code><span>flowchart TB
    USER[User]
    BROWSER[Web Browser]
    FRONTEND[Frontend&lt;br/&gt;HTML / CSS / JavaScript]
    API[FastAPI Application]
    SERVICE[Ticket Service]
    CLIENT[Jira Client]
    CONFIG[Portal and JQL Configuration]
    STORAGE[(Local Storage)]

    PORTAL_A[Jira Cloud Portal A]
    PORTAL_B[Jira Cloud Portal B]
    PORTAL_C[Jira Cloud Portal C]

    USER --&gt; BROWSER
    BROWSER &lt;--&gt; FRONTEND
    FRONTEND &lt;--&gt; API
    API &lt;--&gt; SERVICE

    SERVICE --&gt; CONFIG
    SERVICE &lt;--&gt; CLIENT

    CLIENT &lt;--&gt; PORTAL_A
    CLIENT &lt;--&gt; PORTAL_B
    CLIENT &lt;--&gt; PORTAL_C

    SERVICE &lt;--&gt; STORAGE</span></code></pre><p><span>The diagram describes the logical architecture. The exact request flow depends on the route handlers and service functions implemented in the application.</span></p><h2><span>3. Presentation Layer</span></h2><p><span>The presentation layer provides the interface users interact with through a web browser.</span></p><p><span>It uses:</span></p><ul><li><p><span>HTML for page structure.</span></p></li><li><p><span>CSS for layout and visual styling.</span></p></li><li><p><span>JavaScript for interactive behavior.</span></p></li><li><p><span>Chart.js for graphical representations.</span></p></li></ul><p><span>The frontend presents the data returned by the backend. It should not contain Jira credentials or perform privileged integration operations directly.</span></p><h2><span>4. Application Layer</span></h2><p><span>FastAPI provides the backend application interface.</span></p><p><span>The application layer receives frontend requests and delegates the relevant operations to backend services.</span></p><p><span>Its responsibilities include:</span></p><ul><li><p><span>Initializing the web application.</span></p></li><li><p><span>Defining HTTP routes.</span></p></li><li><p><span>Handling incoming requests.</span></p></li><li><p><span>Invoking service functions.</span></p></li><li><p><span>Returning responses to the frontend.</span></p></li><li><p><span>Serving static resources when configured.</span></p></li></ul><p><code><span>app.py</span></code><span> acts as the application entry point.</span></p><h2><span>5. Service Layer</span></h2><p><span>The service layer coordinates the application's core processing workflow.</span></p><p><span>The main ticket processing module is:</span></p><p><code><span>services/ticket_service.py</span></code></p><p><span>It connects portal configuration, Jira integration, issue normalization, and snapshot persistence.</span></p><p><span>This layer keeps application workflows separate from low-level HTTP communication with Jira.</span></p><h2><span>6. Integration Layer</span></h2><p><span>The integration layer communicates with external Jira Cloud environments.</span></p><p><span>The application uses:</span></p><p><code><span>connectors/jira_client.py</span></code></p><p><span>The Jira client provides an abstraction for external Jira communication. This keeps portal-specific API operations separate from the ticket processing service.</span></p><p><span>Each configured portal represents an independent integration target.</span></p><h2><span>7. Configuration Layer</span></h2><p><span>The application centralizes portal and query definitions in </span><code><span>config.py</span></code><span>.</span></p><p><span>The principal configuration objects are:</span></p><ul><li><p><code><span>PORTALS</span></code><span>: defines the configured Jira environments.</span></p></li><li><p><code><span>JQLS</span></code><span>: defines the issue retrieval queries.</span></p></li></ul><p><span>This arrangement allows the application to maintain different connection settings and query criteria for each portal.</span></p><h2><span>8. Persistence Layer</span></h2><p><span>The persistence layer manages local monitoring snapshots.</span></p><p><span>The ticket service imports two storage functions from </span><code><span>services/db.py</span></code><span>:</span></p><pre><code><span>save_snapshot()
load_snapshot()</span></code></pre><p><span>These functions provide an interface between issue processing and the underlying storage implementation.</span></p><p><span>The database engine, schema, and persistence behavior are documented separately in </span><a href="Database-&amp;-Storage"><span>Database &amp; Storage</span></a><span>.</span></p><h2><span>9. Request and Processing Flow</span></h2><p><span>The general workflow follows these stages:</span></p><pre><code><span>sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as FastAPI
    participant S as Ticket Service
    participant J as Jira Client
    participant C as Jira Cloud
    participant D as Local Storage

    U-&gt;&gt;F: Open dashboard or request data
    F-&gt;&gt;A: Send HTTP request
    A-&gt;&gt;S: Invoke service operation
    S-&gt;&gt;J: Request Jira issues
    J-&gt;&gt;C: Send Jira API request
    C--&gt;&gt;J: Return issue data
    J--&gt;&gt;S: Provide retrieved records
    S-&gt;&gt;S: Normalize issue data
    S-&gt;&gt;D: Persist snapshot when applicable
    S--&gt;&gt;A: Return processed result
    A--&gt;&gt;F: Send HTTP response
    F--&gt;&gt;U: Display information</span></code></pre><p><span>This sequence illustrates the intended logical interaction. It does not assert that every request performs a fresh Jira retrieval or writes a snapshot.</span></p><h2><span>10. Multi-Portal Design</span></h2><p><span>The current configuration identifies three portal entries:</span></p>
Identifier | Configured environment
-- | --
SITE_A | Singapore
SITE_B | Australia & New Zealand
SITE_C | Indonesia

<p><span>These identifiers are configuration labels. Each portal can have its own URL, credentials, and query definitions.</span></p><p><span>The architecture does not require all portals to use identical Jira projects, workflows, or custom fields.</span></p><h2><span>11. Architectural Characteristics</span></h2><p><strong><span>Modularity:</span></strong><span> Each component has a distinct responsibility.</span></p><p><strong><span>Configurability:</span></strong><span> Portal and query definitions remain separate from processing logic.</span></p><p><strong><span>Integration abstraction:</span></strong><span> The Jira client isolates external communication.</span></p><p><strong><span>Normalization:</span></strong><span> The service layer prepares external records for consistent application use.</span></p><p><strong><span>Local execution:</span></strong><span> The application can run on a local machine without requiring a dedicated public server.</span></p><p><strong><span>Extensibility:</span></strong><span> Developers can add integrations and processing capabilities without redesigning the entire application.</span></p><!--EndFragment-->
</body>
</html># System Architecture

## 1. Architecture Overview

JiraPortalPulse uses a modular client-server architecture. A browser-based frontend communicates with a Python backend, which coordinates Jira integrations, issue processing, and local persistence.

The architecture separates the application into six logical components:

1. Presentation layer
2. Application layer
3. Service layer
4. Integration layer
5. Configuration layer
6. Persistence layer

This separation keeps external API communication, data processing, and user interface responsibilities independent.

## 2. High-Level Architecture

```mermaid
flowchart TB
    USER[User]
    BROWSER[Web Browser]
    FRONTEND[Frontend<br/>HTML / CSS / JavaScript]
    API[FastAPI Application]
    SERVICE[Ticket Service]
    CLIENT[Jira Client]
    CONFIG[Portal and JQL Configuration]
    STORAGE[(Local Storage)]

    PORTAL_A[Jira Cloud Portal A]
    PORTAL_B[Jira Cloud Portal B]
    PORTAL_C[Jira Cloud Portal C]

    USER --> BROWSER
    BROWSER <--> FRONTEND
    FRONTEND <--> API
    API <--> SERVICE

    SERVICE --> CONFIG
    SERVICE <--> CLIENT

    CLIENT <--> PORTAL_A
    CLIENT <--> PORTAL_B
    CLIENT <--> PORTAL_C

    SERVICE <--> STORAGE
```

The diagram describes the logical architecture. The exact request flow depends on the route handlers and service functions implemented in the application.

## 3. Presentation Layer

The presentation layer provides the interface users interact with through a web browser.

It uses:

- HTML for page structure.
- CSS for layout and visual styling.
- JavaScript for interactive behavior.
- Chart.js for graphical representations.

The frontend presents the data returned by the backend. It should not contain Jira credentials or perform privileged integration operations directly.

## 4. Application Layer

FastAPI provides the backend application interface.

The application layer receives frontend requests and delegates the relevant operations to backend services.

Its responsibilities include:

- Initializing the web application.
- Defining HTTP routes.
- Handling incoming requests.
- Invoking service functions.
- Returning responses to the frontend.
- Serving static resources when configured.

`app.py` acts as the application entry point.

## 5. Service Layer

The service layer coordinates the application's core processing workflow.

The main ticket processing module is:

`services/ticket_service.py`

It connects portal configuration, Jira integration, issue normalization, and snapshot persistence.

This layer keeps application workflows separate from low-level HTTP communication with Jira.

## 6. Integration Layer

The integration layer communicates with external Jira Cloud environments.

The application uses:

`connectors/jira_client.py`

The Jira client provides an abstraction for external Jira communication. This keeps portal-specific API operations separate from the ticket processing service.

Each configured portal represents an independent integration target.

## 7. Configuration Layer

The application centralizes portal and query definitions in `config.py`.

The principal configuration objects are:

- `PORTALS`: defines the configured Jira environments.
- `JQLS`: defines the issue retrieval queries.

This arrangement allows the application to maintain different connection settings and query criteria for each portal.

## 8. Persistence Layer

The persistence layer manages local monitoring snapshots.

The ticket service imports two storage functions from `services/db.py`:

```python
save_snapshot()
load_snapshot()
```

These functions provide an interface between issue processing and the underlying storage implementation.

The database engine, schema, and persistence behavior are documented separately in [[Database & Storage](https://github.com/dwndnt/JiraPortalPulse/wiki/Database-&-Storage)](Database-&-Storage).

## 9. Request and Processing Flow

The general workflow follows these stages:

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as FastAPI
    participant S as Ticket Service
    participant J as Jira Client
    participant C as Jira Cloud
    participant D as Local Storage

    U->>F: Open dashboard or request data
    F->>A: Send HTTP request
    A->>S: Invoke service operation
    S->>J: Request Jira issues
    J->>C: Send Jira API request
    C-->>J: Return issue data
    J-->>S: Provide retrieved records
    S->>S: Normalize issue data
    S->>D: Persist snapshot when applicable
    S-->>A: Return processed result
    A-->>F: Send HTTP response
    F-->>U: Display information
```

This sequence illustrates the intended logical interaction. It does not assert that every request performs a fresh Jira retrieval or writes a snapshot.

## 10. Multi-Portal Design

The current configuration identifies three portal entries:

| Identifier | Configured environment |
|---|---|
| SITE_A | Singapore |
| SITE_B | Australia & New Zealand |
| SITE_C | Indonesia |

These identifiers are configuration labels. Each portal can have its own URL, credentials, and query definitions.

The architecture does not require all portals to use identical Jira projects, workflows, or custom fields.

## 11. Architectural Characteristics

**Modularity:** Each component has a distinct responsibility.

**Configurability:** Portal and query definitions remain separate from processing logic.

**Integration abstraction:** The Jira client isolates external communication.

**Normalization:** The service layer prepares external records for consistent application use.

**Local execution:** The application can run on a local machine without requiring a dedicated public server.

**Extensibility:** Developers can add integrations and processing capabilities without redesigning the entire application.
# 3. Features & Functionalities

PortalPulse provides a sophisticated, high-performance workspace divided into two primary analytical modules, backed by robust client-side interactivity and automated state synchronization.

---

## 3.1 Overview & Metrics Dashboard (main-dashboard)

The primary operational dashboard (overview) acts as a centralized command center, aggregating multi-portal indicators into instant visual insights.

### A. Executive Summary Metric Cards
* **Total Unique Tickets (#total):** Calculates the total number of distinct issues aggregated across all configured Jira regions, handling cross-query ID deduplication.
* **Open / Active Tickets (#open):** Dynamically filters cached issues, omitting any ticket whose status_category evaluates to 'Done', providing an immediate view of active operational workload.
* **Regional Volume Indicators (SITE_A, SITE_B, SITE_C):** Dedicated metric cards displaying exact issue counts matched per regional portal configuration.

### B. Analytical Chart.js Visualizations
* **Ticket Distribution Bar Chart (portalChart):**
  * *Implementation:* Built as a responsive bar chart mapping issue counts per site (Site A, Site B, Site C).
  * *Design:* Features custom rounded bar radiuses (orderRadius: 7), dark-mode optimized axis grids, and brand-aligned color palettes (#6098ff, #a78bfa, #40c99a).
* **Status Distribution Stacked Bar Chart (statusChart):**
  * *Implementation:* Dynamically computes unique workflow statuses across all retrieved tickets and groups them into a multi-series stacked bar chart per site.
  * *Interactivity:* Supports hover tooltips with cross-series indexing (mode: 'index', intersect: false) and a bottom legend breakdown.
* **Assignee Distribution Doughnut Charts (ssigneeSiteAChart, ssigneeSiteBChart, ssigneeSiteCChart):**
  * *Implementation:* Computes top workload distribution per portal. Displays top 4 individual assignees, aggregating remaining assignees into an optimized 'Others' category.
  * *Tooltip Precision:* Custom Chart.js callbacks compute exact percentage shares dynamically: (Assignee Tickets / Total Site Tickets) * 100, rendered inside interactive hover tooltips.

### C. Advanced Ticket Inventory Table & Filtering Engine
* **High-Density Data Grid:** Renders up to 1,000 normalized tickets with dedicated columns for issue key, portal badge, summary, status badge, assignee, priority, due date, and last updated timestamp.
* **Multi-Criteria Client-Side Filtering (enderTickets):**
  * *Site Filter:* Instant isolation by SITE_A, SITE_B, or SITE_C.
  * *Status Filter:* Automatically populated dynamically from available unique status values in the active dataset.
  * *Live Text Search:* Multi-field substring search evaluating issue keys, summaries, assignees, reporters, and portal tags simultaneously without page reloads.
* **Direct Jira Navigation:** Issue keys act as secure outbound hyperlinks (	arget="_blank" rel="noopener") routing directly to the corresponding issue view on the remote Jira cloud instance ({portal_url}/browse/{key}).

---

## 3.2 Additional Requests Workspace (dditional-dashboard)

Designed for monitoring specialized JQL query streams (e.g., secondary support queues, escalation backlogs, or auxiliary project requests defined via secondary_jql in config.py).

### A. Dedicated Analytical Grid
* **Total Additional Requests (#additional-total-count):** Global counter aggregating secondary request volume.
* **Granular Site Counters:** Individual metrics for Site A, Site B, and Site C secondary streams.

### B. Interactive Site Toggle Bar
* Instantaneous client-side filtering via dedicated site buttons (ALL, SITE_A, SITE_B, SITE_C) powered by backend endpoint parameters (/api/additional-dashboard?site={SITE}).

---
*Maintained by **Dewan Dinata — System Analyst***

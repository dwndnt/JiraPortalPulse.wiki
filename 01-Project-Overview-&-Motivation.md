---
# 1. Project Overview & Motivation

Modern engineering workflows and enterprise environments frequently rely on distributed Atlassian Jira instances across multiple regional sites or business domains (SITE_A, SITE_B, SITE_C). Managing these disparate portals introduces severe friction for system analysts and technical leads.

## 1.1 The Operational Challenge
* **Fragmented Visibility:** Engineers are forced to maintain active browser sessions across multiple separate Jira cloud domains, leading to constant context switching.
* **Performance Bottlenecks:** Native Jira web dashboards struggle with responsiveness when tasked with heavy multi-project aggregations or complex cross-project filtering.
* **Lack of Unified Local Control:** Technical staff require a self-hosted, lightweight dashboard that caches data locally, operates instantaneously, and decouples monitoring from slow cloud UI renders.

## 1.2 Core Objectives & Business Value
* **Centralized Aggregation:** Seamlessly pull, normalize, and unify tickets from multiple Jira portals into a single high-performance pane of glass.
* **Instantaneous Responsiveness:** Utilize a robust local SQLite caching engine (data/jira_cache.db) to serve UI requests instantly without repeated remote API round-trips.
* **Complete Data Sovereignty:** Guarantee that all credentials, cached tokens, and ticket snapshots remain strictly on the local machine.

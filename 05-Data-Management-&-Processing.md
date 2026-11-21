# 5. Data Management & Processing

## 5.1 JQL Query Construction
Queries are mapped dynamically in [config.py](./config.py) for each configured region (SITE_A, SITE_B, SITE_C), supporting primary ticket streams and secondary request streams.

## 5.2 Pagination & Retrieval Pipeline
The JiraClient executes POST requests against /rest/api/3/search/jql. When result sets exceed standard limits, the client automatically captures the 
extPageToken and iterates until all matching issues are retrieved.

## 5.3 Normalization & Snapshot Persistence
Raw Atlassian JSON payloads contain nested, redundant structures. The normalization engine (	icket_service.py) extracts essential attributes into a flattened dictionary format:
* Identity: id, portal, portal_name, key, url
* Descriptive: summary, status, status_category, priority, issue_type, project
* Personnel: ssignee, ssignee_account_id, eporter
* Temporal & Resolution: created, updated, due_date, esolution

Normalized records are serialized into JSON and committed atomically to the SQLite snapshot table.

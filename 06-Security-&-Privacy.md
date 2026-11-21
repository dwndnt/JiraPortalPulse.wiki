# 6. Security & Privacy

## 6.1 Credential Isolation & Protection
* Atlassian credentials (ATLASSIAN_EMAIL and ATLASSIAN_API_TOKEN) are loaded securely via python-dotenv from a local .env file.
* Credentials are strictly confined to backend execution; they are never exposed to client browsers or bundled into static frontend assets.

## 6.2 Local Sovereignty & Deployment Model
* PortalPulse operates entirely as a local service (127.0.0.1), eliminating reliance on external SaaS analytics platforms or third-party telemetry.
* All cached operational data resides locally in data/jira_cache.db.

<html>
<body>
<!--StartFragment--><h1><span>Features &amp; Functionalities</span></h1><h2><span>1. Overview</span></h2><p><span>JiraPortalPulse provides a centralized interface for reviewing selected Jira issues from multiple Jira Cloud portals.</span></p><p><span>This page describes the application from a functional perspective. Source code responsibilities and implementation details are covered in </span><a href="Technical-Documentation"><span>Technical Documentation</span></a><span>.</span></p><h2><span>2. Multi-Portal Monitoring</span></h2><p><span>The application supports multiple configured Jira Cloud portals.</span></p><p><span>Users can work with issue information from different environments through one application instead of navigating between each Jira site independently.</span></p><p><span>The current configuration defines three portal entries:</span></p><ul><li><p><span>SITE_A</span></p></li><li><p><span>SITE_B</span></p></li><li><p><span>SITE_C</span></p></li></ul><p><span>Each entry can use its own connection and query configuration.</span></p><h2><span>3. Configurable Issue Retrieval</span></h2><p><span>JiraPortalPulse uses JQL to identify the issues it retrieves.</span></p><p><span>The configuration supports separate query definitions for each portal.</span></p><p><span>This allows the application to retrieve different issue categories without hardcoding all query criteria into the processing workflow.</span></p><h2><span>4. Overview &amp; Metrics</span></h2><p><span>The Overview &amp; Metrics section presents a consolidated summary of the retrieved issue information.</span></p><p><span>Depending on the configured data and implemented calculations, the dashboard can display information such as:</span></p><ul><li><p><span>Total retrieved issues.</span></p></li><li><p><span>Issue status distribution.</span></p></li><li><p><span>Portal-level distribution.</span></p></li><li><p><span>Assignment distribution.</span></p></li><li><p><span>Issue category summaries.</span></p></li></ul><p><span>The displayed values depend on the data available to the application.</span></p><h2><span>5. Additional Requests</span></h2><p><span>The Additional Requests section provides a separate view for issues retrieved through additional query definitions.</span></p><p><span>This allows users to distinguish supplementary issue categories from the main monitoring inventory.</span></p><p><span>The categories and their criteria depend on the current JQL configuration.</span></p><h2><span>6. Consolidated Issue Inventory</span></h2><p><span>The application brings retrieved issue records into a unified inventory.</span></p><p><span>The inventory provides a central place to review relevant issue attributes, such as:</span></p><ul><li><p><span>Issue key.</span></p></li><li><p><span>Summary.</span></p></li><li><p><span>Source portal.</span></p></li><li><p><span>Current status.</span></p></li><li><p><span>Assignee.</span></p></li><li><p><span>Reporter.</span></p></li><li><p><span>Priority.</span></p></li></ul><p><span>The availability of individual attributes depends on the Jira response and the normalization implementation.</span></p><h2><span>7. Search and Filtering</span></h2><p><span>The interface provides search and filtering capabilities to help users locate relevant records.</span></p><p><span>These controls reduce the need to repeat similar searches across separate Jira environments.</span></p><p><span>The available search fields and filter criteria depend on the current frontend implementation.</span></p><h2><span>8. Dashboard Visualizations</span></h2><p><span>JiraPortalPulse uses Chart.js to render graphical representations of issue information.</span></p><p><span>Charts help users understand distributions and summarized values without reviewing every issue record individually.</span></p><p><span>The frontend determines how normalized data maps to each visualization.</span></p><h2><span>9. Local Snapshot Support</span></h2><p><span>The application includes a local snapshot persistence interface.</span></p><p><span>It provides </span><code><span>save_snapshot()</span></code><span> and </span><code><span>load_snapshot()</span></code><span> functions through the persistence module.</span></p><p><span>Snapshots provide a mechanism for retaining and retrieving locally stored monitoring data. Their exact lifecycle and retention behavior depend on the storage implementation.</span></p><h2><span>10. Browser-Based Access</span></h2><p><span>Users access the application through a web browser while the backend runs locally.</span></p><p><span>This deployment model avoids requiring a separate desktop client.</span></p><p><span>The application remains dependent on the host machine and its network connection for normal operation.</span></p><h2><span>11. Functional Boundaries</span></h2><p><span>JiraPortalPulse focuses on issue retrieval and monitoring.</span></p><p><span>It does not replace Jira's native issue management interface.</span></p><p><span>Do not assume that the application supports creating, updating, deleting, assigning, commenting on, or transitioning Jira issues unless the corresponding write operations exist in the source code.</span></p><h2><span>12. Feature Dependencies</span></h2>
Feature | Main dependency
-- | --
Portal monitoring | Portal configuration and Jira connectivity
Issue retrieval | JQL and Jira API permissions
Consolidated inventory | Issue normalization
Dashboard summaries | Retrieved and processed records
Search and filtering | Frontend implementation
Visualizations | Chart.js and available data
Snapshot support | Local persistence module

<p></p><!--EndFragment-->
</body>
</html># Features & Functionalities

## 1. Overview

JiraPortalPulse provides a centralized interface for reviewing selected Jira issues from multiple Jira Cloud portals.

This page describes the application from a functional perspective. Source code responsibilities and implementation details are covered in [[Technical Documentation](https://github.com/dwndnt/JiraPortalPulse/wiki/Technical-Documentation)](Technical-Documentation).

## 2. Multi-Portal Monitoring

The application supports multiple configured Jira Cloud portals.

Users can work with issue information from different environments through one application instead of navigating between each Jira site independently.

The current configuration defines three portal entries:

- SITE_A
- SITE_B
- SITE_C

Each entry can use its own connection and query configuration.

## 3. Configurable Issue Retrieval

JiraPortalPulse uses JQL to identify the issues it retrieves.

The configuration supports separate query definitions for each portal.

This allows the application to retrieve different issue categories without hardcoding all query criteria into the processing workflow.

## 4. Overview & Metrics

The Overview & Metrics section presents a consolidated summary of the retrieved issue information.

Depending on the configured data and implemented calculations, the dashboard can display information such as:

- Total retrieved issues.
- Issue status distribution.
- Portal-level distribution.
- Assignment distribution.
- Issue category summaries.

The displayed values depend on the data available to the application.

## 5. Additional Requests

The Additional Requests section provides a separate view for issues retrieved through additional query definitions.

This allows users to distinguish supplementary issue categories from the main monitoring inventory.

The categories and their criteria depend on the current JQL configuration.

## 6. Consolidated Issue Inventory

The application brings retrieved issue records into a unified inventory.

The inventory provides a central place to review relevant issue attributes, such as:

- Issue key.
- Summary.
- Source portal.
- Current status.
- Assignee.
- Reporter.
- Priority.

The availability of individual attributes depends on the Jira response and the normalization implementation.

## 7. Search and Filtering

The interface provides search and filtering capabilities to help users locate relevant records.

These controls reduce the need to repeat similar searches across separate Jira environments.

The available search fields and filter criteria depend on the current frontend implementation.

## 8. Dashboard Visualizations

JiraPortalPulse uses Chart.js to render graphical representations of issue information.

Charts help users understand distributions and summarized values without reviewing every issue record individually.

The frontend determines how normalized data maps to each visualization.

## 9. Local Snapshot Support

The application includes a local snapshot persistence interface.

It provides `save_snapshot()` and `load_snapshot()` functions through the persistence module.

Snapshots provide a mechanism for retaining and retrieving locally stored monitoring data. Their exact lifecycle and retention behavior depend on the storage implementation.

## 10. Browser-Based Access

Users access the application through a web browser while the backend runs locally.

This deployment model avoids requiring a separate desktop client.

The application remains dependent on the host machine and its network connection for normal operation.

## 11. Functional Boundaries

JiraPortalPulse focuses on issue retrieval and monitoring.

It does not replace Jira's native issue management interface.

Do not assume that the application supports creating, updating, deleting, assigning, commenting on, or transitioning Jira issues unless the corresponding write operations exist in the source code.

## 12. Feature Dependencies

| Feature | Main dependency |
|---|---|
| Portal monitoring | Portal configuration and Jira connectivity |
| Issue retrieval | JQL and Jira API permissions |
| Consolidated inventory | Issue normalization |
| Dashboard summaries | Retrieved and processed records |
| Search and filtering | Frontend implementation |
| Visualizations | Chart.js and available data |
| Snapshot support | Local persistence module |
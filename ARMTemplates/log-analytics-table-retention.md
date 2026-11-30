# Log Analytics Table Retention

Sets the retention of individual tables in an existing Log Analytics workspace, overriding the workspace-wide retention for just those tables. Every other table keeps the workspace default.

Interactive and total retention are set to the same value, so the data stays queryable with normal KQL for the whole period and nothing moves to the archive tier.

Deploy it as a linked template after the workspace itself (`log-analytics-workspace.json`), with a `dependsOn` on that deployment.

## Parameters

workspaceName: (required) string

Name of an existing Log Analytics workspace in the same resource group as the deployment.

tableNames: (required) array

The tables to set, e.g. `["AppEvents", "AppMetrics"]`. App Insights tables in a workspace-based resource use the `App` prefix.

retentionInDays: (required) int

Retention for each table, 4 to 730 days.

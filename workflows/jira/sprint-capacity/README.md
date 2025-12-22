# Jira Sprint Capacity Overview (Per Assignee)

This workflow creates a real-time Jira sprint capacity report, grouped by assignee, showing aggregated workload metrics for the current sprint.

## Prerequisites

- Jira Software with Rich Filters plugin installed
- Permission to create filters and dashboards
- Access to the target project

## Setup Components

This workflow uses:

1. Jira saved filters
2. Rich Filters
3. Rich Filter Statistics dashboard gadget

## Documentation

- [JQL Queries](jql.md) - JQL filter examples for different teams
- [Dashboard Setup](dashboard-setup.md) - Step-by-step dashboard configuration

## Output

Once configured, the report automatically updates as sprint data changes and displays:

- Total Story Points per assignee
- Total Original Estimate per assignee
- Total Remaining Estimate per assignee

## Use Cases

- Sprint planning & tracking
- Capacity management
- Delivery transparency

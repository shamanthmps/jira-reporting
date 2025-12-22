# JQL Queries for Sprint Capacity

This document contains JQL (Jira Query Language) examples for filtering sprint capacity data.

## Current Sprint Filter

### Basic JQL Structure

To filter issues in the current/open sprint:

```jql
project = <PROJECT_KEY>
AND component = <COMPONENT_NAME>
AND Sprint in openSprints()
```

### Example 1: IAM Avengers Team

```jql
project = CALMSERVICES
AND component = IAMAvengers
AND Sprint in openSprints()
```

### Example 2: IAM Vikings Team

```jql
project = CALMSERVICES
AND component = IAMVikings
AND Sprint in openSprints()
```

## Filter Naming Convention

Use clear, descriptive names for your saved filters:

- `IAM Avengers – Current Sprint`
- `IAM Vikings – Current Sprint`
- `<Team Name> – Current Sprint`

## Tips

- The `openSprints()` function automatically points to the active sprint
- No need to update sprint names - the filter is dynamic
- Adjust the `component` field based on your team structure
- You can replace `component` with other criteria like `team`, `label`, or custom fields

# Jira Sprint Capacity Overview (Per Assignee)

This document describes how to build a **real-time Jira sprint capacity report**, grouped by **assignee**, showing aggregated workload metrics for the **current sprint**.

The setup uses:

* Jira saved filters
* Rich Filters
* Rich Filter Statistics dashboard gadget

Once configured, the report **automatically updates** as sprint data changes.

---

## Objective

Create a single dashboard view that shows, **per colleague**, for the **current sprint**:

* Total Story Points
* Total Original Estimate
* Total Remaining Estimate

This view is intended for:

* Sprint planning & tracking
* Capacity management
* Delivery transparency

---

## Step 1: Create a Jira Filter (Current Sprint)

### 1.1 Open Advanced Search

* Go to **Issues → Search for issues**
* Switch to **Advanced (JQL)**

### 1.2 Use JQL

Example for a team (adjust component as needed):

```jql
project = CALMSERVICES
AND component = IAMAvengers
AND Sprint in openSprints()
```

For another team:

```jql
project = CALMSERVICES
AND component = IAMVikings
AND Sprint in openSprints()
```

### 1.3 Save the Filter

* Click **Save as**
* Use a clear naming convention:

```
IAM Avengers – Current Sprint
IAM Vikings – Current Sprint
```

✅ This filter always points to the active sprint.

---

## Step 2: Create a Rich Filter

### 2.1 Navigate to Rich Filters

* Go to **Issues → Rich Filters**
* Click **Create Rich Filter**

### 2.2 Configure

* **Name**

  ```
  IAM Avengers – Sprint Load
  ```
* **Base filter**

  * Select the saved filter from Step 1
* Save the Rich Filter

Repeat per team if needed.

---

## Step 3: Add the Dashboard Gadget

### 3.1 Open Dashboard

* Navigate to your target dashboard (e.g. *IAM Overview*)
* Click **Add gadget**

### 3.2 Select Gadget Type

Choose:

```
Rich Filter Statistics
```

⚠️ Do not use:

* Filter Statistics
* Two Dimensional Filter Statistics

Only **Rich Filter Statistics** supports summed fields.

---

## Step 4: Configure the Gadget

### 4.1 General Settings

* **Title**

  ```
  IAM Avengers – Sprint Capacity Overview
  ```
* **Rich filter**

  * Select the Rich Filter created earlier
* **Statistic type**

  ```
  Assignee
  ```
* **Show totals**

  * Enabled
* **Sort by**

  ```
  Natural
  ```

---

## Step 5: Add Metrics (Sum)

In the **Values** section:

Add the following fields using **Sum** calculation:

| Field              | Calculation |
| ------------------ | ----------- |
| Story Points       | Sum         |
| Original Estimate  | Sum         |
| Remaining Estimate | Sum         |

You should see:

* Σ Story Points
* Σ Original Estimate
* Σ Remaining Estimate

Save the gadget.

---

## Final Result

The dashboard displays a table grouped by **assignee**, showing aggregated sprint load per person.

Example:

| Assignee    | Σ Story Points | Σ Original Estimate | Σ Remaining Estimate |
| ----------- | -------------- | ------------------- | -------------------- |
| Developer A | 12             | 40h                 | 22h                  |
| Developer B | 8              | 32h                 | 16h                  |
| **Total**   | 27             | 311.5h              | 253.5h               |

---

## Key Benefits

* No sprint name updates required
* Real-time visibility
* One-click access via dashboard URL
* Scales across teams

---

## Reuse Pattern

To replicate for another team:

1. Clone the Jira filter
2. Change team-specific criteria (e.g. component)
3. Create a new Rich Filter
4. Reuse the same gadget configuration

---

## Notes

* Time Spent can be added as an additional **Sum** value if needed
* Permissions depend on filter visibility and dashboard access
* Best suited for Scrum/Kanban teams using Jira Software

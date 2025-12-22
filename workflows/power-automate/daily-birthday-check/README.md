# Daily Birthday Check – Power Automate Workflow

## 1. Purpose of the Workflow

The **Daily Birthday Check** workflow automatically checks employee birthday data every day and posts a birthday wish in Microsoft Teams when a match is found.

- Eliminate manual tracking of birthdays
- Ensure no birthdays are missed
- Create a positive, human-first team culture through automation

---

## 2. High-Level Flow Overview

**Trigger → Fetch Data → Loop → Condition → Notify**

1. Runs daily using a Recurrence trigger
2. Fetches employee data from SharePoint
3. Iterates through each record
4. Checks if today matches the birthday
5. Posts a Teams message when condition is true

---

## 3. Prerequisites

### 3.1 SharePoint List

Create a SharePoint list to store birthday data.

**Recommended List Name:** `TeamBirthdays`

**Columns:**

- `Name` – Single line of text
- `Birthday` – Date (Date only, no time)
- `TeamsUserId` (optional) – Single line of text (for @mentions)

> **Tip:** Ensure all birthdays are entered in a consistent date format.

---

## 4. Step-by-Step Workflow Creation

### Step 1: Create a New Flow

1. Go to **Power Automate**
2. Click **Create → Scheduled cloud flow**
3. Name the flow: `Daily Birthday Check`
4. Set recurrence:
   - Frequency: **Day**
   - Interval: **1**
   - Time Zone: Your region (e.g., IST)
   - Start Time: Morning hours (recommended)

---

### Step 2: Add Recurrence Trigger

This is the trigger that runs the flow daily.

**Configuration:**

- Frequency: Day
- Interval: 1

No additional conditions required here.

---

### Step 3: Get Items (SharePoint)

Add action: **SharePoint → Get items**

**Configuration:**

- Site Address: Your Team or Project Site
- List Name: `TeamBirthdays`

> **Optional optimization:** Use **Filter Query** if your list is very large.

---

### Step 4: Apply to Each

Power Automate automatically adds **Apply to each** when dynamic content is used.

This loop processes **each person's birthday record** individually.

**Input:**

- `value` from **Get items**

---

### Step 5: Condition – Birthday Match

Add a **Condition** inside `Apply to each`.

**Logic:** Check if today's date matches the birthday (day and month).

**Recommended Expression (advanced mode):**

```
formatDateTime(items('Apply_to_each')?['Birthday'], 'MM-dd')
```

**equals**

```
formatDateTime(utcNow(), 'MM-dd')
```

This ensures the flow works every year without needing to update data.

---

### Step 6: True Branch – Post Message in Teams

Inside the **True** branch, add action: **Microsoft Teams → Post message in a chat or channel**

**Configuration:**

- Post as: Flow bot
- Post in: Channel
- Team: Your Team Name
- Channel: General (or any target channel)

**Sample Message:**

```
🎉 Happy Birthday @{{Name}}! 🎂
Wishing you a year filled with success, health, and happiness 🌟
```

> **Optional:** Use `TeamsUserId` column for @mentions.

---

### Step 7: False Branch

No action required.

Leave it empty to avoid unnecessary noise.

---

## 5. Testing the Workflow

1. Update a record with today's date as birthday
2. Click **Test → Manually**
3. Verify Teams message is posted
4. Check run history for errors

---

## 6. Error Handling & Best Practices

- Ensure Birthday column is **Date only**
- Avoid time-based comparisons
- Keep messages lightweight
- Test with multiple users
- Limit permissions to required scopes only

**Recommended Enhancements:**

- Add email fallback notification
- Add logging list for audit
- Add role-based filtering (team-wise wishes)

---

## 7. Why This Design Works

This workflow demonstrates a key principle of automation maturity:

> Automate the routine so humans can focus on what truly matters—connection and impact.

Simple flows, when aligned to purpose, create disproportionate value.

---

## 8. Reuse Checklist

- Create SharePoint list
- Confirm Teams permissions
- Validate time zone
- Test with sample data

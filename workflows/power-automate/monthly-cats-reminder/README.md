# Monthly Reminder | Update CATS Recording

## 1. Purpose

This Power Automate flow sends an automatic monthly email reminder to a Distribution List (DL) to update the CATS recording.

The flow runs **every 25th of the month at 10:00 AM IST** without any manual intervention.

---

## 2. Flow Overview

| **Property** | **Value** |
|---|---|
| Flow Name | Monthly Reminder \| Update CATS Recording |
| Flow Type | Scheduled cloud flow |
| Trigger | Time-based (Monthly recurrence) |
| Action | Send an email using Office 365 Outlook |

---

## 3. Trigger Configuration (Recurrence)

| **Field** | **Value** |
|---|---|
| Frequency | Month |
| Interval | 1 |
| Day of month | 25 |
| Start time | 10:00 AM |
| Time zone | UTC +05:30 (Chennai, Kolkata, Mumbai, New Delhi) |

⚠️ **Important:**
- Start time must be entered in **ISO format** (example): `2025-01-25T10:00:00`
- Incorrect formats (like `10` or `10:00`) may cause save errors.

---

## 4. Email Action Configuration

**Connector:** Office 365 Outlook  
**Action:** Send an email (V2)

### Mandatory Fields

| **Field** | **Value** |
|---|---|
| To | Distribution List email<br>(example: cats-recording-dl@company.com) |
| Subject | Reminder: Update CATS Recording |
| Body | Hello Team,<br><br>This is a reminder to update the CATS recording for this month.<br><br>Thank you. |

- No CC, BCC, or formatting required.

---

## 5. Ownership & Handover Process

### Option 1: Transfer Ownership

**Steps:**
1. Go to **My flows**
2. Open the flow
3. Click **More options (⋯)** → **Share**
4. Add new owner's email
5. Set permission to **Owner**

**What new owner needs to do:**
1. Open the flow once
2. Open **Send an email (V2)**
3. Re-save the Outlook connection (selects new owner's mailbox)
4. Click **Save**
5. Emails will now be sent from **New Owner's identity**.

---

### Option 2: Use a Shared Mailbox (Best practice)

If a shared mailbox exists (example: cats-reminder@company.com):

1. Grant **Send As** permission to the mailbox
2. In **Send an email (V2)**:
   - Use **From (Send as)** → shared mailbox email
3. This removes dependency on individuals.

---

## 6. What NOT to Change

❌ Do **NOT** modify the **Recurrence trigger**  
❌ Do **NOT** change **Start time / Time zone**  
❌ Do **NOT** delete the trigger

✅ Only the email connection or content should be updated if needed.

---

## 7. Known Issues & Fixes

| **Issue** | **Cause** | **Fix** |
|---|---|---|
| Save fails with error 400 (Bad Request) | Invalid start time format or broken Outlook connection | 1. Ensure start time is in ISO format<br>2. Re-open or re-add **Send an email (V2)** action<br>3. Re-save the flow |

---

## 8. Testing

1. Use **Test → Manually**
2. Verify email delivery to DL
3. Once verified, no further action is needed

---

## 9. Maintenance

- No regular maintenance required
- Update DL email or message text only if process changes
- Review annually or during ownership change

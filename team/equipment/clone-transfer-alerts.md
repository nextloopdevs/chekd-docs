---
title: Clone, transfer and alerts
description: Copy equipment, hand equipment over to another CHEKD organisation, and get alerted when an inspection is missed.
---

# Clone, transfer and alerts

> New to equipment? Start with **[Equipment](/team/equipment/equipment)**.

## Cloning equipment

Cloning makes a copy of a piece of equipment, which is quicker than typing in similar equipment from
scratch.

1. In the **Action** column (or on the equipment's page), click **Clone**.
2. The **Clone Equipment** form opens with the original's details filled in. Change the
   **Equipment Name**, **Location**, **Category**, **Asset Code** and anything else that differs.
3. Click **Clone**.

The copy includes the details, files and links. It gets its own new QR code. It does **not** copy the
original's inspections, faults or scheduled actions.

---

## Transferring equipment to another organisation

If you sell or hand over equipment to another business that uses CHEKD, you can transfer it to their
account together with its history.

1. Ask the other organisation for their **account ID**. They can find it in
   **System › Account › Account ID**.
2. In the **Action** column (or on the equipment's page), choose **Transfer Equipment**.
3. Enter their ID in **Target Customer ID**.
4. Click **Transfer Equipment**.

| What happens | |
|---|---|
| Moves with the equipment | Its details, files, links, inspection history, faults and advisories (no longer assigned to anyone) |
| Removed | Its scheduled actions, its inspection alerts, and its link to your inspection form |
| Where it lands | In the other organisation's account, at a location called "Default Location" and in a category called "Default Category" (created if needed). They can then move it |
| Notification | The other organisation's account owner is emailed |

The equipment disappears from your account. A transfer cannot be undone by you; the other
organisation would have to transfer it back.

---

## Inspection alerts (submission monitoring)

Inspection alerts email chosen people when a piece of equipment has not been inspected by a set time
on the days you choose — for example, a forklift that must be checked before 9am every weekday.

1. In the **Action** column, choose **Submission Monitoring** (or **Edit Alerts** on the equipment's
   page).
2. Set **Status** to **Enabled**.
3. Tick the **Active Days**.
4. Set the **Deadline Time**.
5. Choose the **Notification Recipients**.
6. Click **Save Changes**.

CHEKD checks every hour. If no inspection has been submitted for the equipment by the deadline on an
active day, the recipients are emailed. The **Monitoring** column shows whether alerts are enabled.

Set **Status** to **Disabled** to stop the alerts.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Equipment**.

| Action | Permission needed |
|---|---|
| Clone equipment | **Create** |
| Transfer equipment | **Edit** |
| Set inspection alerts | **Edit** |

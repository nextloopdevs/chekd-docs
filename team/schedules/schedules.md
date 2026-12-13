---
title: Schedules
description: Plan services, maintenance, repairs and other work on your equipment, with email reminders.
---

# Schedules

A schedule is a piece of planned work on a piece of equipment — a service, a repair, a calibration, an
annual inspection. Give it a date and a person, and CHEKD emails them a reminder before it is due.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**Modules › Schedules**. A piece of equipment's scheduled actions are also on its page, where you can
add one with **Schedule Action**. See **[Equipment](/team/equipment/equipment#scheduling-work)**.

---

## The schedules list

| Column | Description |
|---|---|
| **Date** | When the work is due |
| **Equipment** / **Asset Code** | The equipment |
| **Type** | The kind of work |
| **Location** | Where the equipment is |
| **Assigned To** | Who is doing it |
| **Reminder** | How many days before the date the reminder is sent |
| **Status** | **Pending** or **Completed** |
| **Action** | Everything you can do (see below) |

### Searching and filtering

Use **Search**, or click **Filter** to narrow the list by **Location**, **Equipment**, **Status**,
**Type**, **Assigned To**, **Created By**, **Schedule Date Range** and **Created Date Range**.

**Quick Filters** show the work that needs attention: **Overdue Schedules**, **Due Today** and
**Due This Week**.

---

## Adding a schedule

1. Click **Add New Schedule**.
2. Fill in the form and click **Save**.

| Field | Required | Description |
|---|---|---|
| **Equipment** | Yes | The equipment the work is for |
| **Type** | Yes | **Service**, **Repairs**, **Maintenance**, **Planned Preventive Maintenance (PPM)**, **Reactive Maintenance**, **Compliance & Inspection**, **Calibration**, **Installation & Commissioning**, **Shutdown / Turnaround**, **Condition-Based Maintenance** or **Ad-Hoc Task** |
| **Date** | Yes | When the work is due |
| **Reminder** | No | How many **Days Before** the date to email a reminder |
| **Assigned To** | No | The team member doing the work. They receive the reminder |
| **Notes** | No | Any details |

### Reminders

On the reminder day, CHEKD emails the assigned team member. A reminder is sent once. No reminder is sent
if nobody is assigned, if no reminder days are set, or while the equipment's location is archived.

---

## Working on a schedule

| Action | What it does |
|---|---|
| **Schedule Details** | See everything about the schedule, including notes and attachments |
| **Edit** | Change the details and click **Update** |
| **Attachments** | Add files, such as a service certificate |
| **Mark As Resolved** | Mark the work as completed |
| **Mark as Pending** | Reopen completed work |
| **Delete Schedule** | Delete it after confirming |

Schedules are one-off. For repeating work, add a new schedule each time, for example when you complete
the current one.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Schedules**.

| Action | Permission needed |
|---|---|
| See schedules | **View** |
| Add a schedule | **Create** |
| Edit, add files, mark completed or pending | **Edit** |
| Delete a schedule | **Delete** |
| See schedules at every location | **Global Scope** |

---
title: Faults
description: Report problems with equipment, assign them, add notes and files, and mark them resolved.
---

# Faults

A fault is a problem that makes a piece of equipment unsafe or unusable — for example, a frayed cable
or a broken guard. While a fault is open, the equipment shows as **Faulty** and cannot be inspected.

For something that needs attention but does not stop the equipment being used, report an
**[advisory](/team/faults-advisories/advisories)** instead.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**Modules › Faults & Advisories › Faults**. A piece of equipment's faults are also on its page, and a
location's under **Issues** on its **[dashboard](/team/locations/location-dashboard)**.

---

## How faults are reported

| Who | How |
|---|---|
| Anyone inspecting | Answering **No** to **Is this safe to use?** during an inspection. See **[Conducting inspections](/team/inspections/conducting-inspections)** |
| Anyone with the QR code | **Report A Fault** after scanning the equipment's QR code |
| Team members | **Report a Fault** on the faults list, or **Report Issue** on the equipment list |

When a fault is reported, CHEKD emails the people set up in the location's
**[notifications](/team/locations/locations#notifications)**, and the equipment's status changes to
**Faulty**.

---

## The faults list

| Column | Description |
|---|---|
| **Date Reported** / **Time** | When it was reported |
| **Equipment** | The equipment with the fault |
| **Location** | Where the equipment is |
| **Reported By** | Who reported it. Click **Profile** to see their profile |
| **Assigned To** | Who is dealing with it |
| **Status** | **Unresolved** or **Resolved** |
| **Action** | Everything you can do (see below) |

Use **Search**, or click **Filter** to narrow the list by **Location**, **Equipment**, **Status**
(**Pending** = unresolved, **Completed** = resolved), **Reported By**, **Assigned To** (or
**Unassigned**), **Fault Details** and **Date Range**.

---

## Reporting a fault

1. Click **Report a Fault**.
2. Fill in the form and click **Submit**.

| Field | Required | Description |
|---|---|---|
| **Location** | Yes | Where the equipment is |
| **Equipment** | Yes | The equipment with the fault |
| **Details** | Yes | What is wrong |
| **Assigned To** | No | The team member who will deal with it |
| **Status** | Yes | **Pending** for a new fault |
| Photos | No | Drop images or click to upload |

## Working on a fault

| Action | What it does |
|---|---|
| **Fault Details** | Open the full fault: equipment, asset code, location, who reported it and when, who it is assigned to, the details, notes and attachments |
| **Edit** | Change the fault's details, assignee or status |
| **Assign User** | Choose who deals with it, or **Unassigned** |
| **Add Note** | Add a note — for example, what has been done so far. Notes appear under **Additional Notes** |
| **Attachments** | Add or remove files, such as photos of the repair or an engineer's report |
| **Mark as Resolved** | Close the fault once it is fixed |
| **Mark as Unresolved** | Reopen a resolved fault |
| **Delete Fault** | Delete the fault after confirming |

When the last unresolved fault on a piece of equipment is resolved, the equipment's status goes back to
**Working** (or **Advisory** if it still has open advisories), and it can be inspected again.

## Exporting faults

Click **Export Faults** to download the list as an Excel file. The export follows your current search
and filters.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Faults**.

| Action | Permission needed |
|---|---|
| See faults | **View** |
| Report a fault | **Create** |
| Edit, assign, add notes, add files, resolve and reopen | **Edit** |
| Delete a fault | **Delete** |
| Export faults | **Export** |
| See faults at every location | **Global Scope** |

Team members assigned to locations see only faults at their locations, unless their role has
**Global Scope**. Operators see the faults they reported.

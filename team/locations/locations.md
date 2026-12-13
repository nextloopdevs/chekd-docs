---
title: Locations
description: Add and manage the sites where you keep equipment and where people work.
---

# Locations

A location is a site, building or area that belongs to your organisation. Equipment, inspections,
faults, schedules, forms, files, trackers and attendance are all linked to a location, so add your
locations first.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**App › Locations**

---

## The locations list

| Column | Description |
|---|---|
| **Location** | The location's name. Click it to open the **[location dashboard](/team/locations/location-dashboard)** |
| **Status** | **Active** or **Archived** |
| **Manager** | The team members who manage this location |
| **Attendance** | People signed in at the location now (when Attendance is in your plan) |
| **Equipment**, **Inspections**, **Advisories**, **Faults**, **Schedule** | How many of each are at this location. Click a number to open the matching list |
| **Action** | Edit, delete, archive and more (see below) |

### Searching and filtering

Use **Search** to find a location by name. Click **Filter** to narrow the list by:

- **Record Status** — **Active Records** (the default), **Archived Records** or **All Records**
- **Location Name**
- **Manager** — a team member, or **Unassigned**
- **Created By**
- **Has Equipment** — **Yes** or **No**
- **Equipment Count Range** — a **Minimum** and **Maximum**
- **Date Range** — when the location was created

Click **Apply Filters**, or **Reset Filters** to clear them.

---

## Adding a location

1. Click **Add Location**.
2. Fill in the form and click **Submit**.

| Field | Required | Description |
|---|---|---|
| **Location** | Yes | The location's name |
| **Location Managers** | No | Team members who manage this location. See **[Location managers](#location-managers)** |

Your plan sets how many active locations you can have. If you have reached the limit, CHEKD tells you
and you can upgrade your plan or archive a location you no longer use.

## Editing a location

In the **Action** column, choose **Edit Location**, change the name or managers and click **Update**.

## Location managers

A location manager is a team member who looks after a location. Managers:

- see the location's stat cards, QR code panel and settings on the **[location dashboard](/team/locations/location-dashboard)**
- can edit the site map, first aiders, fire assembly points and contacts
- see the location's **Attendance** tab

Adding someone as a manager also assigns them to the location, which makes them
**[location-locked](/team/getting-started/how-chekd-works#location-lock)**: they then see records at
their assigned locations only, unless their role has Global Scope.

Team members whose role has **Global Scope** for Locations can manage every location without being
added as a manager.

## Notifications

Choose who is emailed when a fault or advisory is reported for equipment at this location.

1. In the **Action** column, choose **Configure Notifications**.
2. Click **Add A Notification**.
3. Choose the **Team Member**, what to **Notify about** (**Faults**, **Advisories** or both) and how to
   **Send via** (**Email**). SMS and WhatsApp are coming soon.
4. Add as many as you need and click **Save Changes**.

## Attendance QR code

When Attendance is in your plan, choose **Copy Attendance QR Code URL** in the **Action** column to copy
the link to the location's sign-in QR code page. Open it on a screen or print it at the site entrance.
See **[Attendance forms](/team/attendance/attendance-forms)**.

---

## Archiving or deleting a location

If you have finished working at a location, **archive** it rather than deleting it. Archiving keeps
everything and can be undone. See **[Archiving locations](/team/locations/archiving-locations)**.

To delete a location, choose **Delete Location** in the **Action** column and confirm. Deleting
removes the location, its managers and its dashboard contacts and first aiders. It cannot be undone.

You can only delete a location that has no records — no equipment, inspections, faults, advisories,
schedules, incidents, trackers, requisitions, forms or attendance. If it has any, CHEKD tells you how
many and asks you to archive the location instead. An archived location cannot be deleted.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Locations**.

| Action | Permission needed |
|---|---|
| See the locations list | **View** |
| Add a location | **Create** |
| Edit a location | **Edit** — and, without Global Scope, only locations you created |
| Delete a location | **Delete** — and, without Global Scope, only locations you created |
| Archive or restore a location | Administrator role |
| Manage a location's dashboard | Location manager of that location, or **Global Scope** |

Team members assigned to locations only see their own locations in the list, unless their role has
**Global Scope**.

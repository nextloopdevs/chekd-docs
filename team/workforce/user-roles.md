---
title: User roles
description: Decide what each team member can see and do, area by area.
---

# User roles

A user role is a named set of permissions. Every team member has exactly one role. Change a role and
everyone who has it is updated straight away.

> New to CHEKD? Read **[How CHEKD works](/team/getting-started/how-chekd-works#user-roles-and-permissions)** first.

## Where to find it

**System › Account › User Roles**

---

## Built-in roles

| Role | Description |
|---|---|
| **Administrator** | Full access to everything, including settings. Cannot be edited or deleted |
| **Manager** | Wide access, ready to use. You can edit it but not delete it |

Create your own roles for anything in between — for example "Site Supervisor" or "Read-only Auditor".

## The roles list

| Column | Description |
|---|---|
| **Role Name** | The role's name |
| **Description** | What the role is for |
| **Users** | How many team members have this role |
| **Action** | **Edit Role**, **Delete Role**, **Move Users** |

---

## Adding a role

1. Click **Add Role**.
2. Enter a **Role Name** and, optionally, a **Description**.
3. Under **Permissions**, tick what the role may do in each area (see below).
4. Click **Submit**.

## Editing a role

Choose **Edit Role**, change the name, description or permissions and click **Submit**. The changes
apply at once to every team member with that role.

## Deleting a role

A role cannot be deleted while team members have it. First choose **Move Users**, pick the role to
move them to and confirm. Then choose **Delete Role**.

---

## How permissions work

Permissions are set separately for each area. In most areas, **View** must be ticked before any other
permission can be ticked — you cannot edit what you cannot see.

| Permission | Allows |
|---|---|
| **View** | Open the area and see its records |
| **Create** | Add records |
| **Edit** | Change records |
| **Delete** | Delete records |
| **Archive** | Archive and restore records (areas that archive instead of deleting) |
| **Import** / **Export** | Import from or export to Excel |
| **Manage** | Full control of an area that has no separate view/create/edit steps |
| **Global Scope** | See and work on records at **every** location, even when the team member is assigned to only some locations |

Without **Global Scope**, a team member who is a manager of one or more locations only sees records at
those locations. In some areas, they can also only edit or delete records they created themselves.

## The permission areas

| Area | Permissions | Covers |
|---|---|---|
| **Locations** | View, Create, Edit, Delete, Global Scope | **[Locations](/team/locations/locations)** |
| **Equipment** | View, Create, Edit, Delete, Import, Export, Global Scope | **[Equipment](/team/equipment/equipment)** |
| **Categories** | View, Create, Edit, Delete, Global Scope | Categories for equipment and forms |
| **Faults** | View, Create, Edit, Delete, Export, Global Scope | **[Faults](/team/faults-advisories/faults)** |
| **Advisories** | View, Create, Edit, Delete, Export, Global Scope | **[Advisories](/team/faults-advisories/advisories)** |
| **Schedules** | View, Create, Edit, Delete, Global Scope | **[Schedules](/team/schedules/schedules)** |
| **Attendance** | View, Create, Edit, Delete, Global Scope | **[Attendance](/team/attendance/attendance)** |
| **Attendance Form** | Manage | **[Attendance forms](/team/attendance/attendance-forms)** |
| **Inspections** | View, Create, Edit, Delete, Export, Global Scope | **[Inspection records](/team/inspections/inspection-records)** |
| **Inspection Forms** | View, Create, Edit, Delete, Global Scope | **[Inspection forms](/team/inspections/inspection-forms)** |
| **Resource Forms** | View, Create, Edit, Delete, Global Scope | **[Forms](/team/resources/resource-forms)** |
| **Resource Form Templates** | View, Create, Edit, Delete, Global Scope | **[Form templates](/team/resources/form-templates)** |
| **Resource Form Submissions** | View, Create, Edit, Delete, Export, Global Scope | **[Submissions](/team/resources/submissions)** |
| **File Folders** | View, Create, Edit, Delete, Global Scope | Folders in **[Files](/team/resources/files)** |
| **Files** | Create, Delete, Global Scope | Files inside folders |
| **Link Lists** | View, Create, Edit, Delete, Global Scope | Lists in **[Links](/team/resources/links)** |
| **Links** | Create, Edit, Delete, Global Scope | Links inside lists |
| **Requisitions** | View, Create, Edit, Archive, Participate, Global Scope | **[Requisitions](/team/requisitions/requisitions)** |
| **Requisition RFQ** | View, Create, Edit, Archive, Comment, Global Scope | **[Requests for quotation](/team/requisitions/request-for-quotation)** |
| **Trackers** | Create, Manage, Sign Off | **[Trackers](/team/trackers/overview)** |
| **Tracker Forms** | View, Create, Edit, Archive, Global Scope | **[Tracker forms](/team/trackers/tracker-forms)** |
| **Users** | View, Manage | **[Team members](/team/workforce/team-members)** |
| **Operators** | View, Manage | **[Operators](/team/workforce/operators)** |
| **Announcements** | Manage | **[Announcements](/team/communication/announcements)** |
| **Incidents** | Manage | **[Incidents](/team/communication/incidents)** |
| **Credentials** | View, Edit | **[Credentials](/team/workforce/credentials)** |

Hover over the information icon next to a permission in the role form for more detail where one is
shown (for example, the tracker **Manage** and **Sign Off** permissions).

---

## Who can do this

Only team members with the **Administrator** role can manage user roles.

---
title: How CHEKD works
description: The key ideas behind CHEKD — organisations, locations, team members, operators, user roles and plans.
---

# How CHEKD works

This page explains the ideas that the rest of the Team Guide builds on. Read it once and the other
pages will make more sense.

## Your organisation

Your CHEKD account belongs to your organisation. Everything you add — locations, equipment, forms,
inspections, files — belongs to your organisation and is never visible to any other organisation.

The person who created the account is the **account owner**. The account owner always has full
access, including the subscription and billing pages.

## Locations

A location is a site, building or area where you keep equipment or where people work. Almost
everything in CHEKD is linked to a location: equipment, inspections, faults, forms, files, trackers
and attendance. Each location has its own **location dashboard** that brings all of this together.

See **[Locations](/team/locations/locations)**.

---

## Two kinds of user

| | Team members | Operators |
|---|---|---|
| Who they are | People in your organisation who run CHEKD day to day | People who carry out work at your locations: your own staff in the field, contractors, inspectors |
| Their account | Created by your organisation (invited from **Workforce › Users**) | Their own CHEKD account, which they can link to several organisations |
| What they do | Manage locations, equipment, forms, people, faults, settings | Inspect equipment, report faults and incidents, fill in forms, sign in to attendance, work on trackers |
| What controls their access | Their **user role** and their assigned locations | The operator menu, and your organisation's settings |
| Where to manage them | **Workforce › Users** | **Workforce › Operators** |

Operators have their own guide: **[Operator Guide](/operators/getting-started)**.

---

## User roles and permissions

Every team member has a **user role**. A role is a set of permissions, managed in
**System › Account › User Roles**.

| Role | Description |
|---|---|
| **Administrator** | Full access to everything. Cannot be edited or deleted |
| **Manager** | A ready-made role with wide access. Can be edited but not deleted |
| Custom roles | Roles you create, with exactly the permissions you choose |

Permissions are set separately for each area of CHEKD (Locations, Equipment, Faults and so on). Most
areas use the same set of ticks:

| Permission | Allows |
|---|---|
| **View** | See the area and its records |
| **Create** | Add new records |
| **Edit** | Change existing records |
| **Delete** | Delete records |
| **Global Scope** | See records at **all** locations, even if the user is assigned to only some locations (see below) |

Some areas have extra permissions, such as **Import** and **Export** for equipment, **Archive** for
requisitions, or a single **Manage** permission for areas like announcements and incidents. Each
feature page in this guide has a **Who can do this** section listing the permissions it uses.

When a user does not have permission for an area, its menu item is hidden.

See **[User roles](/team/workforce/user-roles)**.

## Location lock

A team member can be assigned to one or more locations. A team member with assigned locations is
**location-locked**: they only see records (equipment, inspections, faults and so on) at their own
locations, and their dashboard shows only their locations.

The exception is **Global Scope**: if their role has Global Scope for an area, they see that area's
records at every location.

A team member with **no** assigned locations is not location-locked and sees records at every
location their permissions allow.

---

## Plans and modules

Your CHEKD plan decides:

- **Limits** — how many team members, locations, pieces of equipment and resources you can have.
  When you reach a limit, CHEKD tells you and you can upgrade your plan.
- **Modules** — whether **Attendance**, **Requisitions** and **Trackers** are included. A module that
  is not in your plan does not appear in the menu. (The video element in the form builder is switched
  on separately, by CHEKD.)

See **[Subscription and billing](/team/account/subscription-and-billing)**.

## QR codes

CHEKD creates a QR code for every piece of equipment and every location, and you can create them for
forms, folders, link lists and trackers. Print them and stick them where they are needed. Scanning a
code with a phone opens the right page straight away — for example, the inspection form for that
piece of equipment, or the sign-in page for that location.

---

## Finding your way around

The menu on the left is grouped into sections. You only see the items your role allows.

| Section | Contains |
|---|---|
| **App** | **Dashboard**, **Locations**, **Workforce** (**Users**, **Operators**), **Announcements**, **Incidents** |
| **Modules** | **Attendance**, **Inspections**, **Equipment**, **Faults & Advisories**, **Schedules**, **Inspection Forms**, **Resources** (**Forms**, **Files**, **Links**), **Requisitions**, **Tracker** |
| **System** | **Account** (subscription, settings, user roles and more) |

**Locations** is shown to anyone whose role can view locations. The **System** section is shown to the
account owner and to team members with the Administrator role. Administrators who are not the owner see the settings pages
(**Settings**, **Credentials**, **Trackers**, **User Roles**), but not the billing pages.

Your own profile, password, theme and language are in the menu under your name at the top of the
page. See **[Your profile](/team/getting-started/your-profile)**.

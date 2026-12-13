---
title: Equipment
description: Keep a register of your equipment, its status, files, links and history.
---

# Equipment

The equipment register is a list of every piece of equipment your organisation looks after, at every
location. Each piece of equipment has its own page with its details, QR code, files, links,
inspections, faults, advisories and scheduled actions.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**Modules › Equipment › All Equipment**

---

## The equipment list

| Column | Description |
|---|---|
| **Name** | The equipment's name. Click it to open its page |
| **Location** | Where it is kept |
| **Category** | Its category. See **[Equipment categories](/team/equipment/equipment-categories)** |
| **Created By** | Who added it |
| **Asset Code** | Your own reference number for it |
| **Last Inspection** | When it was last inspected |
| **Status** | **Working**, **Faulty** or **Advisory** (see below) |
| **Inspections**, **Faults**, **Scheduled** | How many of each it has |
| **Monitoring** | Whether inspection alerts are **Enabled** or **Disabled** |
| **Inspection Form** | The inspection form used when its QR code is scanned |
| **Action** | Everything else you can do (see below) |

### Status

CHEKD works out the status for you:

| Status | Meaning |
|---|---|
| **Working** | No open faults or advisories |
| **Faulty** | At least one fault is still pending |
| **Advisory** | No pending faults, but at least one pending advisory |

When the last fault or advisory is completed, the equipment goes back to **Working**.

### Searching and filtering

Use **Search**, or click **Filter** to narrow the list by **Location**, **Category**, **Status**,
**Equipment Name**, **Asset Code**, **Has Inspection Form** (**Yes** / **No**) and **Date Range**. Click
**Apply Filters**, or **Reset Filters** to clear them.

---

## Adding equipment

1. Click **Add Equipment**.
2. Fill in the form and click **Submit**.

| Field | Required | Description |
|---|---|---|
| **Name** | Yes | What the equipment is called |
| **Category** | Yes | Its category |
| **Locations** | Yes | Where it is kept |
| **Asset Code** | No | Your own reference number. Operators can search for equipment by asset code |
| **User Manual** | No | A link to the user manual |
| **Tutorial Video** | No | A link to a tutorial video |
| **Digital Product Passport** | No | A link to the equipment's digital product passport |
| **Description** | No | Any other details |
| Files | No | Drop files here or click to upload, for example photos or certificates |

CHEKD creates a QR code for the new equipment straight away. See **[QR codes](/team/equipment/qr-codes)**.

Your plan sets how much equipment you can have. If you have reached the limit, CHEKD tells you.

To add a lot of equipment at once, import it from Excel. See **[Import and export](/team/equipment/import-export)**.

## Choosing the inspection form

Each piece of equipment can have one inspection form. It is the form that opens when someone scans
the equipment's QR code. In the **Action** column:

- **Add Inspection Form** — choose a form and click **Submit**.
- **Change Inspection Form** — choose a different form.
- **Remove Inspection Form** — remove it. Scanning the QR code then has no form to open.
- **Preview** — see the form.

See **[Inspection forms](/team/inspections/inspection-forms)**.

---

## The equipment page

Click the equipment's name, or **View Details** in the **Action** column.

| Section | Shows |
|---|---|
| **Equipment Details** | **Location**, **Category**, **Asset Code**, **Date Added**, **Added By**, **Last Inspection**, **Inspection Alerts**, links to the **User Manual**, **Tutorial Video** and **Digital Product Passport** (**View DPP**), and its **Status** |
| **Actions** | **Edit**, **Clone**, **Delete**, **Transfer Equipment**, **Edit Alerts**, **Schedule Action** |
| **QR Code** | The equipment's QR code. See **[QR codes](/team/equipment/qr-codes)** |
| **Files** | Files attached to the equipment |
| **Links** | Useful links, such as the manufacturer's website (below) |
| **Inspections** | Every inspection: date, time and operator. Click **Load More** for older ones |
| **Faults** | Every fault: date reported, reported by, assigned to and status |
| **Advisories** | Every advisory |
| **Scheduled Actions** | Planned work such as services and repairs (below) |

### Files

In the list, choose **Attachments** to open the equipment's files. Drop files or click to upload, then
click **Save Files**. Each file can be downloaded or deleted.

### Links

On the equipment page, add links in the **Links** section: enter a **Link Name** and **Link URL**, click
**Add Another Link** for more, then **Submit**. Each link can be edited or deleted.

### Reporting a problem

Choose **Report Issue** in the **Action** column to report a fault or advisory for the equipment. The
form opens with the equipment already filled in. See **[Faults](/team/faults-advisories/faults)**.

### Scheduling work

Click **Schedule Action** to plan work on the equipment, such as a service or repair. Scheduled actions
appear in the **Scheduled Actions** table, where you can view, edit, mark them complete or pending,
attach files or delete them. See **[Schedules](/team/schedules/schedules)**.

---

## Editing and deleting equipment

- **Edit** — change any of the details and click **Update**.
- **Delete Equipment** — delete it after confirming. This cannot be undone.

For cloning, transferring and inspection alerts, see
**[Clone, transfer and alerts](/team/equipment/clone-transfer-alerts)**.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Equipment**.

| Action | Permission needed |
|---|---|
| See equipment | **View** |
| Add or clone equipment | **Create** |
| Edit, change the inspection form, set alerts | **Edit** |
| Delete equipment | **Delete** |
| Import equipment | **Import** |
| Export equipment | **Export** |
| See equipment at every location | **Global Scope** |

Team members assigned to locations see only the equipment at their locations, unless their role has
**Global Scope**.

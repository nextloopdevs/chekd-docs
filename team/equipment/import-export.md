---
title: Import and export
description: Add equipment in bulk from an Excel file, and export your equipment register to Excel.
---

# Import and export

Import lets you add many pieces of equipment at once from a spreadsheet. Export downloads your
equipment register as an Excel file.

> New to equipment? Start with **[Equipment](/team/equipment/equipment)**.

## Where to find it

**Modules › Equipment › All Equipment**, then **Import Equipment** or **Export Equipment** at the top of
the list.

---

## Importing equipment

### 1. Prepare your file

Click **Import Equipment**, then **Download sample Excel file** to get a file with the right columns.
Fill in one row per piece of equipment. The first row must be the column headings.

| Column | Required | Description |
|---|---|---|
| **Equipment Name** | Yes | The equipment's name |
| **Location** | Yes | The name of an existing, active location — spelt as it is in CHEKD (capital letters do not matter) |
| **Category** | Yes | The name of an existing equipment category |
| **Asset Code** | No | Your reference number |
| **Status** | No | **Working** or **Faulty**. Anything else, or blank, is treated as **Working** |
| **Inspection Form ID** | No | The ID of the inspection form to link. Ignored if it does not match one of your forms |

Add your locations and categories in CHEKD **before** importing.

Files can be **.xlsx**, **.xls** or **.csv**.

### 2. Import it

1. Click **Import Equipment**.
2. Choose your file under **Select Excel File**.
3. Click **Import**.

### 3. Check the summary

When the import finishes, an **Import Summary** shows how many rows were **Successful**, how many
**Failed** and the **Total Rows**. Click **Click to View Failed Rows** to see each failed row's
**Row Number**, **Equipment Name** and **Reason**.

A row fails when:

- the equipment name, location or category is missing
- the location or category does not match one in CHEKD (an archived location does not count)
- a piece of equipment with the same name and asset code already exists

Fix the failed rows and import just those rows again.

Every imported piece of equipment gets its own QR code. Your plan's equipment limit applies: if you
have already reached it, the import does not start. If the file has more rows than your plan still
allows, CHEKD imports rows until the limit is reached and lists the rest as failed with the reason
"Plan equipment limit reached".

---

## Exporting equipment

Click **Export Equipment**. CHEKD downloads an Excel file of your equipment with its name, location,
asset code, category, status, inspection and schedule counts, monitoring status and the link its QR
code opens.

The export follows your current search and filters, so filter the list first to export only some of
your equipment.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Equipment**.

| Action | Permission needed |
|---|---|
| Import equipment | **Import** |
| Export equipment | **Export** |

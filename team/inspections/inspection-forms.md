---
title: Inspection forms
description: Build the forms used to inspect your equipment, from scratch or from a CHEKD template.
---

# Inspection forms

An inspection form is the checklist someone fills in when they inspect a piece of equipment. You
build your own, or start from one of CHEKD's ready-made templates, and link it to your equipment.
Scanning the equipment's QR code then opens the form.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**Modules › Inspection Forms › All Forms**

---

## The inspection forms list

| Column | Description |
|---|---|
| **Form Name** | The form's name |
| **Category** | Its category. Manage categories in **Modules › Inspection Forms › Categories** — see **[Categories](/team/equipment/equipment-categories)** |
| **ID** | The form's ID. Use it in the **Inspection Form ID** column when **[importing equipment](/team/equipment/import-export)** |
| **Created** / **Created By** | When and by whom it was created |
| **Action** | **Edit**, **Preview**, **Delete** |

---

## Creating an inspection form

1. Click **Create Inspection Form**.
2. Choose how to start:
   - **Use A Template** — customise a ready-made form. Search the templates with **Find Templates**,
     click **Preview** to look at one, and **Use Template** to choose it.
   - **New Blank Form** — build your own from scratch.
3. Under **Form Details**, enter the **Form Name** and choose a **Category**, then click **Continue**.
4. Build the form. See **[Form builder](/team/forms/form-builder)**.
5. Click **Save Form Template**.

### What every inspection form includes

You do not need to add these — CHEKD adds them to every inspection:

- **Is this safe to use?** — **Yes**, **No** or **Yes - Conditional Pass**. Answering **No** asks for
  fault details and creates a fault. Answering **Yes - Conditional Pass** asks for advisory details and
  creates an advisory.
- **Signature** — the person carrying out the inspection signs the form.

### Geolocation

Each form has a **Geolocation** setting (**Enabled** or **Disabled**). When enabled, the person
inspecting is asked to share their device's location, and the town where the inspection took place is
shown on the inspection record. Disable it for forms where location does not matter.

---

## Editing, previewing and deleting

- **Edit** — change the form's name, category, geolocation setting or fields, then click
  **Save Form Template**. Changes apply to inspections carried out from then on.
- **Preview** — see the form as it will appear.
- **Delete Form** — delete the form after confirming. Equipment linked to it no longer has an
  inspection form until you choose another.

## Linking the form to equipment

Choose the form on each piece of equipment (**Add Inspection Form** in the equipment list), or in the
**Inspection Form ID** column when importing equipment. See
**[Choosing the inspection form](/team/equipment/equipment#choosing-the-inspection-form)**.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Inspection Forms**.

| Action | Permission needed |
|---|---|
| See inspection forms | **View** |
| Create a form | **Create** |
| Edit a form | **Edit** |
| Delete a form | **Delete** |

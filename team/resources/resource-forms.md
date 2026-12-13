---
title: Forms
description: Build any form your business uses — permits, checklists, audits, toolbox talks — and share it by link or QR code.
---

# Forms

Forms are for anything that is not an equipment inspection: permits to work, site checklists, audits,
toolbox talks, risk assessments. Each form belongs to a location. People fill it in on their phone by
opening its link or scanning its QR code, and every completed form is kept as a
**[submission](/team/resources/submissions)**.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**Modules › Resources › Forms › All Forms**

---

## The forms list

| Column | Description |
|---|---|
| **ID** | The form's ID |
| **Form Name** | The form's name. Click it to open the form's page |
| **Category** | Its category. Manage categories in **Modules › Resources › Forms › Categories** — see **[Categories](/team/equipment/equipment-categories)** |
| **Location** | The location it belongs to |
| **Created By** / **Date Created** | Who created it and when |
| **Submissions** | How many times it has been submitted. Click to see the submissions |
| **Monitoring** | Whether **[submission monitoring](#submission-monitoring)** is **Enabled** or **Disabled** |
| **Action** | Everything you can do (see below) |

Use **Search**, or click **Filter** to narrow the list by **Status** (**Active**, **Archived**,
**All Forms**), **Category**, **Form Name**, **Location** and **Date Range**.

---

## Creating a form

1. Click **Add Form**.
2. Fill in the details and click **Submit**.

| Field | Required | Description |
|---|---|---|
| **Form Name** | Yes | The form's name |
| **Use A Template** | No | Start from one of your **[form templates](/team/resources/form-templates)** |
| **Category** | No | The form's category |
| **Locations** | Yes | The location the form belongs to |

3. Build the form with the **[form builder](/team/forms/form-builder)**. On the same page you can:
   - tick **Enable scoring on this form** and set the **Score Label**, **Minimum Score** and
     **Maximum Score** — see **[Scoring](/team/forms/form-builder#scoring-forms-and-form-templates)**
   - **Upload Files** that people can download while filling in the form, such as a method statement
4. Click **Save Form**.

Forms count towards your plan's **resources** limit, together with file folders and link lists. If the
limit is reached, CHEKD shows a message instead of creating the form. See
**[Subscription and billing](/team/account/subscription-and-billing)**.

### Editing a form that has submissions

Once a form has submissions, its questions are locked: CHEKD shows "This form cannot be edited because
it has submissions". This keeps exported data consistent. You can still change the form's name,
category and location with **Edit Details**. To change the questions, **Clone** the form and use the
copy.

---

## Actions

| Action | What it does |
|---|---|
| **Edit** | Change the form's details and questions (only while it has no submissions) |
| **Edit Details** | Change the name, category and location — works even when the form has submissions |
| **Preview Form** | See the form as people will fill it in |
| **Public Link** | Open the link people use to fill in the form |
| **Clone Form** | Make a copy with a new **Form Name**, **Category** and **Locations** |
| **Configure Notifications** | Choose who is emailed when the form is submitted (see below) |
| **Submission Monitoring** | Get an alert when the form has not been submitted by a deadline (see below) |
| **Submissions** | See this form's submissions |
| **Archive Form** / **Restore Form** | Hide the form without deleting it, and bring it back |
| **Delete Form** | Delete the form after confirming |

## The form's page

Click a form's name to open its page. It shows the **Details** (**Date Created**, **Created By**,
**Submissions**, **Last Submitted**, **Submission Alerts**, **Submission Monitoring**), the actions above,
and the form's **QR Code**.

### QR code

| Action | What it does |
|---|---|
| **Create QR Code** | Create a QR code for the form |
| **Copy Form URL** | Copy the form's link, to send by email or message |
| **Download QR Code** | Download the QR code to print and put up on site |
| **Create New QR Code** | Replace the QR code. The old code and link stop working |
| **Remove QR Code** | Remove the QR code. The link stops working |

---

## Filling in a form

People open the form's link or scan its QR code, and log in if asked.

1. Answer the questions.
2. Click **Save Changes** to save it unfinished and come back later. It shows as **In Progress** in the
   submissions list, from where it can be **Resume**d.
3. Click **Submit Form** when it is complete.

### Who can fill in a form

| Person | Can fill in |
|---|---|
| Your team members | With the **Resource Form Submissions › Create** permission |
| Operators linked to your organisation | Yes |
| Other CHEKD operators | Yes, unless you limit form submissions to linked operators in **[General settings](/team/account/general-settings)**. If you do, they see "You are not registered with this organisation" |

---

## Notifications

Click **Configure Notifications** to choose who is emailed when the form is submitted.

1. Click **Add A Notification**.
2. Enter the **Email address**.
3. To email only for certain answers, use **Conditional Logic**: choose the question under
   **Email when**, then the answer it **is equal to**. For example, email the site manager only when
   "Hazard found?" is "Yes".
4. Add more notifications as needed and click **Save Changes**.

The submission's **Notifications** column shows how many emails were sent.

## Submission monitoring

Submission monitoring alerts you when a form that should be filled in regularly has not been — for
example, a daily site opening checklist.

1. Click **Submission Monitoring**.
2. Set **Status** to **Enabled**.
3. Tick the **Active Days** the form should be submitted (for example **Monday** to **Friday**).
4. Set the **Deadline Time**.
5. Choose the **Notification Recipients**.
6. Click **Save Changes**.

If the form has not been submitted by the deadline on an active day, CHEKD emails the recipients.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Resource Forms**.

| Action | Permission needed |
|---|---|
| See forms | **View** |
| Create and clone forms | **Create** |
| Edit, archive, notifications, monitoring, QR codes | **Edit** |
| Delete forms | **Delete** |
| See forms at every location | **Global Scope** |

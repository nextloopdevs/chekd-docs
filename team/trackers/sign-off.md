---
title: Sign-off
description: Send completed tracker work to an outside contact — such as the main contractor — to review and sign off, stage by stage.
---

# Sign-off

Sign-off lets an outside contact, such as the main contractor or client, review completed work on a
tracker and sign it off. The contact does not need a CHEKD account: they receive an email with a private
link, look through the completed forms, and sign each stage on screen.

Each form on each item is a **stage** — for example, "Plot 3 – Roof". Stages are signed off one at a
time, the way work is accepted on site. Sub-items have their own stages and are requested from their own
row; outside the table they are shown with their item, for example **1 › 1a**.

> Sign-off must be switched on for the tracker: tick **Enable sign-off** when creating or editing it.
> See **[Creating trackers](/team/trackers/creating-trackers)**.

---

## Seeing sign-off status

- **Multiple Forms** trackers — switch on **Show Sign Off** above the table to see each stage's
  sign-off button and status. **Hide Sign Off** hides them again.
- **Inline Form** trackers — the **Sign Off Status** column shows each item's status.

Each stage shows one of:

| Status | Meaning |
|---|---|
| **Not ready** | The form is not completed yet |
| **Request Sign Off** | Completed and ready to send |
| **Awaiting Sign Off** | Sent to a contact, not signed yet |
| **Signed Off** | Signed by a contact |

---

## Requesting sign-off

1. Click **Request Sign Off** on the item (or on a single stage).
2. Answer **What would you like signed off?**:
   - **Every stage that is not signed off yet, in one request**
   - **Selected stages** — choose one or more. Stages that are **Not completed yet** or
     **Already signed off** cannot be chosen.
3. Click **Continue**.
4. Enter the **Contact Name** and **Contact Email**.
5. Click **Send Request**.

The contact receives one email with a link listing the stages to sign. The link works for **7 days**
from when it was last sent.

A stage awaiting one contact can also be sent to another contact.

---

## Sign Off Status

Click a stage's status (or **Sign Off Status**) to see the sign-off details for the item:

- **Stages** — each stage's status, who signed it off and when, and their **Signature**
- **Requests** — each contact, the **Status**, who sent it (**Requested By**), whether they **Opened**
  it, and **Times sent**

| Action | What it does |
|---|---|
| **Add Contact** | Send a new request to another contact |
| **Resend** | Send the email again, with a fresh link |
| **Withdraw** | Cancel a request. Its link stops working and shows that the request was withdrawn. Stages already signed off stay signed off |
| **Reverse Sign-Off** | Undo the sign-off of one stage, so the form can be changed. Only people with **Tracker › Manage** |
| **Revoke All** | Withdraw every request awaiting sign-off for the item |

Each of these asks you to confirm and explains what will happen first. A record of every request is
kept.

### Emails

When a stage is signed off, CHEKD emails the managers of the tracker's location and everyone who sent or
resent a request for it.

---

## What your contact sees

The link opens a page for the item, with the **Location** and who requested it (**Requested By**). The
forms recorded for the item are listed; the contact clicks a form to open it and see what was recorded,
including photos, videos, signatures and files.

For each stage sent to them, the contact:

1. Checks the form.
2. Clicks **Sign off this stage**.
3. Types **Your Name**, adds a **Comment (optional)**, and signs in the **Signature** box.
4. Clicks **Sign Off**.

They can also:

- tick **Show only the stages sent to me**, or **Expand all forms** / **Collapse all forms**
- see **Items Sent To You For Sign Off** — every item your organisation has sent them, with search and
  filters
- download a zip of the forms and documents (**Offline copy**). They receive an email when it is ready

| The contact sees | When |
|---|---|
| **Awaiting another contact** | The stage was sent to someone else (and your settings do not allow them to sign it) |
| **Being updated** | The form was reopened and is not ready |
| **Sign-off reversed** | Your team reversed the sign-off |
| **Withdrawn** / "This request has been withdrawn" | Your team withdrew the request |
| "This link has expired" | The link is more than 7 days old. They enter their email address to get a new link |

Whether a contact may also sign the item's other stages that are awaiting someone else is set in
**[Tracker settings](/team/trackers/tracker-settings)**.

---

## Locks

While **Lock Signed-Off Items** is on (the default), a signed-off stage cannot be edited by anyone, and
an item with any signed-off stage cannot be renamed, have files changed, or be archived. A top-level item
also cannot be archived while any of its sub-items has a signed-off stage. Locked buttons show
**Action Not Available** and explain what to do. See **[Tracker settings](/team/trackers/tracker-settings)**.

---

## Who can do this

| Action | Permission needed |
|---|---|
| Request, resend and withdraw | **Tracker › Sign Off** or **Tracker › Manage**, on trackers you can see |
| Reverse a sign-off | **Tracker › Manage** |

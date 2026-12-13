---
title: Operators
description: Link operators to your organisation, accept their requests, give them a location and control their access.
---

# Operators

Operators are people with their own CHEKD account who carry out work at your locations: inspecting
equipment, reporting faults, filling in forms, signing in to attendance and working on trackers. One
operator can work for several organisations.

Linking an operator to your organisation lets you see them in your operators list, give them a
location, see the credentials they share with you, and — if you choose — limit some features to
linked operators only.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works#two-kinds-of-user)**.
> Operators have their own guide: **[Operator Guide](/operators/getting-started)**.

## Where to find it

**App › Workforce › Operators**

---

## The operators list

| Column | Description |
|---|---|
| **Operator** | The operator's name and contact details. Click **Profile** to see their stats and the credentials they share with you |
| **Status** | Where the link stands (see below) |
| **Initiated By** | **Operator Request** (they asked to join) or **Organisation Invite** (you invited them) |
| **Location** | The location you have given them, if any |
| **Action** | What you can do next (see below) |

### Statuses

| Status | Meaning |
|---|---|
| **Awaiting Registration** | You invited an email address that has no CHEKD account yet. The invitation waits until they sign up |
| **Pending** | Waiting for an answer — from you (an operator request) or from the operator (your invitation) |
| **Accepted** | The operator is linked to your organisation |
| **Declined** | The request or invitation was declined |
| **Suspended** | You have suspended the link. The operator is treated as not linked until you activate them again |

You can add credential details as extra columns with **Credential Columns**. See
**[Credentials](/team/workforce/credentials)**.

---

## Inviting an operator

1. Click **Invite Operator**.
2. Enter the operator's **Email address**.
3. Optionally add a message to include in the invitation.
4. Click **Send Invitation**.

CHEKD emails the invitation. If the person already has a CHEKD account, the invitation is waiting for
them under **Organisations**. If not, the status shows **Awaiting Registration** until they sign up as an
operator; the invitation is then waiting for them.

## Answering an operator's request

Operators can find your organisation and ask to join. Their request appears with the status
**Pending** and **Operator Request**.

- **Accept Operator** — link them to your organisation. You can choose a location at the same time.
- **Decline Operator** — turn the request down. You can change your mind later with
  **Re-accept Operator**.

## Giving an operator a location

For an accepted operator, choose **Assign Location** (or **Edit Location**), pick a **Location** (or
**None**) and click **Save**.

## Suspending or removing an operator

| Action | Effect |
|---|---|
| **Suspend Operator** | The operator stays in your list but is treated as not linked. Use **Activate Operator** to undo |
| **Remove Operator** | Removes the operator from your list completely. They can ask to join again, or you can invite them again |

---

## Limiting features to linked operators

By default, any CHEKD operator who scans your QR codes can inspect your equipment, sign in at your
locations, submit your forms and open your files and links. You can limit each of these to operators
linked to your organisation in **General settings**. See
**[General settings](/team/account/general-settings)**.

## What operators can see

Operators see only the records they are involved in — the inspections they carried out, the faults
they reported, their own form submissions, attendance and the trackers they have been added to. They
never see your settings, team or other management screens.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Operators**.

| Action | Permission needed |
|---|---|
| See the operators list and profiles | **View** |
| Invite, accept, decline, assign locations, suspend, remove | **Manage** |
| Choose credential columns | **Credentials › Edit** |

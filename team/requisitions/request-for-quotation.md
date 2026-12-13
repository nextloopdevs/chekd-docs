---
title: Requests for quotation
description: Ask suppliers to quote for items on a requisition, and talk to them about it — no supplier login needed.
---

# Requests for quotation

A request for quotation (RFQ) asks a supplier to quote for some or all of the items on a
**[requisition](/team/requisitions/requisitions)**. CHEKD emails the supplier a PDF and a link to a page
where they can read the request and reply with comments. Suppliers do not need a CHEKD account.

## Where to find it

On a requisition's page, under **Request For Quotations**.

---

## Creating an RFQ

1. Open the requisition and click **Create New RFQ**.
2. Fill in the form:

| Field | Required | Description |
|---|---|---|
| **Supplier Name** | Yes | Start typing to choose a supplier you have used before, or type a new name |
| **Supplier Email** | Yes | Where the request is sent |
| **Line Items** | Yes | Tick the requisition items to quote for |
| **Additional Details (shared with the supplier)** | No | Delivery address, deadlines, anything the supplier should know |
| **Email RFQ request to the supplier** | No | Tick to send it now. Leave it unticked to save it as a draft and send it later |

3. Click **Save**.

Whether you can change an item's title, quantity and description in the RFQ is set in
**[General settings](/team/account/general-settings#request-for-quotations)**.

## The RFQ list

| Column | Description |
|---|---|
| **Date Created** / **Created By** | When and by whom it was created |
| **Supplier** / **Supplier Email** | Who it is for |
| **Comments** | Number of comments, including the supplier's replies |
| **Status** | **In Progress** (not sent yet) or **Sent** |
| **Actions** | **View**, **Send to Supplier**, **Edit**, **Archive** / **Restore** |

## Sending an RFQ

Click **Send to Supplier**, check the supplier's details and click **Send to Supplier** again. The status
changes to **Sent**, and the supplier receives an email with a PDF of the request and a link to view it.

If you edit an RFQ that has been sent, tick **Re-send updated RFQ to supplier** to send the new version.

## Talking to the supplier

Click **Comments** on an RFQ to read and post comments. The supplier sees your comments on their page
and can reply. When they reply, CHEKD emails the person who created the RFQ.

---

## What your supplier sees

The supplier's link opens a page showing:

- the RFQ's **ID**, **Created** date, **Created By**, **Supplier** and **Additional Details**
- the items and quantities to quote for
- the comments, with a box to reply
- a list of every RFQ your organisation has sent them, with links to each

For security, the link works for **24 hours**. After that, the supplier sees "This link has expired" and
can enter their email address to receive a fresh link.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Requisition RFQ**.

| Action | Permission needed |
|---|---|
| See RFQs | **View** |
| Create RFQs | **Create** |
| Edit and send RFQs | **Edit** |
| Post comments | **Comment** |
| Archive and restore RFQs | **Delete** |
| See RFQs at every location | **Global Scope** |

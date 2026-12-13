---
title: Requisitions
description: Request materials and equipment for a site, and track each item from order to delivery.
---

# Requisitions

A requisition is a request for materials or equipment for a site. It lists the items needed, how many,
and by when. As items are ordered and delivered, the people dealing with the requisition record the
supplier, purchase order number, delivery date and quantity received, and CHEKD keeps track of what is
still outstanding.

> Requisitions are part of your plan. If you do not see **Requisitions** in the menu, see
> **[Subscription and billing](/team/account/subscription-and-billing)**.

## Where to find it

**Modules › Requisitions › All Requisitions**

---

## The requisitions list

The top of the page shows how many requisitions are **Total**, **Pending**, **Part Fulfilled** and
**Fulfilled**, and how many **RFQs Sent**. The figures follow your filters.

| Column | Description |
|---|---|
| **ID** | The requisition's reference ID |
| **Date** | When it was raised |
| **Requested By** | Who raised it |
| **Location** | The site it is for |
| **Total Items** | Number of line items |
| **Fulfilled** / **Pending** / **Part Fulfilled** / **Unavailable** | How many items are at each stage |
| **Status** | The requisition's overall status (see below) |
| **Actions** | **View**, **Edit**, **Archive** |

Use **Search**, or click **Filter** to narrow the list by **Status** and **Date Range**. Tick
**Show Archived** to include archived requisitions.

---

## Raising a requisition

1. Click **Add Requisition** (or **Modules › Requisitions › Add Requisition**).
2. Choose the **Location**.
3. For each item, enter the **Product**, **Quantity**, **Required By** date and, if useful, a
   **Description**. Click **Add Line Item** for more items.
4. Click **Save**.

---

## The requisition's page

Click **View** to open a requisition. The left side shows its **Requisition Details** (**ID**,
**Date Added**, **Added By**, **Location**, **Status**) and item counts. The right side lists the
**Line Items**, with comments and requests for quotation below.

### Updating a line item

Click **Edit Line Item** and fill in what you know:

| Field | Description |
|---|---|
| **Product** / **Description** / **Quantity** | What is needed |
| **Supplier** | Who it is ordered from |
| **Required By** | When it is needed |
| **PO Number** | Your purchase order number |
| **Confirmed Delivery** | The delivery date the supplier has confirmed |
| **Quantity Received** | How many have arrived |
| **Item is unavailable** | Tick if the item cannot be sourced |

You do not set an item's status yourself — CHEKD works it out:

| Item status | When |
|---|---|
| **Pending** | Nothing received yet |
| **Part Fulfilled** | Some received, but less than the quantity needed |
| **Fulfilled** | The full quantity received |
| **Unavailable** | **Item is unavailable** ticked |

The requisition's own status follows its items: **Pending**, **Part Fulfilled** or **Fulfilled**. It
can also be **Closed** by hand (see below).

### Overdue items and chasing

When an item's **Required By** date has passed and it is still not fulfilled, CHEKD marks it
**Overdue**. Click **Chase** once you have chased the supplier — the item then shows **Chased**, so the
team knows it has been followed up.

### Activity log

Click **Activity Log** on an item to see every change made to it, who made it and when.

### Other actions

| Action | What it does |
|---|---|
| **Add Line Item** | Add more items to the requisition |
| **Edit Requisition** | Change the location |
| **Close Requisition** | Close a requisition whose remaining items will not be delivered. Its status stays **Closed**, even if items are updated, until you click **Reopen Requisition** — CHEKD then works the status out from the items again |
| **Delete** (on an item) | Remove an item |
| **Archive Requisition** / **Restore** | Hide the requisition from the list without deleting it, and bring it back |

### Comments

Use **Comments** at the bottom of the page to discuss the requisition — for example, to report a late
delivery or confirm receipt. The newest comments are shown first; click **Load More** for older ones.

### Requests for quotation

Ask suppliers to quote for items on the requisition. See
**[Requests for quotation](/team/requisitions/request-for-quotation)**.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Requisitions**.

| Action | Permission needed |
|---|---|
| See requisitions | **View** |
| Raise a requisition | **Create** |
| Update line items, chase and post comments | **Participate** or **Edit** |
| Edit, close and reopen the requisition, and add items | **Edit** |
| Delete items, archive and restore | **Delete** |
| See requisitions at every location | **Global Scope** |

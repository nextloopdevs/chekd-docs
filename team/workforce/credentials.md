---
title: Credentials
description: See and verify the training cards, licences and other credentials of your team and operators, and create your own credential types.
---

# Credentials

Credentials are the cards and documents that show a person is qualified to work: a CSCS card, a
driving licence, a right-to-work document, a training certificate, or anything else your organisation
needs. Each person keeps their credentials in **My Credentials**; your organisation sees the ones
shared with it, checks them and marks them as verified.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

| Task | Where |
|---|---|
| Your own credentials | Profile menu › **My Credentials** |
| Other people's credentials | **Profile** on the **[team](/team/workforce/team-members)** or **[operators](/team/workforce/operators)** list, and the **Credential Columns** on those lists |
| Choosing credential types | **System › Account › Credentials** |

---

## System and custom credentials

| | System credentials | Custom credentials |
|---|---|---|
| Created by | CHEKD (for example, the CSCS card) | Your organisation |
| Filled in | Once by each person, and reused for every organisation that uses it | By each person, for your organisation only |
| Who sees them | Every organisation that has enabled the type and that the person has allowed (see below) | Your organisation only |
| Your choice | **Enable** or **Disable** | Create, edit, archive and delete |

### Who can see a system credential

The owner of each system credential chooses who can see it, on the credential card:

| Visible to | Who sees it |
|---|---|
| **Only Me** | No organisation |
| **My organisations** | Organisations the person works for: as a team member, or as a linked operator |
| **Everyone** | Any organisation that has enabled the type, and their public bio page |

---

## Setting up credential types

Go to **System › Account › Credentials**.

### Enabling system credentials

The **System Credentials** table lists the standard credentials CHEKD provides. Click **Preview** to see
the fields, then **Enable** to start using one, or **Disable** to stop. Disabling hides the credential
and its list columns from your organisation; people keep their records, and enabling it again brings
everything back.

### Creating a custom credential

1. Under **Custom Credentials**, click **Add Credential**.
2. Enter a **Name** and **Description** and click **Submit**.
3. The form builder opens. Add the fields people must fill in — for example a number, issue and
   expiry dates and photos. See **[Form builder](/team/forms/form-builder)**.
4. Click **Save Form**.

Use **Edit** and **Preview** to change or check a custom credential later. **Archive** stops people
adding new records of that type and hides its list columns, but keeps existing records; **Restore**
undoes it. **Delete** removes it.

---

## Seeing credentials on your lists

On the team or operators list, click **Credential Columns**, tick the details you want (for example
"CSCS Card - Expiry Date" or "CSCS Card - Verification Status") and click **Save**. The columns appear
for everyone in your organisation.

## Verifying a credential

Verification is your organisation's own record that you have checked a credential — for example,
seen the physical card. Only your organisation sees it.

1. Open the person's credential (from their **Profile** or a credential column).
2. Click **Mark as Verified** and confirm.

To withdraw it, click **Mark as Unverified**. If the person later changes the key details of the
credential, its verification is reset automatically and you need to check it again.

Verified CSCS cards are counted in the **On Site Now** card on the
**[location dashboard](/team/locations/location-dashboard)**.

## Expiry

Each credential card shows whether it is valid, expiring soon or expired. A credential is "expiring
soon" in the 30 days before its expiry date, and CHEKD emails its owner a reminder 30 days before it
expires.

---

## Your own credentials

Team members can keep credentials too, in profile menu › **My Credentials**. Click **Add a credential**,
choose the type, fill in the fields (including photos of the front and back of a card) and click
**Submit**. Set **Visible to** on each system credential card. Operators do the same — see
**[My credentials](/operators/credentials)**.

---

## Who can do this

| Action | Who |
|---|---|
| See other people's credentials | **Credentials › View** |
| Verify credentials, choose credential columns | **Credentials › Edit** |
| Enable system credentials, create custom credentials | Administrator role |

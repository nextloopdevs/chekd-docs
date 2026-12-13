---
title: Team members
description: Invite colleagues to your CHEKD account, give them a user role and manage their accounts.
---

# Team members

Team members are the people in your organisation who use CHEKD to run things: managing locations,
equipment, forms, faults and settings. Each team member has a **user role** that decides what they can
see and do.

People who carry out work at your sites with their own CHEKD account are **operators**, not team
members. See **[Operators](/team/workforce/operators)**.

> New to CHEKD? Start with **[How CHEKD works](/team/getting-started/how-chekd-works)**.

## Where to find it

**App › Workforce › Users**

---

## The team list

| Column | Description |
|---|---|
| **User** | Name, email and telephone |
| **Created** | When the team member was added |
| **Last Seen** | When they last used CHEKD |
| **User Role** | Their role. See **[User roles](/team/workforce/user-roles)** |
| **Action** | Profile, edit, password and delete |

Use **Search** to find someone by name or email.

You can also show credential details as extra columns — for example a CSCS card's expiry date or
verification status. Click **Credential Columns**, tick the details you want and click **Save**. Your
choice applies to everyone in your organisation. See **[Credentials](/team/workforce/credentials)**.

---

## Inviting team members

You can invite several people at once.

1. Click **Invite Users**.
2. For each person, enter their **Name**, **Email** and **User Role**.
3. Click **Add Another User** to add more rows.
4. Click **Invite Users**.

Each person receives an invitation email. They click the link, check their name, add a telephone
number, choose a password and click **Accept & Log In**. See
**[Logging in](/team/getting-started/logging-in#accepting-an-invitation)**.

Good to know:

- Until someone accepts, they cannot log in and do not appear in the team list.
- Inviting someone who has not accepted yet simply sends them a fresh invitation.
- Your plan sets how many team members you can have. If a batch of invitations would take you over
  the limit, none of them are sent and CHEKD tells you why.

## Editing a team member

In the **Action** column, click **Edit User**. You can change their **Name**, **Email**, **Telephone**
and **User Role**, then click **Update**. The account owner's role cannot be changed.

To limit a team member to particular locations, make them a manager of those locations. See
**[Location managers](/team/locations/locations#location-managers)**.

## Setting a team member's password

In the **Action** column, choose **Update Password**, enter the new password twice and click **Update**.
Let the team member know their new password.

## Viewing a team member's profile

Click **Profile** to see the team member's stats (if they have shared them with you) and any
credentials they have shared with your organisation.

## Deleting a team member

In the **Action** column, choose **Delete User** and confirm. They can no longer log in.

You cannot delete the account owner, or yourself.

---

## Who can do this

Permissions are set in **System › Account › User Roles › Users**.

| Action | Permission needed |
|---|---|
| See the team list and profiles | **View** |
| Invite, edit, set passwords, delete | **Manage** |
| Choose credential columns | **Credentials › Edit** |

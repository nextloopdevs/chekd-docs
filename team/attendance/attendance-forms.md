---
title: Attendance sign-in form
description: Set up the sign-in form and the QR code people scan to sign in and out at a location.
---

# Attendance sign-in form

Attendance records who is on site. Each location has a sign-in screen showing a QR code. People scan it
with their phone, fill in your sign-in form, and are signed in. When they leave, they scan again and tap
**Sign Out**.

> Attendance is part of your plan. If you do not see **Attendance** in the menu, see
> **[Subscription and billing](/team/account/subscription-and-billing)**.

## Where to find it

**Modules › Attendance › Forms**

---

## Setting up the sign-in form

Your organisation has one sign-in form, used at every location.

1. Open **Modules › Attendance › Forms**.
2. Add any questions you want people to answer when they sign in, such as "Company" or
   "Have you read the site induction?". See **[Form builder](/team/forms/form-builder)**. You do not
   need to ask for the person's name — CHEKD takes it from their profile.
3. Choose the settings:

| Setting | Description |
|---|---|
| **Require Signature** | **Yes** to ask people to sign on screen |
| **Require Selfie** | **Yes** to ask people to take a selfie with their phone's front camera |
| **Message to display on QR code page (optional)** | Text shown on the sign-in screen, such as "Scan to sign in. All visitors must report to the site office." |

4. Click **Save Form**.

---

## The sign-in screen

Each location has its own sign-in screen, showing a QR code. Open it on a tablet or screen at the site
entrance.

1. Open **Locations**.
2. In the location's **Action** menu, click **Copy Attendance QR Code URL**.
3. Open the copied link in the browser of the screen at the site entrance.

The QR code changes every 30 seconds, so a photo of the code cannot be used to sign in from elsewhere.
Someone scanning an old code sees "QR code has expired" and is asked to scan the code on the screen.

---

## Signing in and out

1. Scan the QR code on the sign-in screen.
2. Log in, or sign up for a free account if this is the first time.
3. Answer the sign-in questions, sign and take a selfie if asked, and tap **Sign In**.
4. CHEKD confirms: "You have successfully signed in", with the time and location.
5. When leaving, scan the QR code again and tap **Sign Out**.

Someone who is already signed in at the location is shown **Sign Out** straight away.

### Who can sign in

| Person | Can sign in |
|---|---|
| Your team members | With the **Attendance › Create** permission |
| Operators linked to your organisation | Yes |
| Other CHEKD operators | Yes, unless you limit attendance to linked operators in **[General settings](/team/account/general-settings)**. If you do, they see "You are not registered with this organisation" |

If the location is archived, the sign-in screen shows "This resource is not currently available".

---

## Who can do this

Changing the sign-in form needs the **Attendance Form › Manage** permission, set in
**System › Account › User Roles**.

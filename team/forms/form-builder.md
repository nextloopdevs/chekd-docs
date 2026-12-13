---
title: Form builder
description: Build your own forms by dragging in fields — text, choices, photos, videos, files, signatures and more.
---

# Form builder

CHEKD uses one drag-and-drop form builder for all of its forms. You use it to build:

- **[Inspection forms](/team/inspections/inspection-forms)** — filled in when equipment is inspected
- **[Forms](/team/resources/resource-forms)** and **[form templates](/team/resources/form-templates)** — any other form your business uses
- **[Tracker forms](/team/trackers/tracker-forms)** — filled in for each item on a tracker
- **[Attendance forms](/team/attendance/attendance-forms)** — answered when people sign in at a location
- **[Custom credentials](/team/workforce/credentials)** — the details of a card or certificate

This page explains how the builder works and what each element does. Each form type's own page
explains how to create the form and where it is used.

---

## Using the builder

The builder has two parts: the list of **elements** on the right, and your **form** on the left.

1. Drag an element from the list onto your form, or click it to add it to the end.
2. Hover over a field and click the pencil icon to open its settings.
3. Drag fields up and down to reorder them.
4. Use the copy icon to duplicate a field, and the cross to remove it.
5. Click **Preview** to see the form as people will fill it in.
6. Click **Save Form** (or **Save Form Template**) to save.

### Field settings

Most fields have these settings:

| Setting | What it does |
|---|---|
| **Label** | The question or title people see |
| **Help Text** | Extra guidance shown with the field |
| **Required** | The form cannot be submitted until this field is answered |
| **Options** | For drop-downs, checkboxes and radio buttons: the choices. Click **+** to add one |

---

## The elements

| Element | What people do |
|---|---|
| **Header** | Nothing — a heading to split the form into sections |
| **Paragraph** | Nothing — a block of explanatory text |
| **Text Field** | Type a short answer |
| **Text Area** | Type a longer answer |
| **Number** | Enter a number |
| **Date Field** | Pick a date |
| **Select** | Choose one answer from a drop-down list |
| **Checkbox Group** | Tick one or more answers |
| **Radio Group** | Choose one answer from a list |
| **File Upload** | Upload one or more files |
| **Attach Photos** | Take or upload photos (see below) |
| **Video** | Upload a video (see below) |
| **Signature** | Sign on screen with a finger or mouse |
| **URL** | Nothing — shows a link you enter in the field's **Link URL** setting |
| **Youtube Video** | Nothing — shows a YouTube video you enter in the field's **Youtube URL** setting |

Not every element is available in every builder:

| Builder | Special elements | Not available |
|---|---|---|
| Inspection forms | Attach Photos, Video | Signature, URL, Youtube Video. Only one **File Upload** field per form. The inspection form always ends with its own signature and safety question |
| Forms and form templates | Signature, URL, Youtube Video, Attach Photos, Video, scoring | — |
| Tracker forms | Signature, Attach Photos, Video, File Upload, **Clonable** fields | URL, Youtube Video |
| Attendance forms | Text, number, choices only | Photos, video, files, signature |
| Custom credentials | Credential number, issue date, expiry date, front photo, back photo | Photos, video, files, signature |

### Attach Photos

People can add several photos to one field. The **Custom Photo Name** setting (on by default for new
fields) gives each photo its own name box, such as "Front door" or "Boiler serial plate". With it on, a
photo cannot be saved without a name. The name appears under the photo everywhere — on the completed
form, in PDF reports and in downloads — and the photo file is renamed to match.

### Video

People give the video a title and upload one **mp4** clip of up to **500MB**. Completed forms show a
video player; PDF reports show the title with a **View Video** link.

The Video element is switched on for your account by CHEKD — contact CHEKD to use it. If video is not enabled for your account, existing video
fields are shown in the builder with a warning and are hidden from people filling in the form.

### Scoring (forms and form templates)

Scoring turns answers into a score and an overall percentage, which is useful for audits.

1. Tick **Enable scoring on this form**, choose the rating scale (for example 1 to 10) and a label
   (for example "Rating").
2. On each question to be rated, tick **Enable Scoring**.

People filling in the form must pick a rating for each scored question. The submission shows each
question's rating (for example "8/10") and an overall score percentage, on screen and in the PDF.

### Clonable fields (tracker forms)

Tick **Clonable (users can add more)** on a tracker form field to give it an **Add Another** button,
so people can record as many defects, readings, photos or signatures as the job needs. Added rows are
numbered — "Defect (2)", "Defect (3)" — and can be deleted.

**Added Copies Are Required** (on by default) decides whether added rows must be filled in before the
form can be saved. It is separate from the field's own **Required** setting.

---

## Changing a form that is already in use

You can edit a form at any time. Changes apply to forms filled in from then on. Forms already
submitted keep the answers they were given.

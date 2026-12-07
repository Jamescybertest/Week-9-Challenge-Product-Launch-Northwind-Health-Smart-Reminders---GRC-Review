# Week-9-Challenge-Product-Launch-Northwind-Health-Smart-Reminders-GRC-Review

## Introduction

Northwind Health wants to launch Smart Reminders, a feature that predicts which patients might miss their appointments and sends them text reminders. In this challenge, as a GRC Analyst, I was tasked with reviewing what patient data Northwind plans to share with PredictAI, what could go wrong, and what needs to be in place before the feature launches.

## Deliverables

### 1. Data Review

### 2. Top Five Risks

### 3. Launch Conditions

### 4. Five Questions for PredictAI

### 5. Note to the Head of Product


### 1. Data Review

These decisions apply to the file Northwind sends to PredictAI.

| Field | Decision | Reason |
|---|---|---|
| Patient name | **Remove** | Use a random reference # and Northwind will match each score to the right customer internally. |
| Date of birth | **Remove** | Product hasn’t shown that age improves predictions. |
| Mobile number | **Remove** | Northwind needs it to send the text. PredictAI doesn't, only scores appointments. |
| appointment date and time | **Keep** | Need for Prediction and doesn't reveal personal information. |
| Clinic name | **Remove** | Leave it out of the initial export. If testing shows that knowing the clinic helps, try a clinic code. like Clinic 001 |
| Appointment type | **Remove** | It can reveal why the patient is seeking care. Test a duration band if visit length is the information Product needs. |
| Clinician notes | **Remove** | Free text notes can contain names and private health details even after the name and birth date fields are removed. |

**What’s missing?** Test whether booking lead time (how far in advance the appointment was booked) and recent attendance history improve predictions before adding either to the export.

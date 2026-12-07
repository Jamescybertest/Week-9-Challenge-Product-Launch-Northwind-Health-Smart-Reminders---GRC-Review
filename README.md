# Week-9-Challenge-Product-Launch-Northwind-Health-Smart-Reminders-GRC-Review

## Introduction

Northwind Health wants to launch Smart Reminders, a feature that predicts which patients might miss their appointments and sends them text reminders. In this challenge, as a GRC Analyst, I was tasked with reviewing what patient data Northwind plans to share with PredictAI, what could go wrong, and what needs to be in place before the feature launches.

#### Go with conditions. Launch a limited pilot on 15 January if all pre launch conditions are met and follow up within 90 days for the rest of the conditions. If there are pre launch conditions that are not met, delay the pilot for further explanation

## Deliverables

1. Data Review
2. Top Five Risks
3. Launch Conditions
4. Five Questions for PredictAI
5. Note to the Head of Product

### Deliverable 1. Data Review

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


### Deliverable 2. Top Five Risks

| Number | Risk statement | Ranking |
|---|---|---|
| 1 | MIssing BAA Northwind could send protected patient data to PredictAI without a Business Associate Agreement in place, this creates HIPAA compliance risk and possible consequences under its clinic contracts. | **High** |
| 2 | PredictAI could use identifiable patient records to improve a shared model which goes beyond the intended purpose of scoring. This widens possible Data Breach exposure | **High** |
| 3 | Hight data Retention period, An attacker who breaches PredictAI could link named patients to sensitive appointment types, and keeping records for 24 months could increase the number exposed. | **High** |
| 4 | Someone who reads the draft text on a lock screen could learn why Maria is visiting the clinic because the message includes her name and the reason for the visit hence revealing exposing patients personal life. | **High** |
| 5 | The untested scoring cutoff could leave patients likely to miss appointments without a Smart Reminder which reduces the desired outcome of preventing potential no shows. | **Medium** |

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
| 1 | Missing BAA Northwind could send protected patient data to PredictAI without a Business Associate Agreement in place, this creates HIPAA compliance risk and possible consequences under its clinic contracts. | **High** |
| 2 | PredictAI could use identifiable patient records to improve a shared model which goes beyond the intended purpose of scoring. This widens possible Data Breach exposure | **High** |
| 3 | High data Retention period, An attacker who breaches PredictAI could link named patients to sensitive appointment types, and keeping records for 24 months could increase the number exposed. | **High** |
| 4 | Someone who reads the draft text on a lock screen could learn why Maria is visiting the clinic because the message includes her name and the reason for the visit hence revealing exposing patients personal life. | **High** |
| 5 | The untested scoring cutoff could leave patients likely to miss appointments without a Smart Reminder which reduces the desired outcome of preventing potential no shows. | **Medium** |

### Deliverable 3. Launch Conditions

#### Must be true before 15 January 2027

| # | **Launch condition** | **Owner** |
|---|---|---|
| 1 | **Sign the Business Associate Agreement (BAA) and check clinic contracts.** Legal confirms that Northwind and PredictAI have both signed the BAA, that it covers Smart Reminders, and and each pilot clinic’s contract allows PredictAI to receive patient data for appointment scoring. Legal also confirms any required clinic approvals are in place. | Legal |
| 2 | **Limit how PredictAI uses and keeps patient data.** Legal confirms that the signed terms allow PredictAI to use patient data only to score appointments, prohibit PredictAI from using it to train models, and require PredictAI to delete the data within 30 days of scoring. | Legal |
| 3 | **Test the export.** Run the actual export process with fictional patient records and checks that only approved fields and values are included. If unapproved details appear, fix the export and retest before sending real data. | Engineering |
| 4 | **Check PredictAI’s safeguards.** Security verifies that only authorized PredictAI staff can access the patient records they need for their jobs. Any serious access issue must be fixed and retested before launch. | Security |
| 5 | **Use a different reminder text.** Replace the original draft message and check how it appears on a lock screen. The text keeps Maria’s first name and leaves out the clinic name, appointment time, and reason for the visit.<br><br>Hi Maria, You have an appointment at Eastside Clinic tomorrow at 9:30. Reply C to confirm. | Product |
| 6 | **Test the scoring rule.** Use past appointments to check how many patients who missed their visits scored above 70 and how many patients who showed up would also have qualified for a text. Use the results to decide whether to keep the cutoff for the pilot. | Analytics |

#### Within 90 days after launch

| **#** | **Launch condition** | **Owner** |
|---|---|---|
| 7 | **Check whether Smart Reminders reduce no shows.** Compare missed appointment rates for similar groups with and without Smart Reminders. Both groups continue whatever reminder process their clinic already uses, if any. | Analytics |
| 8 | **Follow up on PredictAI’s SOC 2 Type II report.** Review the report if it’s available. If it’s still pending, review recent evidence that PredictAI’s safeguards are working. Fix any serious gaps before adding more clinics. | Security |
### Deliverable 4. Five Questions for PredictAI

| # | Question | Evidence |
|---|---|---|
| 1 | Can you provide Business Associate Agreement and contract terms that limit our patient data to appointment scoring and prohibit model training? | Draft agreement and the relevant contract clauses. |
| 2 | Provide a list of support staff in the US and India who can access patient data and why they need it? | A recent access review showing permissions and approvals. |
| 3 | What is your Retention period for appointment files and backups, and when they’re deleted? | Retention settings and recent deletion test results. |
| 4 | Can you share your March 2026 SOC 2 Type I report so we can check whether it covers the service we’ll use? | The report and its scope. |
| 5 | Can you show how many patients who missed their appointments and how many who showed up scored above 70, using only the fields we plan to send? | Test results showing the counts for both groups. |


### Deliverable 5. Note to the Head of Product

**My recommendation is to go ahead with a limited pilot on 15 January 2027 if the launch conditions are met.** Before we send any patient data, we need a signed agreement with PredictAI that limits how it uses the data and how long it keeps it. We also need to verify PredictAI’s safeguards, check that the export contains only approved fields, and test the scoring cutoff. The reminder should direct patients to their portal for details.

If any of these checks are still open on 15 January 2027, we should delay the pilot and request further explanation. Within 90 days of launch, we’ll check whether Smart Reminders reduced missed appointments.

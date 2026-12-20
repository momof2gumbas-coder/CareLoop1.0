# CareLoop | Personal Health Management App

**App starting page** — [Open CareLoop](https://momof2gumbas-coder.github.io/CareLoop1.0/launch.html)  
**Source code** — [CareLoop1.0 on GitHub](https://github.com/momof2gumbas-coder/CareLoop1.0)  
**Code walkthrough** — [Beginner code guide](CareLoop-Code-Guide.md)  
**Future plans** — [CareLoop roadmap](CareLoop-Roadmap.md)

## Overview

CareLoop is a personal health management prototype with an initial focus on diabetes. It brings glucose readings, medication information, and symptom notes together and demonstrates sharing a patient summary. It uses synthetic records from the SMART Health IT R4 sandbox.

## Key Features

- Glucose readings, manual entry, and a trend chart
- Medication dosage display and local dose logging
- Prescriber-provided insulin instructions when available in the record
- Local copies of sliding-scale instructions
- Symptom tracking
- Daily in-app medication reminders
- Prototype glucose-limit and medication warnings
- An IPS-style patient summary and SMART Health Link with a QR code

## Launch Instructions

1. Open the [CareLoop starting page](https://momof2gumbas-coder.github.io/CareLoop1.0/launch.html) in a browser with internet access.
2. Use the SMART Health IT R4 **patient standalone** flow. The sample picker requires no separate launcher, account password, or configuration entry.
3. Select **Browse sample patients**. Allow pop-ups if the patient browser does not open.
4. Choose a synthetic patient and submit the selection. Complete any sign-in or approval screen SMART shows.
5. Look for **My Health Record** and the patient identity box. The glucose, medication, and symptom sections should appear. Available data varies by patient.
6. Enter a synthetic glucose value and select **Save reading**. It appears with a **Manual entry** source and stays in this browser.
7. Under **Medication**, review available instructions. Use **Add a medication locally** if needed. Expand **Log dose or save sliding-scale instructions** to enter the dose taken, unit, and time.
8. Expand **My International Patient Summary** and select **Create SMART Health Link**. Open the viewer or scan the QR code. If sharing is disabled, read the record warning. External demo services must be available.
9. To demonstrate a glucose notice, open **Glucose alert settings**, enter test limits in the same unit as your synthetic reading, and save a reading outside those limits. Turn the limits off afterward.
10. In the medication dose panel, add a daily reminder for the current minute. Keep the page open to see it. Logging another dose on the same date prompts a review of the earlier log.

## Requirement 1 — App Purpose and Features

CareLoop helps patients view glucose and medication information and keep symptom notes. Compared with the SMART Patient App starter, it adds a focused dashboard, glucose trend, manual readings, local medication and symptom entries, dose logging, reminder settings, prototype warnings, a patient identity box, and the CareLoop visual design. It retains the patient summary and Health Link workflow.

### Insulin Sliding-Scale Instructions

The PCP, endocrinologist, or other authorized prescriber supplies the patient's individualized sliding scale with the prescription. CareLoop displays available `MedicationRequest.dosageInstruction` text, patient instructions, additional instructions, and recorded dose quantities or ranges. The requester and order date appear when supplied. CareLoop does not infer a sliding scale from a dose range.

The dose panel allows a local copy of instructions supplied by the prescriber. It is labelled unverified, stays in the browser, and does not change the prescription or shared summary. If instructions are missing or unclear, contact the prescriber. CareLoop does not calculate insulin doses.

This prototype has read-only FHIR access and cannot prescribe or send orders. A future prescribing workflow would need authorized clinician review, a complete individualized plan, and a validated way to write and exchange the order.

See the [FHIR MedicationRequest](https://hl7.org/fhir/R4/medicationrequest.html) and [Dosage](https://hl7.org/fhir/R4/dosage.html) definitions.

## Requirement 2 — FHIR Data Retrieval and Use

After authorization, `loadPatientRecord` in `index.html` uses the patient context from the SMART client. The patient ID connects the following requests to the selected record.

| Resource | Example request | How CareLoop uses it |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Shows the name and available identity details. |
| Condition | `GET Condition?patient={id}` | Lists health conditions in the summary. |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Lists returned allergy and intolerance records and checks for possible exact matches. |
| MedicationRequest | `GET MedicationRequest?patient={id}` | Shows medication requests and available dose instructions. |
| Immunization | `GET Immunization?patient={id}` | Lists immunization records in the summary. |
| Observation | `GET Observation?patient={id}` | Identifies glucose readings for the chart and lists other results. |

The `search` function adds `_count=100` and follows up to ten pages on the same FHIR server. It warns if pages remain or cannot be loaded. The SMART client sends the authorized requests.

## Requirement 3 — SMART on FHIR Authorization and Settings

- **Launch type** — Patient standalone. The user opens `launch.html`, selects a sample patient, and the page builds a SMART Health IT R4 simulator issuer URL for that patient.
- **FHIR server / iss** — `https://launch.smarthealthit.org/v/r4/sim/{encoded-options}/fhir`. The encoded options include the selected patient ID. `launch.html` also accepts an `iss` supplied in the URL for a SMART launcher.
- **Client ID** — `my_web_app` identifies the public sandbox client. It is a public identifier.
- **Redirect URI** — `index.html`, resolved relative to `launch.html`. For this site the full address is `https://momof2gumbas-coder.github.io/CareLoop1.0/index.html`. A registered deployment must use the exact redirect URI allowed by its authorization server.
- **Scopes** — `launch/patient` requests patient context. `openid` and `fhirUser` request identity information. `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, and `patient/Observation.read` request read access to those resource types. The server decides what access to grant.

`FHIR.oauth2.authorize()` in `launch.html` uses the issuer to discover the SMART authorization configuration and redirects the browser to authorize. The server returns an authorization code and state to `index.html`. `FHIR.oauth2.ready()` completes the exchange for an access token when needed and returns the client used for FHIR requests. The JavaScript client uses PKCE when supported by default. The selected patient ID is available through `client.patient.id`. CareLoop uses the `fhirclient` JavaScript library for these steps.

## Requirement 4 — Accurate and Understandable Health Information

The dashboard labels the source and time of a glucose reading and shows a trend for readings with the same unit. Glucose matching relies on the word “glucose” in observation text or coding labels and can miss other codes. Missing fields and empty searches do not establish that a patient has no conditions or allergies.

If a search fails or remains incomplete, the page identifies the limitation. Sharing is disabled when a search is unavailable or partial. Medication instructions may be missing or incomplete in the source record. Confirm them with the care team.

## Requirement 5 — Privacy, Security, and Responsible Development

**Use synthetic sandbox data only. Do not enter real patient information.** The prototype requests read access. Manual readings, locally added medications, dose logs, sliding-scale instructions, symptom notes, reminder schedules, and glucose limits stay in browser local storage and do not update a medical record.

### Reminders and Clinical Warning Prototype

- Daily medication reminders appear in the app during the scheduled minute while the signed-in page is open. A suspended browser may delay or miss them. They do not confirm a dose was taken or run as background notifications.
- Optional glucose notices compare the latest timestamped reading from the last 15 minutes with limits entered from the care team's plan. Units must match exactly. There are no default limits, automatic unit conversions, continuous monitoring, or emergency notifications.
- Medication warnings look for exact code or text matches to recorded allergies and ask for review when another dose is logged on the same date. These checks can miss allergies, interactions, duplicate prescriptions, and other risks. They have not been clinically validated.

These features are demonstrations and must not be relied on for clinical care. Real use requires clinical, privacy, security, and regulatory review and testing. See the [NIDDK low blood glucose information](https://www.niddk.nih.gov/health-information/diabetes/overview/preventing-problems/low-blood-glucose-hypoglycemia) and [FDA discussion of clinical decision support](https://www.fda.gov/medical-devices/digital-health-center-excellence/step-6-software-function-intended-provide-clinical-decision-support).

The public client ID is in the source. Passwords, access tokens, management tokens, and private keys must never be committed or shown in recordings. The SMART library manages authorization state in the browser. Sign out clears session storage, while local notes remain in the browser. The Health Link contains its decryption key, so treat the full link and QR code as private.

## Requirement 6 — Kill the Clipboard: Patient Summary and SMART Health Links

CareLoop is patient facing. In **My International Patient Summary**, the app organizes available FHIR information into a document Bundle, encrypts it in the browser, and uploads the encrypted file to a public demo hosting service. It creates a SMART Health Link and QR code for a compatible viewer to retrieve and decrypt the summary. A patient can choose to share this with a care team to reduce repeated entry of information.

Local glucose readings, manually added medications, dose logs, sliding-scale notes, symptom notes, and reminder settings are excluded from the shared summary. Sharing is a demonstration and depends on external services. It does not send information directly to a clinician.

The QR code contains the viewer link and its decryption key. The hosted file contains the encrypted summary. A receiving system would need its own import and clinical review workflow. CareLoop does not import data into an electronic health record or reconcile medications and allergies. The document is an IPS-style demonstration and has not been validated for full IPS conformance.

The [HL7 SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) explains the sharing format. The demonstration does not configure a passcode or expiration.

## Project Files and Setup

The app uses `index.html`, `launch.html`, `health.html`, and `.nojekyll` at the repository root. To publish, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Open the Pages address shown by GitHub and append `/launch.html`.

## Beginner Code Guide

The [CareLoop code guide](CareLoop-Code-Guide.md) explains the main functions and provides a walkthrough of sign-in, data retrieval, medication logging, alerts, and sharing.

## Future Roadmap

Planned additions include blood pressure, hydration, nutrition, activity, and care coordination tools. See the [CareLoop roadmap](CareLoop-Roadmap.md) for the proposed phases. These additions are not available in the current app.



# CareLoop | Personal Health Management App

**App starting page** — [Open CareLoop](https://momof2gumbas-coder.github.io/CareLoop1.0/launch.html)  
**Source code** — [CareLoop1.0 on GitHub](https://github.com/momof2gumbas-coder/CareLoop1.0)  
**Code walkthrough** — [Beginner code guide](CareLoop-Code-Guide.md)  
**Future plans** — [CareLoop roadmap](CareLoop-Roadmap.md)

CareLoop is a personal health management prototype with an initial focus on diabetes. It brings glucose readings, medication information, and symptom notes together and demonstrates sharing a patient summary. It uses synthetic records from the SMART Health IT R4 sandbox.

## Launch instructions

1. Open the [CareLoop starting page](https://momof2gumbas-coder.github.io/CareLoop1.0/launch.html) in a browser with internet access.
2. Use the SMART Health IT R4 **patient standalone** flow. No separate launcher, account password, or configuration entry is needed for the sample picker.
3. Select **Browse sample patients**. Allow pop-ups if the patient browser does not open.
4. Choose a synthetic patient in the SMART browser and submit the selection. Complete any sign-in or approval screen that SMART shows.
5. Look for **My Health Record** and the patient identity box. The glucose, medication, and symptom sections should appear. Available data varies by patient.
6. To try a feature even if the record has no glucose readings, enter a synthetic value such as 100 mg/dL and select **Save reading**. The reading appears with a **Manual entry** source and stays in this browser.
7. Under **Medication**, review the prescribed instructions when available. Use **Add a medication locally** if needed. Expand **Log dose or save sliding-scale instructions** to enter the dose actually taken, its unit, and the time. You may also save the clinician-provided sliding-scale instructions locally.
8. To try sharing, expand **My International Patient Summary**, select **Create SMART Health Link**, and open the viewer or scan the QR code. If sharing is disabled, read the record warning. The external demo service must be available.
9. To demonstrate alerts with synthetic data, open **Glucose alert settings**, enter test limits in the same unit as your test reading, and save a manual reading outside those limits. Turn the limits off afterward.
10. Under **Medication**, expand the dose panel and add a daily reminder for the current minute. Keep the page open to see the reminder. Logging another dose on the same date prompts you to review the earlier log.

### Insulin sliding-scale instructions

The PCP, endocrinologist, or other authorized prescriber supplies the patient's individualized sliding scale with the prescription. In FHIR R4, CareLoop displays available `MedicationRequest.dosageInstruction` text, patient instructions, additional instructions, and recorded dose quantities or ranges. The requester and order date appear when supplied. CareLoop does not infer a sliding scale from a dose range.

The dose panel also allows a local copy of instructions supplied by the prescriber. It is labelled unverified, stays in the browser, and does not change the prescription or shared summary. If instructions are missing or unclear, contact the prescriber. CareLoop does not calculate an insulin dose.

This prototype has read-only FHIR access and cannot prescribe or send orders. A future prescribing workflow would need authorized clinician review, a complete individualized plan, and a validated way to write and exchange the order.

See the [FHIR MedicationRequest](https://hl7.org/fhir/R4/medicationrequest.html) and [Dosage](https://hl7.org/fhir/R4/dosage.html) definitions.

## Requirement 1 — Working app and purpose

CareLoop is intended for patients who want a simple view of glucose and medication information and a place to note symptoms. Compared with the SMART Patient App starter, this version adds a focused dashboard, a glucose trend, manual glucose entry, local dose and symptom notes, a patient identity box, and the CareLoop visual design. Medication requests show available dosage instructions. Patients can record the dose taken and save prescribed sliding-scale instructions locally. CareLoop does not calculate or recommend insulin doses. It retains the patient summary and Health Link workflow.

## Requirement 2 — FHIR retrieval and use

After authorization, `loadPatientRecord` in `index.html` uses the patient context from the SMART client. The patient ID connects the following requests to the selected record.

| Resource | Example request | How CareLoop uses it |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Shows the name and available identity details. |
| Condition | `GET Condition?patient={id}` | Lists health conditions in the summary. |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Lists returned allergy and intolerance records. |
| MedicationRequest | `GET MedicationRequest?patient={id}` | Shows medication requests and available dose instructions. |
| Immunization | `GET Immunization?patient={id}` | Lists immunization records in the summary. |
| Observation | `GET Observation?patient={id}` | Identifies glucose readings for the chart and lists other results. |

The `search` function adds `_count=100` to searches and follows up to ten pages on the same FHIR server. It warns if pages remain or cannot be loaded. The SMART client sends the authorized requests.

## Requirement 3 — SMART workflow and settings

- **Launch type** — Patient standalone. The user opens `launch.html`, selects a sample patient, and the page builds a SMART Health IT R4 simulator issuer URL for that patient.
- **FHIR server / iss** — `https://launch.smarthealthit.org/v/r4/sim/{encoded-options}/fhir`. The encoded options include the selected patient ID. `launch.html` also accepts an `iss` supplied in the URL for a SMART launcher.
- **Client ID** — `my_web_app` identifies the public sandbox client. It is a public identifier, not a password or access token.
- **Redirect URI** — `index.html`, resolved relative to `launch.html`. For the published site this is `https://momof2gumbas-coder.github.io/CareLoop1.0/index.html`. A registered deployment must use the exact redirect URI allowed by its authorization server.
- **Scopes** — `launch/patient` requests patient context. `openid` and `fhirUser` request identity information. `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, and `patient/Observation.read` request read access to the respective resource types. The server decides what access to grant.

`FHIR.oauth2.authorize()` in `launch.html` uses the issuer to discover the SMART authorization configuration and redirects the browser to authorize. The server returns an authorization code and state to `index.html`. `FHIR.oauth2.ready()` completes the exchange for an access token when needed and returns the client used for FHIR requests. The JavaScript client uses PKCE when supported by default. The selected patient ID is available through `client.patient.id`. CareLoop uses the `fhirclient` JavaScript library for these steps.

## Requirement 4 — Accurate and understandable information

The dashboard labels the source and time of a glucose reading and shows a trend for readings with the same unit. Glucose matching currently relies on the word “glucose” in the observation text or coding display. It can miss other codes. Missing fields and empty searches do not establish that a patient has no conditions or allergies. If a search fails, the page identifies the unavailable resource. If a search remains incomplete, it identifies the partial result. Sharing is disabled when a search is unavailable or partial. Medication instructions may be missing or incomplete in the source record. Confirm them with the care team.

## Requirement 5 — Responsible development

**Use synthetic sandbox data only. Do not enter real patient information.** The prototype requests read access. Manual readings, locally added medications, dose logs, sliding-scale instructions, symptom notes, reminder schedules, and glucose limits stay in browser local storage and do not update a medical record. Sliding-scale instructions are entered by the user from the prescribed plan. CareLoop does not calculate doses or check drug interactions.

### Reminders and clinical warning prototype

- Daily medication reminders appear in the app during the scheduled minute while the signed-in page is open. A suspended browser may delay or miss them. They do not confirm a dose was taken or run as background notifications.
- Optional glucose notices compare the latest timestamped reading from the last 15 minutes with limits entered from the care team's plan. The units must match exactly. There are no default limits, automatic unit conversions, continuous monitoring, or emergency notifications.
- Medication warnings look for exact code or text matches to recorded allergies and ask for review when another dose is logged on the same date. These checks can miss allergies, interactions, duplicate prescriptions, and other risks. They have not been clinically validated.

These features are demonstrations and must not be relied on for clinical care. Real use requires clinical, privacy, security, and regulatory review and testing. See the [NIDDK low blood glucose information](https://www.niddk.nih.gov/health-information/diabetes/overview/preventing-problems/low-blood-glucose-hypoglycemia) and [FDA discussion of clinical decision support](https://www.fda.gov/medical-devices/digital-health-center-excellence/step-6-software-function-intended-provide-clinical-decision-support).

The public client ID is in the source. Passwords, access tokens, management tokens, and private keys must never be committed or shown in recordings. The SMART library manages authorization state in the browser. Sign out clears session storage, while local notes remain in the browser. The Health Link contains its decryption key, so treat the full link and QR code as private.

## Requirement 6 — Kill the Clipboard

CareLoop is patient facing. In **My International Patient Summary**, the app organizes available FHIR information into a document Bundle, encrypts it in the browser, and uploads the encrypted file to a public demo hosting service. It creates a SMART Health Link and QR code for a compatible viewer to retrieve and decrypt the summary. A patient can choose to share this with a care team to reduce repeated entry of information. Local glucose, dose, and symptom notes are excluded. Sharing is a demonstration and depends on the external services; it does not send information directly to a clinician.

The QR code contains the viewer link and its decryption key. The hosted file contains the encrypted summary. A receiving system would need its own import and clinical review workflow. CareLoop does not import data into an electronic health record or reconcile medications and allergies. The document is an IPS-style demonstration and has not been validated for full IPS conformance.

The [HL7 SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) explains the sharing format. The demonstration does not configure a passcode or expiration.

## Project files and setup

The app uses `index.html`, `launch.html`, `health.html`, and `.nojekyll` at the repository root. The code guide provides a longer walkthrough. To publish, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Open the Pages address shown by GitHub and append `/launch.html`.

## Future roadmap

Planned additions include blood pressure, hydration, nutrition, activity, and care coordination tools. See the [CareLoop roadmap](CareLoop-Roadmap.md) for the proposed phases. These additions are not available in the current app.




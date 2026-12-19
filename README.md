# CareLoop | Diabetes Focused Health Management App

**App starting page** — [Open CareLoop](https://momof2gumbas-coder.github.io/CareLoop1.0/launch.html)  
**Source code** — [CareLoop1.0 on GitHub](https://github.com/momof2gumbas-coder/CareLoop1.0)  
**Code walkthrough** — [Beginner code guide](CareLoop-Code-Guide.md)

CareLoop is a learning prototype for patients managing diabetes. It brings glucose readings, medication information, and symptom notes together and demonstrates sharing a patient summary. It uses synthetic records from the SMART Health IT R4 sandbox.

## Launch instructions

1. Open the [CareLoop starting page](https://momof2gumbas-coder.github.io/CareLoop1.0/launch.html) in a browser with internet access.
2. Use the SMART Health IT R4 **patient standalone** flow. No separate launcher, account password, or configuration entry is needed for the sample picker.
3. Select **Browse sample patients**. Allow pop-ups if the patient browser does not open.
4. Choose a synthetic patient in the SMART browser and submit the selection. Complete any sign-in or approval screen that SMART shows.
5. Look for **My Health Record** and the patient identity box. The glucose, medication, and symptom sections should appear. Available data varies by patient.
6. To try a feature even if the record has no glucose readings, enter a synthetic value such as 100 mg/dL and select **Save reading**. The reading appears with a **Manual entry** source and stays in this browser.
7. To try sharing, expand **My International Patient Summary**, select **Create SMART Health Link**, and open the resulting link or scan the QR code with a compatible viewer. The external demo service must be available.

## Requirement 1 — Working app and purpose

CareLoop is intended for patients who want a simple view of glucose and medication information and a place to note symptoms. Compared with the SMART Patient App starter, this version adds a focused dashboard, a glucose trend, manual glucose entry, local dose and symptom notes, a patient identity box, and the CareLoop visual design. It retains the patient summary and Health Link workflow.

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

The `search` function adds `_count=100` to searches. The app displays the returned page and warns if the server indicates more pages. The SMART client sends the authorized requests.

## Requirement 3 — SMART workflow and settings

- **Launch type** — Patient standalone. The user opens `launch.html`, selects a sample patient, and the page builds a SMART Health IT R4 simulator issuer URL for that patient.
- **FHIR server / iss** — `https://launch.smarthealthit.org/v/r4/sim/{encoded-options}/fhir`. The encoded options include the selected patient ID. `launch.html` also accepts an `iss` supplied in the URL for a SMART launcher.
- **Client ID** — `my_web_app` identifies the public sandbox client. It is a public identifier, not a password or access token.
- **Redirect URI** — `index.html`, resolved relative to `launch.html`. For the published site this is `https://momof2gumbas-coder.github.io/CareLoop1.0/index.html`. A registered deployment must use the exact redirect URI allowed by its authorization server.
- **Scopes** — `launch/patient` requests patient context. `openid` and `fhirUser` request identity information. `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, and `patient/Observation.read` request read access to the respective resource types. The server decides what access to grant.

`FHIR.oauth2.authorize()` in `launch.html` uses the issuer to discover the SMART authorization configuration and redirects the browser to authorize. The server returns an authorization code and state to `index.html`. `FHIR.oauth2.ready()` completes the exchange for an access token when needed and returns the client used for FHIR requests. The JavaScript client uses PKCE when supported by default. The selected patient ID is available through `client.patient.id`. CareLoop uses the `fhirclient` JavaScript library for these steps.

## Requirement 4 — Accurate and understandable information

The dashboard labels the source and time of a glucose reading and shows a trend for readings with the same unit. Glucose matching currently relies on the word “glucose” in the observation text or coding display. It can miss other codes. Missing fields and empty searches do not establish that a patient has no conditions or allergies. If a search fails, the page identifies the unavailable resource. If a search has more pages, it identifies the partial result. Sharing is disabled when a search is unavailable or partial.

## Requirement 5 — Responsible development

**Use synthetic sandbox data only. Do not enter real patient information.** The prototype requests read access. Manual readings, dose notes, and symptom notes stay in browser local storage and do not update a medical record. The app has no clinical alerts, device connection, or clinician messaging.

The public client ID is in the source. Passwords, access tokens, management tokens, and private keys must never be committed or shown in recordings. The SMART library manages authorization state in the browser. Sign out clears session storage, while local notes remain in the browser. The Health Link contains its decryption key, so treat the full link and QR code as private.

## Requirement 6 — Kill the Clipboard

CareLoop is patient facing. In **My International Patient Summary**, the app organizes available FHIR information into a document Bundle, encrypts it in the browser, and uploads the encrypted file to a public demo hosting service. It creates a SMART Health Link and QR code for a compatible viewer to retrieve and decrypt the summary. A patient can choose to share this with a care team to reduce repeated entry of information. Local glucose, dose, and symptom notes are excluded. Sharing is a demonstration and depends on the external services; it does not send information directly to a clinician.

The QR code contains the viewer link and its decryption key. The hosted file contains the encrypted summary. A receiving system would need its own import and clinical review workflow. CareLoop does not import data into an electronic health record or reconcile medications and allergies. The document is an IPS-style demonstration and has not been validated for full IPS conformance.

The [HL7 SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) explains the sharing format. The demonstration does not configure a passcode or expiration.

## Project files and setup

The app uses `index.html`, `launch.html`, `health.html`, and `.nojekyll` at the repository root. The code guide provides a longer walkthrough. To publish, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Open the Pages address shown by GitHub and append `/launch.html`.

## Further development

Blood pressure, hydration, nutrition, activity, goals, care team, appointments, messaging, time in range, and device monitoring are future ideas. The current prototype has no write access to a medical record.



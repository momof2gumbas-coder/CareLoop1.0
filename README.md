# CareLoop Version 1.0

CareLoop is a patient-facing diabetes management application developed using SMART on FHIR standards. The app connects to the SMART Health IT R4 sandbox to retrieve patient data and focuses on three core features in its first version: glucose monitoring, medication management, and symptom tracking.

This version is for learning with the SMART sandbox's synthetic patient records. It is not ready for real patient information or clinical use.

What this version does

- Signs in to the SMART Health IT R4 sandbox.
- Reads patient information, conditions, medication requests, and observations from the sandbox record.
- Shows the patient's name prominently with available birth date, recorded gender, and country so the patient can confirm the record.
- Shows recent glucose observations when the record contains them, along with a simple trend view.
- Lets you add manual glucose readings, record that you took a listed medication, and record symptoms.
- Shows an International Patient Summary with patient, conditions, allergies, medications, immunizations, and observations.
- Creates a SMART Health Link by encrypting the summary in the browser, uploading the encrypted file to the public SHL demo service, and displaying a  scannable QR code.
- Lists future features separately so the patient screen stays focused.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The CareLoop dashboard, patient-record reader, International Patient Summary, and SMART Health Link feature. |
| `launch.html` | CareLoop branded, patient standalone launch/sign-in page. 
| `health.html` | CareLoop branded static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions about first version and how to sign in. |

## Publish and verify

1. Keep index.html, launch.html, and .nojekyll in the top level of this repository.
2. In GitHub, open Settings → Pages.
3. Under Build and deployment, select Deploy from a branch.
4. Choose the main branch and the / (root) folder, then save.
5. After GitHub Pages finishes publishing, open your site address followed by /launch.html.
6. On the CareLoop sign-in page, select **Browse sample patients** and sign in with a sample patient.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

The **Create SMART Health Link** button encrypts the International Patient Summary in the browser and uploads the encrypted file to the public SHL demo service. The link contains the key needed to open that summary. Keep the link private; anyone who has it can view the shared summary. Use this sharing feature with synthetic sandbox data only.

Sample Data Notes

- Sandbox patients may not have glucose observations or active medication requests. The app shows an empty state when data is missing; manual glucose readings can still be entered.
- Glucose observations are identified by the word “glucose” in their FHIR code display. A clinic may use different codes, so a future integration may need to map additional codes.
- A manual reading is shown with the record readings but remains local to the current browser and patient session.
- A medication marked “Log dose” is a personal note. It does not update the prescription or notify anyone.
- The International Patient Summary and SMART Health Link use the FHIR resources available from the sandbox. Manual readings and locally saved notes are not added to the shared summary.
- The patient identity box follows the Diabetes App document's request to make the name prominent and ask the user to review the record. Because this version has read-only FHIR access, it does not show an Edit control or change official demographics; it tells the user to contact their provider to correct the record.
- The source document's glucose and blood-pressure escalation thresholds and clinician notification ideas are design guidance only. This first version does not evaluate medical thresholds, send real-time reports, connect a Dexcom G7, or trigger emergency actions.
- The app uses the sketch's emphasis on a glanceable glucose screen and quick logging. Your newer priority moves symptom tracking into this first version and keeps blood pressure, hydration, nutrition, activity, goals, care team, appointments, clinician messaging, time-in-range, and device management for later.

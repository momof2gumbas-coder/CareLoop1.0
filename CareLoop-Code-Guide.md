# CareLoop beginner code guide

This guide walks through the main parts of CareLoop. Use your editor's Find command to locate the names below. Line numbers can change as you edit the files.

## 1. Page structure and appearance

In each HTML file, `<head>` contains the page settings and libraries. The `<style>` section defines the colors and layout. The `<body>` contains the visible headings, cards, buttons, and forms.

In `index.html`, look for `--ocean` and `--lime` to find the button and logo colors. The `glucose-form` collects a manual reading. The `symptom-form` collects a symptom, severity, and note. The expandable `ips-summary` contains the summary and sharing controls.

## 2. Start sign-in in launch.html

1. The Browse sample patients button calls `choosePatient`.
2. `window.open` opens the SMART patient browser. The message handler checks the website and window before accepting the selected patient ID.
3. `signInAs` optionally looks up a name for the status message. The dashboard's record retrieval still requires SMART authorization.
4. `authorize` builds the simulator issuer address and calls `FHIR.oauth2.authorize`. The settings include the public client ID, requested scopes, and `index.html` as the return page.
5. The SMART client library directs the browser through authorization. If authorization fails, the page displays an error.

## 3. Finish sign-in in index.html

1. The page checks the URL for an authorization response.
2. `FHIR.oauth2.ready()` completes the SMART return flow and supplies a client.
3. `loadPatientRecord` gets the patient ID from the client and requests the Patient and related resources.
4. `search` builds a request such as `Observation?patient={id}&_count=100`. It records whether the request failed or returned a link to another page.
5. `showApp` displays the record. A warning appears if some information could not be retrieved or more pages exist. Sharing is disabled in that case.

## 4. Display and save information

- `isGlucose` looks for glucose in the observation's code text and coding labels.
- `renderGlucose` combines matching record readings with local entries, sorts them by time, and calls `drawChart` for readings with the same unit.
- `renderMedications` displays medication requests and their available dosage instructions.
- `medicationPanel` lets the user record the dose taken, unit, and time, or save prescribed sliding-scale instructions. The medication form can also add a local medication. These entries stay in browser storage. The app does not calculate an insulin dose.
- `dosageText` displays available FHIR dosage text, patient instructions, supplemental instructions, and recorded quantities or ranges. The dashboard separates the medication request from a locally entered copy of a sliding scale. CareLoop cannot create or change prescriptions.
- `reminderControls` saves daily reminder times. `checkReminders` displays a reminder during the scheduled minute while the signed-in page is open.
- `checkGlucoseAlert` compares a recent reading with the user's entered limits when units match. `possibleAllergyMatch` checks exact recorded codes or names. Dose logging prompts for review if a dose was already logged on the same date. These checks are unvalidated and can miss risks.
- The form handlers save manual readings and symptoms through `saveLocal`. `getLocal` reads browser storage using a key based on the patient ID.
- `fillList` displays returned summary items and distinguishes an unavailable request from an empty result.

## 5. Create a Health Link

1. `ipsBundle` gathers the available FHIR resources and builds a document Bundle.
2. `createHealthLink` generates a random key and uses the JOSE library to encrypt the summary in the browser.
3. The function requests a location from the public demo service and uploads the encrypted file.
4. It builds a viewer link containing the key. `drawQr` turns the link into a QR code.

The link and QR code can open the shared summary. Use synthetic data only and keep the link private. Local notes are excluded from the summary.

## 6. Practice explaining the flow

Open `launch.html` on the published site, choose a sample patient, and complete SMART sign-in. Show the dashboard, add a synthetic manual reading, and explain where it is saved. Open the summary and demonstrate creating and viewing a Health Link if the demo services are available.

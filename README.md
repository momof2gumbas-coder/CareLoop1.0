# CareLoop | Diabetes Focused Health Management App

[Beginner code guide](CareLoop-Code-Guide.md)

## 🌟 Highlights

- Review glucose observations and a simple trend from a synthetic patient record.
- Record manual glucose readings, medication dose notes, and symptoms in the browser.
- View an International Patient Summary (IPS) assembled from available FHIR data.
- Create a SMART Health Link and QR code to share an encrypted summary.
- Choose a sample patient from the full SMART patient browser.
- Explore a CareLoop design with ocean-blue and green colors and a lime infinity emblem.

## ℹ️ Overview

CareLoop is a learning prototype for a diabetes focused health management app. It focuses on glucose monitoring, medication management, and symptom tracking. It also demonstrates how a patient-facing app can use SMART on FHIR to read health information from the SMART Health IT R4 sandbox.

The project is being developed by an allied health professional with 15 years of experience who is learning to code. The goal is to connect real care needs with a first version that is simple to demonstrate and improve.

New to the code? Start with the [CareLoop beginner code guide](CareLoop-Code-Guide.md).

### ✍️ Author

CareLoop is created by [momof2gumbas-coder](https://github.com/momof2gumbas-coder), an allied health professional and beginning coder.

## 🚀 Usage

1. Open the published site at `/launch.html`.
2. Select **Browse sample patients**. If no new window appears, allow pop-ups for the site.
3. In the SMART patient-browser window, choose a synthetic sample patient and submit the selection.
4. Complete any SMART sign-in step shown. CareLoop returns to `index.html` and loads the information that the sample record makes available.
5. Review the glucose, medication, and symptom areas. Expand the International Patient Summary section to create a SMART Health Link.

The sample-patient browser and any authorization pages are hosted by SMART Health IT, so their branding is controlled by SMART. Creating a Health Link does not automatically send it to a clinician; the patient chooses whether to share it.

## ⬇️ Installation and publishing

CareLoop is a static website, so there is no software package to install. You need a modern browser and an internet connection. SMART sign-in requires the app to be hosted; opening the HTML files directly from your computer may not work.

### Publish with GitHub Pages

1. Put `index.html`, `launch.html`, `health.html`, and `.nojekyll` in the top level of your GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. After GitHub Pages finishes publishing, open your site address followed by `/launch.html`.

The page loads the SMART FHIR client and other browser libraries from public CDNs, so it needs internet access.

## 🧾 What the app reads and creates

After SMART sign-in, the app requests read access to selected FHIR resources: Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation. The resources available depend on the selected sandbox patient.

For a SMART Health Link, CareLoop organizes available record information into an IPS document Bundle, encrypts it in the browser, and uploads the encrypted file to a public demo hosting service. It then displays a link and QR code. The key needed to open the summary is part of the link, so keep the complete link private. Manual readings and other local notes are not included in the IPS or Health Link.

## ⚠️ Prototype limitations and privacy

**Use synthetic sandbox records only. Do not enter real patient information. CareLoop is for learning and demonstration, not clinical use.**

- Manual glucose readings, medication dose notes, and symptom notes are stored in the current browser. They are not sent to a medical record or shared with a clinician.
- The app currently requests read access. Sending a manual reading to a medical record would require a compatible health system, write permission, and additional safeguards.
- A sample patient may not have glucose observations or active medication requests. An empty state means CareLoop did not find matching data in that record; it does not establish that the patient has none.
- Glucose matching currently looks for “glucose” in the observation's display text. Health systems may use other coding labels, so some valid readings could be missed.
- The app does not connect to Dexcom, send medication reminders or medical alerts, update prescriptions, or provide clinician messaging.
- The public demo hosting service and external SMART services must be available for the corresponding features to work.

## 📂 Project files

| File | Purpose |
| --- | --- |
| `index.html` | Dashboard, FHIR record reader, glucose/medication/symptom features, IPS, and SMART Health Link creation. |
| `launch.html` | CareLoop sign-in page and full SMART sample-patient selection flow. |
| `health.html` | Simple GitHub Pages hosting check. |
| `.nojekyll` | Tells GitHub Pages to publish the files as-is. |
| `CareLoop-Code-Guide.md` | Beginner walkthrough of the app's code and the changes from the original pages. |

## 🔭 Future ideas

Later versions may explore blood-pressure monitoring, water intake, meal planning, exercise, goals, a care-team directory, appointment reminders, clinician messaging, time-in-range analytics, and device monitoring. These are planned ideas, not features in this first version.

## 💭 Feedback and contributing

This is a beginner learning project. Suggestions and bug reports are welcome through the repository's [Issues](https://github.com/momof2gumbas-coder/FHIR12345/issues) page. Do not include real patient information in an issue, screenshot, or example.

## 📚 Background


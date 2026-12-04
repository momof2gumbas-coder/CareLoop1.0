# CareLoop

CareLoop is a patient-facing diabetes management application developed using SMART on FHIR standards. The app connects to the SMART Health IT R4 sandbox to retrieve patient data and focuses on three core features in its first version: glucose monitoring, medication management, and symptom tracking.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | CareLoop Dashboard and OAuth redirect target. Shows an International Patient Summary, provides local forms for manual glucose, medication, symptom notes, and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions about first version and how to sign in. |

## Publish and verify

1. Keep index.html, launch.html, and .nojekyll in the top level of this repository.
2. In GitHub, open Settings → Pages.
3. Under Build and deployment, select Deploy from a branch.
4. Choose the main branch and the / (root) folder, then save.
5. After GitHub Pages finishes publishing, open the sign-in page:
   https://momof2gumbas-coder.github.io/FHIR12345/launch.html
6. Sign in using a sample patient in the SMART sandbox. The sandbox returns you to index.html.
   
| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

The dashboard reads whatever matching data the selected sample patient has. Some sandbox patients may not have glucose observations or medication requests.

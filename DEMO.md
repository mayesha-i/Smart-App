# My ED Buddy recording guide

## Test the branch before merging

Download the ZIP from the feature/my-ed-buddy branch on GitHub and extract it. In the directory containing index.html, run `python3 -m http.server 8000 --bind 127.0.0.1` and visit http://127.0.0.1:8000/. On Windows use `py -m http.server 8000 --bind 127.0.0.1`. This serves static files locally. Use a current browser with internet access. Opening the file directly skips the web origin needed by SMART. The public GitHub Pages site still uses the published branch.

Before recording, try two synthetic patients. Choose one with several prescriptions and results and another with sparse data. Close unrelated tabs. Keep the address bar, browser storage, network headers, authorization codes, token responses and the full QR out of the saved video. Blur the QR in editing after scanning it. Do not show real records.

## Suggested four-minute walkthrough

### 1. Purpose and working app · 0:00–0:35

Show the start page, click **Sign in to sandbox**, select a synthetic patient, then show the patient card and expanded allergies and medications.

> My ED Buddy helps patients review their history while checking in at an emergency department. Remembering doses and reactions can be difficult under stress. I adapted the starter summary and QR sharing for that conversation. I put allergies and prescriptions first, added procedures, devices and reports, and organized key measurements by date.

### 2. SMART settings and access · 0:35–1:15

Show launch.html at launchOptions and FHIR.oauth2.authorize. In index.html show start and search. Show source code only during this step.

> This is a patient-standalone SMART R4 launch. The simulator selects a patient. The public client uses my_web_app, the sandbox issuer and a relative index.html callback. launch/patient requests patient context. openid and fhirUser request identity information. The patient read scopes request access to specific resource types. After the redirect, FHIR.oauth2.ready completes authorization. The library uses the access token for the FHIR requests. I read the selected patient and check that the ID matches the authorized context.

### 3. FHIR data in use · 1:15–2:05

Open one of each section available. Show search, describe, readings and pressure in index.html. Compare a returned field with the corresponding screen label. For network evidence, show only the filtered request names and statuses.

> The app reads Patient by ID. It searches AllergyIntolerance for reactions, MedicationRequest for prescriptions, Condition for problems, Immunization for vaccines, and Procedure for history. Device identifies equipment. DeviceUseStatement describes recorded use. DiagnosticReport can supply a conclusion. Observation supplies measurements. Each search uses the selected patient and follows all result pages. We never write to the FHIR chart.

Example requests with a placeholder ID

- GET Patient/{id}
- GET MedicationRequest?patient={id}
- GET DeviceUseStatement?subject=Patient/{id}
- GET Observation?patient={id}&code=http://loinc.org|8302-2,... (shown decoded and abbreviated)

The exact scope string is in launch.html. Device use is requested separately so device names can be matched to usage records.

### 4. Accuracy and limitations · 2:05–2:45

Show a measurement, its units and date, and an empty section or missing field. Open reports. If needed, sign out and choose the sparse synthetic patient.

> I select the latest height, HDL and LDL by effective date or issue date. I prefer the latest blood pressure panel and read its two components. Separate values must have matching timestamps. A missing value displays as Not recorded. A zero count means this search found no matching records. Unavailable means retrieval failed. Neither establishes that a patient has no allergies. Prescriptions do not establish current use, and a report may have no conclusion. Patients and clinicians still need to confirm the history.

LOINC codes are 8302-2 for height, 85354-9 for the pressure panel, 8480-6 and 8462-4 for its components, 2085-9 for HDL and 13457-7 for LDL. An older panel takes priority over separate readings. Selected measurements and report summaries are not a complete diagnostic history.

### 5. Responsible development · 2:45–3:15

Show the consent screen and explain the sharing boundary before checking the box.

> This classroom demonstration uses synthetic data only. A static public client cannot protect an embedded client secret. I do not put credentials in source code or show tokens in this recording. The summary can contain clinical fields beyond the visible labels. Browser storage, third-party scripts and public demo infrastructure make this unsuitable for real patient data. The record can be incomplete or out of date.

### 6. Kill the Clipboard · 3:15–4:00

Review the included sections, consent and select **Create QR code**. Scan the QR with a second device or use **Open shared summary**. Confirm that the viewer actually displays the same sample patient and compare one medication or result. Close the viewer, return and sign out.

> The app builds an IPS-style FHIR document with a Composition, Patient and selected resources. It encrypts a snapshot in my browser using a random key and uploads ciphertext to the public SMART Health Link demo host. The viewer receives the key through the link fragment. Anyone holding the link can read the snapshot. Closing it or signing out does not revoke access. This could reduce repeated typing during intake, but it does not automatically import data into an ED chart.

This is an educational document, without formal IPS conformance validation. The external viewer may support only some sections. If the host or viewer is unavailable, show the actual error and retry before claiming a successful exchange.

## Final checks

- Sign in again after scope changes. Confirm name, gender, birth date and age against the selected patient.
- Expand all sections. Check dates, statuses and dosage instructions. Check all four measurements or their missing states.
- Try a sparse record and a phone-width screen. Confirm keyboard navigation and sign-out.
- To simulate a failed search locally, block requests matching *Observation?* in browser developer tools, reload and confirm identity and other sections remain. Remove the block afterwards.
- Verify that no upload happens before consent. Test scanning and opening the shared summary. Record only the synthetic demonstration.

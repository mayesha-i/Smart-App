# My ED Buddy

### A patient-facing SMART on FHIR application for emergency department visits

**Break the Code | Fall 2026 Credential Submission**

[Launch My ED Buddy](https://mayesha-i.github.io/Smart-App/) · [View Source Code](https://github.com/mayesha-i/Smart-App) · [Health Check](https://mayesha-i.github.io/Smart-App/health.html)

---

## Overview

Imagine arriving at an emergency department (ED) during a stressful situation and being asked to recall the names of your medications, their dosages, your allergies and your medical history.

For many patients, remembering this information accurately can be difficult, particularly when they are experiencing pain, anxiety or illness.

**My ED Buddy** is designed to help patients access, review and share their health information during emergency department visits.

The application retrieves health information from a SMART on FHIR R4 sandbox and organizes it into a patient-friendly emergency health summary. Patients can also generate a QR code to share their information with a healthcare provider.

The goal is to support better communication, reduce repetitive information collection and help patients participate in their care.

> **Educational use only:** My ED Buddy is a prototype that uses synthetic patient data. It is not intended for real patient information, medical advice or clinical decision-making.

---

## Table of contents

- [Launch instructions](#launch-instructions)
- [Requirement 1: Working app and clear purpose](#requirement-1-working-app-and-clear-purpose)
- [Requirement 2: FHIR data retrieval and use](#requirement-2-fhir-data-retrieval-and-use)
- [Requirement 3: SMART workflow and settings](#requirement-3-smart-workflow-and-settings)
- [Requirement 4: Accurate and understandable information](#requirement-4-accurate-and-understandable-information)
- [Requirement 5: Responsible development](#requirement-5-responsible-development)
- [Requirement 6: Kill the Clipboard](#requirement-6-kill-the-clipboard)
- [Technical implementation](#technical-implementation)
- [Future improvements](#future-improvements)
- [Acknowledgements and references](#acknowledgements-and-references)

---

## Launch instructions

### Application details

| Setting | Value |
|---|---|
| Application | My ED Buddy |
| Starting URL | https://mayesha-i.github.io/Smart-App/ |
| Sandbox | SMART Health IT Sandbox |
| FHIR version | R4 |
| Launch mode | Patient Standalone Launch |
| Client ID | `my_web_app` |
| Redirect URI | `https://mayesha-i.github.io/Smart-App/index.html` |
| Hosting | GitHub Pages |
| Data | Synthetic patient records |

### How to launch the application

1. Open [My ED Buddy](https://mayesha-i.github.io/Smart-App/) in a modern web browser.
2. Select **Sign in to sandbox**.
3. The application will redirect you to the SMART Health IT sandbox.
4. On the **Patient Login** screen, select a synthetic patient from the dropdown menu.
5. Leave the demonstration password as provided by the sandbox. Do not enter a personal password.
6. Select **Login**.
7. On the **Authorize App Launch** screen, review the requested permissions.
8. Select **Approve**.
9. The browser will redirect you to My ED Buddy.
10. Allow the application to retrieve and display the selected patient's health information.

No installation, manual client registration, personal account or separate SMART Launcher configuration is required for this demonstration.

The sandbox configuration is already included in `launch.html`.

### What a successful launch should display

After successful authorization, the application displays the selected patient's emergency health summary.

The summary includes:

- Name, gender, birth date and age
- Allergies and intolerances
- Medications
- Problem list
- Recent results
- Diagnostic reports
- Procedure history
- Medical devices
- Device use history
- Immunizations
- A **Share my record** button

The information displayed depends on the selected synthetic patient's available records.

Select individual sections to expand or collapse them.

### Suggested demonstration patient

**Mr. Bret Abdul Hayes** was successfully tested during development and demonstrated medication history and patient information.

Other synthetic patients may provide different combinations of clinical information. Sandbox records and availability may change over time.

### How to sign out

Select **Sign out** in the upper-right corner of the application.

The application clears its browser session and returns to the signed-out page. You can then select another synthetic patient.

### Troubleshooting

| Issue | Suggested action |
|---|---|
| The application does not open | Visit the [Health Check](https://mayesha-i.github.io/Smart-App/health.html) page to confirm that GitHub Pages is serving the site. |
| Authorization fails | Return to the starting URL and sign in again. |
| A section contains no records | Select another synthetic patient or review the empty-state message. |
| A section displays “Unavailable” | The request may have failed or access may be restricted. Try signing in again. |
| QR code creation fails | Check the internet connection and availability of the external demonstration service. |

---

## Requirement 1: Working app and clear purpose

### Intended users

My ED Buddy is designed for patients visiting an emergency department who need to communicate their medical history to healthcare professionals.

The application may be particularly helpful for patients who:

- Take multiple medications.
- Have several chronic medical conditions.
- Have medication allergies or intolerances.
- Have difficulty remembering medical terminology.
- Experience stress when communicating their health history.
- Frequently repeat health information during healthcare visits.

### The problem

During emergency department registration and assessment, patients are frequently asked to provide information that may already exist in their electronic health records.

Patients may struggle to recall medication names, dosages, previous procedures or allergies accurately.

Repeated information collection can also contribute to patient frustration and administrative workload.

### The proposed solution

My ED Buddy brings relevant information together in one accessible health summary.

Patients can:

- Review their personal and medical information.
- Identify recorded allergies and medications.
- Review medical conditions and previous procedures.
- Access selected diagnostic measurements.
- Review immunization and medical device information.
- Share a health summary using a SMART Health Link and QR code.

The application is intended to support conversations between patients and healthcare professionals.

### Improvements beyond the starter application

The original starter application provided SMART authentication, basic health information retrieval, patient summary generation and QR-based sharing.

My ED Buddy builds on that foundation by introducing a dedicated emergency department use case.

| Starter application | My ED Buddy improvements |
|---|---|
| General patient summary | Emergency department-focused health summary |
| Basic page layout | Responsive, patient-friendly interface |
| Basic clinical information lists | Expandable sections with record counts |
| General health information | Prioritized allergy and medication information |
| Basic observation display | Selected measurements with dates, units and recent values |
| Limited clinical categories | Additional procedures, diagnostic reports and medical device information |
| Basic sharing workflow | Consent confirmation and privacy information before sharing |
| Limited distinction between missing information and failed requests | Separate empty, missing and unavailable states |

The main improvement is the way health information is organized and presented to help patients prepare for an emergency department conversation.

---

## Requirement 2: FHIR data retrieval and use

### What is FHIR?

Fast Healthcare Interoperability Resources (FHIR) is a healthcare data exchange standard developed by HL7.

FHIR organizes healthcare information into standardized data structures called resources.

For example, a patient's demographic information is represented by a `Patient` resource, while a blood pressure measurement can be represented by an `Observation` resource.

My ED Buddy uses **FHIR R4** and retrieves synthetic patient information from the SMART Health IT sandbox.

### FHIR resources used

The application retrieves ten FHIR resource types.

| FHIR resource | Information retrieved | How the application uses it |
|---|---|---|
| `Patient` | Name, gender and birth date | Displays patient identity and calculates age |
| `AllergyIntolerance` | Allergies, reactions and recorded severity | Helps patients communicate recorded allergies |
| `MedicationRequest` | Medication orders, dosage instructions and status | Displays prescription information |
| `Condition` | Diagnoses and clinical status | Creates the patient's problem list |
| `Observation` | Selected measurements, values, units and dates | Displays recent health measurements |
| `DiagnosticReport` | Report names, dates, status and conclusions | Provides available diagnostic report summaries |
| `Procedure` | Previous procedures, dates and status | Displays procedure history |
| `Device` | Device names, manufacturers and status | Identifies medical equipment associated with the patient |
| `DeviceUseStatement` | Recorded device use and timing | Provides additional device-use information |
| `Immunization` | Vaccine names, dates and status | Displays immunization history |

### How the correct patient's information is retrieved

Following successful SMART authorization, the application obtains the selected patient's identifier from the authorized FHIR client.

```javascript
const id = client.patient.id;
```

The application retrieves the patient's demographic information using:

```javascript
patient = await client.patient.read();
```

The returned patient identifier is checked against the authorized patient context.

The application then uses the same authorized patient identifier to search for related clinical resources.

For example, a medication search follows this structure:

```http
GET MedicationRequest?patient={patientId}
```

The patient identifier is obtained dynamically. It is not hardcoded into the application.

### FHIR requests

The following table illustrates the requests made by the application.

| Resource | Request pattern |
|---|---|
| Patient | `GET Patient/{patientId}` |
| Allergies | `GET AllergyIntolerance?patient={patientId}` |
| Medications | `GET MedicationRequest?patient={patientId}` |
| Conditions | `GET Condition?patient={patientId}` |
| Observations | `GET Observation?patient={patientId}&code={LOINC codes}` |
| Diagnostic reports | `GET DiagnosticReport?patient={patientId}` |
| Procedures | `GET Procedure?patient={patientId}` |
| Devices | `GET Device?patient={patientId}` |
| Device use | `GET DeviceUseStatement?subject=Patient/{patientId}` |
| Immunizations | `GET Immunization?patient={patientId}` |

These examples use placeholders to illustrate the request structure.

The application uses the authorized FHIR client to perform searches and follow additional result pages when available.

```javascript
const rows = await client.request({
  url: type + "?" + query,
  signal: AbortSignal.timeout(45000)
}, {
  flat: true,
  pageLimit: 0
});
```

The application checks returned patient or subject references and excludes unrelated records and records marked as entered in error.

### How the resources relate to one another

The `Patient` resource provides the central patient identity.

Other resources contain references identifying the patient to whom the information belongs.

For example:

- A `MedicationRequest` identifies the patient for whom medication was ordered.
- A `Condition` identifies the patient associated with a diagnosis.
- An `Observation` identifies the patient associated with a measurement.
- A `DeviceUseStatement` can reference both a patient and a medical device.

The application uses these relationships to organize information into a unified health summary.

### Selected observations and LOINC codes

LOINC is a standardized terminology used to identify health measurements and clinical observations.

My ED Buddy uses the following LOINC codes to retrieve selected measurements.

| Measurement | LOINC code |
|---|---|
| Height | `8302-2` |
| Blood pressure panel | `85354-9` |
| Systolic blood pressure | `8480-6` |
| Diastolic blood pressure | `8462-4` |
| HDL cholesterol | `2085-9` |
| LDL cholesterol | `13457-7` |

The application:

- Identifies requested observations using their LOINC codes.
- Selects the most recent available observation for each code.
- Uses `effectiveDateTime`, or `issued` when the effective date is unavailable.
- Reads measurement values and units from `valueQuantity`.
- Displays the associated date when available.

For blood pressure, the application prioritizes a blood pressure panel and reads the systolic and diastolic components.

When a panel is unavailable, separate systolic and diastolic observations can be combined when their timestamps match and their encounter information does not conflict.

An example display is `120/80 mmHg`.

### Relevant source code

The following functions are located in [index.html](./index.html).

| Function | Purpose |
|---|---|
| `start()` | Completes SMART authorization and initiates patient retrieval |
| `showPatient()` | Displays demographic information |
| `search()` | Requests and filters patient-specific FHIR resources |
| `describe()` | Converts clinical resource fields into readable information |
| `readings()` | Selects and displays recent measurements |
| `pressure()` | Processes blood pressure components and separate readings |
| `showList()` | Displays retrieved clinical records |

All FHIR interactions with the patient's chart are read-only.

---

## Requirement 3: SMART workflow and settings

### What is SMART on FHIR?

SMART on FHIR provides a standardized way for applications to request authorized access to healthcare information.

It combines FHIR data exchange with OAuth 2.0 authorization and, where requested, OpenID Connect identity information.

My ED Buddy uses the SMART JavaScript client library to manage the authorization process and make authenticated FHIR requests.

### SMART configuration

| Component | Configuration |
|---|---|
| Launch type | Patient standalone launch |
| FHIR version | R4 |
| Authorization framework | OAuth 2.0 |
| Authorization flow | Authorization Code Flow |
| Client type | Public browser-based client |
| Client ID | `my_web_app` |
| Client secret | None |
| Sandbox | SMART Health IT |
| Launch page | `launch.html` |
| Redirect page | `index.html` |
| JavaScript library | `fhirclient` version `3.0.1` |

### 3.1 Launch type

My ED Buddy uses a **patient standalone launch**.

The patient starts the application directly through its GitHub Pages URL and selects the sign-in option.

The application does not need to be launched from inside an electronic health record system.

The sandbox provides a simulated patient login and establishes the selected patient context during authorization.

The launch configuration is defined in [launch.html](./launch.html).

```javascript
var launchOptions = [
  3, "", "", "AUTO",
  0, 0, 0,
  "", "", "", "", "", "", "",
  0, 1, ""
];
```

The launch type value of `3` configures the SMART Health IT simulator for a patient standalone launch.

### 3.2 FHIR server base URL (iss)

The `iss` value identifies the FHIR server that the application intends to access.

My ED Buddy uses the SMART Health IT R4 sandbox.

The application constructs a simulator-specific FHIR server URL using the launch configuration.

```javascript
var sandboxIss = "https://launch.smarthealthit.org/v/r4/sim/"
  + btoa(JSON.stringify(launchOptions))
    .replace(/=+$/g, "")
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
  + "/fhir";
```

The resulting FHIR server base URL is:

```text
https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir
```

The encoded portion represents the public sandbox simulation settings.

The SMART client library uses the server's discovery information to identify its authorization and token endpoints.

SMART discovery is available through:

```text
{iss}/.well-known/smart-configuration
```

This allows the application to discover where authorization should begin and where an authorization code can be exchanged for an access token.

### 3.3 Client ID

The application uses the following public client identifier:

```javascript
clientId: "my_web_app"
```

The client ID identifies the application making the authorization request.

A client ID is a public identifier and can appear in the application source code.

It serves a different purpose from a client secret or access token.

| Item | Purpose |
|---|---|
| Client ID | Identifies the application |
| Client secret | A confidential credential used by clients capable of protecting it |
| Authorization code | A temporary code returned after authorization and exchanged for an access token |
| Access token | A credential used to make authorized API requests |

My ED Buddy runs entirely in the browser and does not embed a client secret.

The SMART Health IT sandbox supports this public-client demonstration configuration.

### 3.4 Requested scopes

Scopes describe the permissions an application requests.

My ED Buddy requests the following scopes:

```text
launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/Procedure.read patient/Device.read patient/DeviceUseStatement.read patient/DiagnosticReport.read
```

| Scope | Why it is requested |
|---|---|
| `launch/patient` | Requests the selected patient context during standalone authorization |
| `openid` | Requests OpenID Connect authentication information |
| `fhirUser` | Requests information identifying the authenticated user through a FHIR resource reference |
| `patient/Patient.read` | Reads patient demographic information |
| `patient/AllergyIntolerance.read` | Reads allergies and intolerances |
| `patient/Condition.read` | Reads recorded medical conditions |
| `patient/MedicationRequest.read` | Reads medication orders and prescription details |
| `patient/Immunization.read` | Reads immunization records |
| `patient/Observation.read` | Reads selected clinical measurements |
| `patient/Procedure.read` | Reads procedure history |
| `patient/Device.read` | Reads medical device records |
| `patient/DeviceUseStatement.read` | Reads recorded device-use information |
| `patient/DiagnosticReport.read` | Reads diagnostic reports |

The application uses patient-level read permissions and does not request permission to create, update or delete clinical records.

The authorization server determines which permissions are granted. Granted permissions may differ from requested permissions.

If access to a resource is denied, that section may be unavailable even when other sections load successfully.

The app uses the patient context provided during authorization to identify the selected patient. The requested identity scopes support authentication information, but the displayed demographics come from the `Patient` resource.

### 3.5 Redirect URI

The redirect URI identifies where the authorization server should return the browser after the authorization step.

The application specifies:

```javascript
redirectUri: "index.html"
```

The SMART client resolves this relative path to the deployed application URL.

```text
https://mayesha-i.github.io/Smart-App/index.html
```

The redirect URI must correspond to the URL permitted by the authorization server's client configuration.

This helps ensure that authorization responses are returned to the intended application.

### 3.6 Starting authorization — FHIR.oauth2.authorize()

Authorization begins in [launch.html](./launch.html).

The following configuration starts the SMART authorization process.

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/Procedure.read patient/Device.read patient/DeviceUseStatement.read patient/DiagnosticReport.read",
  redirectUri: "index.html",
  iss: sandboxIss
});
```

The SMART client library:

1. Identifies the FHIR server.
2. Discovers its SMART authorization configuration.
3. Prepares the authorization request.
4. Redirects the browser to the sandbox authorization server.
5. Allows the user to select a patient and approve access.

Following approval, the authorization server redirects the browser to `index.html` with a temporary authorization code and associated state information.

### 3.7 Completing authorization — FHIR.oauth2.ready()

Authorization is completed in [index.html](./index.html).

```javascript
client = await FHIR.oauth2.ready();
```

The SMART JavaScript client handles the authorization response, validates the stored authorization state and exchanges the authorization code for an access token when required.

The resulting FHIR client provides access to the authorized patient context and supports authenticated FHIR requests.

The application retrieves the selected patient using:

```javascript
patient = await client.patient.read();
```

It then uses `client.request()` to retrieve related clinical resources.

The SDK attaches the access token to authorized FHIR requests so the FHIR server can check the permissions associated with those requests.

### 3.8 Complete authorization workflow

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as My ED Buddy
    participant S as SMART Authorization Server
    participant F as FHIR Server

    P->>A: Select Sign in to sandbox
    A->>F: Discover SMART configuration
    F-->>A: Authorization and token endpoints
    A->>S: Start authorization
    S->>P: Request patient login and permission
    P->>S: Select patient and approve
    S-->>A: Redirect with authorization code
    A->>S: Exchange authorization code
    S-->>A: Access token and patient context
    A->>F: Request authorized patient information
    F-->>A: Return FHIR resources
    A-->>P: Display emergency health summary
```

This workflow allows the application to retrieve the selected patient's information through authorized access.

---

## Requirement 4: Accurate and understandable information

### Patient-friendly presentation

My ED Buddy organizes health information into clearly labelled sections that patients can expand and collapse.

The interface prioritizes allergies and medications because these are important topics during emergency department assessment.

Design features include:

- A mobile-friendly layout.
- Clearly labelled patient information.
- Readable typography and contrasting colours.
- Expandable clinical sections.
- Record counts where applicable.
- Measurement values displayed alongside their units.
- Dates associated with available clinical information.
- Visible loading, missing-data and error messages.

Clinical information is presented using available text descriptions where possible.

Some records may contain clinical terminology, codes or resource references when a readable description is unavailable.

### Handling missing or unavailable information

The application distinguishes between several different situations.

| Situation | Application behaviour |
|---|---|
| Information is loading | Displays a loading message |
| A specific value is missing | Displays “Not recorded” or a relevant missing-information message |
| A search returns no matching records | Displays an empty-state message |
| A resource request fails | Identifies the section as “Unavailable” |
| Authentication fails | Displays a sign-in error and an option to try again |
| One clinical section fails | Other successfully retrieved sections remain available |

### Why this distinction matters

An empty allergy section does not establish that a patient has no allergies.

It means that the application did not retrieve matching allergy records from the available data.

Similarly:

- A medication order does not confirm that the patient currently takes that medication.
- A missing medication dosage should not be guessed.
- A recorded medical device does not automatically establish current device use.
- A missing measurement does not establish a normal result.
- An unavailable diagnostic report does not establish that a test was never performed.

The application reminds patients that records may be incomplete or outdated and that medications and allergies should be confirmed with their healthcare team.

### Clinical information limitations

My ED Buddy displays selected information available through the sandbox.

It does not:

- Provide medical diagnoses.
- Recommend treatments.
- Interpret whether a laboratory result is normal or abnormal.
- Verify medication adherence.
- Guarantee that a health record is complete or current.
- Replace clinical assessment or medication reconciliation.

The application supports informed communication between patients and healthcare professionals.

---

## Requirement 5: Responsible development

### Synthetic patient data

My ED Buddy uses synthetic patient records from the SMART Health IT sandbox for educational and demonstration purposes.

Synthetic records provide realistic examples of healthcare information without requiring identifiable information from real patients.

No real patient information should be entered into this application or its demonstration sharing services.

### Protection of credentials and sensitive information

My ED Buddy is a public, browser-based application hosted on GitHub Pages.

The following practices support responsible credential handling:

- No client secret is embedded in the source code.
- No patient passwords are hardcoded into the application.
- Clinical access tokens are obtained through SMART authorization.
- The SMART JavaScript client manages authorization credentials at runtime.
- Patient identifiers are obtained from the authorized session.
- The application clears browser session storage during sign-out.
- Clinical records are retrieved using read-only FHIR requests.

The public client ID is included in the repository because it identifies the application and is not a confidential credential.

Access tokens, authorization codes, passwords, private keys and active sharing links must be kept out of public repositories, screenshots and submitted demonstration materials.

During a demonstration, browser storage, authorization responses and request headers should remain concealed.

### Data sharing and privacy

The sharing feature requires an explicit action and consent confirmation from the patient.

The application:

1. Creates a health summary from retrieved information.
2. Generates a random encryption key in the browser.
3. Encrypts the summary locally.
4. Uploads the encrypted content to an external demonstration service.
5. Creates a SMART Health Link containing the information needed to retrieve and decrypt the summary.
6. Generates a QR code representing the link.

The application's SMART access token is not used as the sharing credential or sent to the sharing service.

Anyone who obtains the complete sharing link or QR code may be able to access the shared information.

The application communicates this risk before creating a link.

### Current implementation limitations

| Limitation | Explanation |
|---|---|
| Synthetic environment | The application has been developed for educational sandbox use |
| Data completeness | Available information depends on the selected patient and server |
| Clinical validation | The application has not undergone formal clinical validation |
| Browser-based implementation | A browser application cannot securely store a confidential client secret |
| External dependencies | The application depends on the SMART sandbox, hosted libraries and external sharing services |
| Link access | Anyone with the complete sharing link may be able to read the snapshot |
| Link revocation | Signing out or closing the sharing window does not revoke an existing link |
| Data retention | The demonstration service does not provide a deletion guarantee through this application |
| Privacy and security | A formal privacy, security and regulatory assessment would be required before real-world deployment |
| Interoperability | Formal IPS conformance and compatibility with all receiving systems have not been established |

My ED Buddy is an educational prototype and should not be used with real patient information.

---

## Requirement 6: Kill the Clipboard

### How My ED Buddy supports Kill the Clipboard

The Kill the Clipboard initiative aims to reduce repetitive healthcare paperwork and manual information collection through digital health information sharing.

My ED Buddy supports this objective by giving patients access to their health information and a way to share a snapshot with a healthcare provider.

For example, a patient arriving at an emergency department may be asked to list medications, allergies, medical conditions and previous procedures.

Instead of relying entirely on memory or repeatedly transcribing the same information, the patient can present a digital summary for review.

### What information can be shared?

The application creates a summary using available patient information, including:

- Patient demographics
- Allergies and intolerances
- Medication orders
- Medical conditions
- Selected observations
- Diagnostic reports
- Procedures
- Medical devices
- Device-use records
- Immunizations

The sharing confirmation identifies included categories and unavailable sections.

The shared FHIR resources may contain additional clinical information beyond the fields displayed on the application's main screen.

### International Patient Summary (IPS)

The International Patient Summary provides a standardized approach to exchanging essential patient health information.

My ED Buddy builds an IPS-style FHIR R4 document using:

- A `Bundle` resource with a document type.
- A `Composition` resource that organizes the summary into sections.
- A `Patient` resource identifying the subject.
- Available clinical resources associated with the patient.
- References connecting document entries.

Unavailable or empty sections are identified in the document.

The summary follows an IPS-style structure but has not been formally validated against the complete IPS implementation guide.

### SMART Health Links and QR codes

SMART Health Links allow health information to be shared using a link that provides access to encrypted content.

My ED Buddy uses the following process:

```mermaid
flowchart TD
    A[Patient reviews emergency summary]
    B[Patient selects Share my record]
    C[Patient reviews information and confirms consent]
    D[Application builds FHIR document]
    E[Browser encrypts the document]
    F[Encrypted content uploaded to demo service]
    G[SMART Health Link generated]
    H[QR code displayed]
    I[Recipient opens compatible viewer]
    J[Viewer retrieves and decrypts the snapshot]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

The application uses AES-256-GCM encryption through the `jose` JavaScript library.

The encrypted document is hosted using the public SMART Health Link demonstration service.

The decryption key is included in the shared link payload within the viewer URL fragment.

The QR code provides a convenient way to transfer that link to another device.

### How to demonstrate sharing

1. Sign in to My ED Buddy using a synthetic patient.
2. Review the patient's health summary.
3. Select **Share my record**.
4. Review the included information and privacy notice.
5. Confirm that synthetic data is being used and consent to sharing.
6. Select **Create QR code**.
7. Scan the QR code using another device or select **Open shared summary**.
8. Review the information available in the external viewer.
9. Compare the recipient's view with the original patient summary.

The recipient's viewer is intended to retrieve and decrypt the shared snapshot without requiring access to the patient's original SMART session.

The information displayed depends on the availability and compatibility of the external viewer.

### How this reduces repeated data entry

| Traditional intake process | My ED Buddy workflow |
|---|---|
| Patient recalls medications from memory | Patient reviews recorded medication orders |
| Patient repeatedly lists medical conditions | Patient presents an organized health summary |
| Patient verbally recalls previous procedures | Patient accesses recorded procedure history |
| Information is repeatedly transcribed | A recipient can review available information digitally |

This approach has the potential to reduce repeated information collection, improve communication and support patient participation.

Healthcare professionals must still confirm the information with the patient.

The current application does not automatically import information into an emergency department's electronic health record.

### Current implementation and planned improvements

**Implemented**

- Patient access through SMART authorization.
- Retrieval of patient-specific FHIR resources.
- Organized emergency health summary.
- IPS-style document generation.
- Explicit consent before sharing.
- Browser-based encryption.
- SMART Health Link creation.
- QR code generation and external viewer access.

**Further validation and planned improvements**

- End-to-end testing across additional receiving systems.
- Formal IPS conformance validation.
- Configurable link expiration.
- Patient-controlled link revocation.
- More granular selection of information to share.
- Recipient authentication and access controls.
- Integration with clinical intake systems.

---

## Technical implementation

My ED Buddy is a static web application hosted on GitHub Pages.

The application uses standard web technologies and does not require a custom application backend, database or build process.

### Technologies and standards

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS | Responsive interface and visual presentation |
| JavaScript | Application logic and data processing |
| GitHub Pages | Static application hosting |
| SMART on FHIR | Authorized access to health information |
| OAuth 2.0 | Authorization-code and access-token workflow |
| OpenID Connect | Requested identity information |
| FHIR R4 | Standardized healthcare data exchange |
| LOINC | Identification of clinical measurements |
| IPS | Patient summary structure |
| SMART Health Links | Encrypted health information sharing |
| JSON Web Encryption | Encryption of the shared document |

### JavaScript libraries

| Library | Version | Purpose |
|---|---|---|
| `fhirclient` | 3.0.1 | SMART authorization and FHIR requests |
| `qrcodejs` | 1.0.0 | QR code generation |
| `jose` | 4.15.5 | JSON Web Encryption |

### Repository structure

| File | Purpose |
|---|---|
| [index.html](./index.html) | Patient interface, authorization completion, FHIR retrieval, summary generation and sharing |
| [launch.html](./launch.html) | SMART launch configuration and authorization initiation |
| [health.html](./health.html) | Static hosting health check |
| [DEMO.md](./DEMO.md) | Development testing and demonstration notes |
| `.nojekyll` | GitHub Pages static file configuration |
| `README.md` | Application documentation and credential requirements |

---

## Future improvements

Future development could include:

- Patient-selectable sharing categories.
- Medication reconciliation support.
- Improved translation of clinical terminology into everyday language.
- Multilingual support.
- Accessibility testing with assistive technologies.
- Secure link expiration and revocation.
- Validation against international interoperability standards.
- Integration with healthcare provider intake workflows.
- Usability testing with patients and emergency department professionals.

These improvements would require appropriate clinical, technical, privacy and security review before implementation in a real healthcare environment.

---

## Acknowledgements and references

My ED Buddy was developed as part of the **Break the Code Fall 2026 Credential** using the supplied SMART on FHIR starter application.

The project builds on the starter application's authorization, health summary and sharing functionality.

AI-assisted development tools, including OpenAI ChatGPT and Codex, were used to support application development, code refinement, interface design, testing and documentation.

### Standards and documentation

- [SMART Health IT](https://smarthealthit.org/)
- [SMART App Launcher](https://launch.smarthealthit.org/)
- [SMART App Launch Implementation Guide](https://hl7.org/fhir/smart-app-launch/)
- [SMART JavaScript Client Documentation](https://docs.smarthealthit.org/client-js/)
- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [FHIR R4 Resource Index](https://hl7.org/fhir/R4/resourcelist.html)
- [International Patient Summary Implementation Guide](https://hl7.org/fhir/uv/ips/)
- [SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)
- [LOINC](https://loinc.org/)

---

**My ED Buddy — Helping patients communicate their health history when it matters most.**

*Educational prototype | Synthetic patient data only | Break the Code Fall 2026*

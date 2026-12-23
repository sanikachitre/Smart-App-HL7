# My Health Summary: SMART on FHIR Patient App

A patient-facing demonstration app that brings information from a patient's electronic health record into one readable summary. It is designed for **synthetic patient data** in the SMART Health IT R4 sandbox.

The app retrieves the signed-in patient's demographics, conditions, allergies and intolerances, medication requests, immunizations, and observations. It organizes those records into patient-friendly sections and provides a result-type selector so users can focus on one kind of test or measurement.

> **Demonstration only:** This app is not a clinical product and must not be used to make healthcare decisions. The sandbox contains synthetic data. The summary can be incomplete, and medication requests do not establish which medicines a patient is currently taking.

## Live application and repository

- **Patient sign-in / starting URL:** https://sanikachitre.github.io/Smart-App-HL7/launch.html
- **Application URL:** https://sanikachitre.github.io/Smart-App-HL7/
- **Source repository:** https://github.com/sanikachitre/Smart-App-HL7
- **FHIR sandbox:** https://launch.smarthealthit.org/ (FHIR R4)

## Launch instructions for reviewers

1. Open the patient sign-in URL above.
2. The app starts a **standalone patient launch** against the SMART Health IT R4 sandbox.
3. Complete the sandbox's synthetic-patient sign-in/selection flow if prompted. Do not enter real patient information.
4. The sandbox redirects the browser to the app's index.html page after authorization.
5. The page loads the signed-in patient's record and displays the available sections.
6. Choose a test or measurement from **Choose a result** to filter the results section. Choose **All results** to return to the full list.
7. Use **Sign out** to leave the patient summary. To start a fresh session, reopen the sign-in URL.

A successful launch displays **My health summary**, patient details, and the available record sections. If a resource search is not supported or fails, that section displays an unavailable message rather than treating the failure as an empty clinical record.

## Files

| File | Purpose |
| --- | --- |
| index.html | Patient summary, OAuth redirect target, FHIR retrieval and rendering, result selector, and experimental sharing workflow. |
| launch.html | Starts the standalone SMART authorization workflow. |
| health.html | Static-hosting smoke check only; it does not test SMART authorization or FHIR access. |
| .nojekyll | GitHub Pages marker. |

## Requirement 1: Working app and clear purpose

**Intended user:** A patient who wants to view health information already available in an electronic health record.

**Problem addressed:** Relevant information can be spread across different record types and can be difficult for a patient to review in one place.

**What the app does:**

- Displays patient demographics from the authorized Patient resource.
- Organizes condition, allergy/intolerance, medication-request, immunization, and observation records into separate sections.
- Shows record counts and distinguishes an unavailable search from a search that returned no records.
- Presents medication requests as requests/orders, with a warning that they do not necessarily mean the medication is currently being taken.
- Sorts observations by date and provides a selector to filter by result type.

These patient-oriented sections, explanatory notes, summary counts, and result selector are the main improvements beyond a basic SMART launch or unmodified starter app.

## Requirement 2: FHIR data retrieval and use

The app connects to the **SMART Health IT FHIR R4 sandbox**. It uses the patient context established by SMART authorization and obtains the patient identifier from **client.patient.id**.

The app reads these resource types:

| FHIR resource | Scope requested | How the app uses it |
| --- | --- | --- |
| Patient | patient/Patient.read | Patient name, gender, and birth date. |
| Condition | patient/Condition.read | Health conditions recorded for the patient. |
| AllergyIntolerance | patient/AllergyIntolerance.read | Allergy and intolerance information. |
| MedicationRequest | patient/MedicationRequest.read | Medication requests/orders and available status, dosage instructions, and request date. |
| Immunization | patient/Immunization.read | Recorded vaccinations, dates, and statuses. |
| Observation | patient/Observation.read | Test results and measurements, including available coded names and values. |

In index.html, **loadSummary(client)** reads the authorized Patient resource and calls **searchResource(client, type, patientId)** for each clinical resource type. Each search uses a patient filter:

~~~text
<ResourceType>?patient=<authorized-patient-id>&_count=100
~~~

The **readPages(client, url, collected)** function follows FHIR Bundle next links to retrieve subsequent pages. The app renders the returned resources in the relevant patient section. It does not create, update, or delete FHIR resources.

## Requirement 3: SMART workflow and settings

The app uses the **fhirclient JavaScript library, version 3.0.1**, loaded from jsDelivr in the launch and application pages.

### Launch type

This is a **standalone patient launch**. The launch page requests the launch/patient scope, allowing the sandbox to establish patient context during sign-in. It is not an EHR-embedded launch.

### FHIR server base URL (iss)

In launch.html, the app constructs the SMART Health IT R4 sandbox FHIR base URL using the sandbox simulation launch URL and encoded launch options:

~~~js
var sandboxIss = "https://launch.smarthealthit.org/v/r4/sim/"
  + btoa(JSON.stringify(launchOptions)).replace(/=+$/g, "").replace(/\+/g, "-").replace(/\//g, "_")
  + "/fhir";
~~~

The iss value is passed to **FHIR.oauth2.authorize()**. The SMART client library uses the server's SMART discovery metadata to find the authorization and token endpoints. The app does not hard-code those endpoint URLs.

### Client ID

The app uses the public sandbox/demo client identifier:

~~~text
my_web_app
~~~

A client ID identifies the application during authorization. It is not a client secret and is not an access token. This is a browser-based public client; no client secret is embedded in the repository.

### Requested scopes

The scope string in launch.html is:

~~~text
launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read
~~~

- **launch/patient:** requests patient context for a standalone patient launch.
- **openid:** requests OpenID Connect identity functionality.
- **fhirUser:** requests the FHIR user identity context.
- **patient/Patient.read:** permits reading the patient resource in the authorized patient context.
- **patient/Observation.read:** permits reading that patient's observations.
- **patient/AllergyIntolerance.read:** permits reading that patient's allergy/intolerance records.
- **patient/Condition.read:** permits reading that patient's condition records.
- **patient/MedicationRequest.read:** permits reading that patient's medication requests.
- **patient/Immunization.read:** permits reading that patient's immunization records.

The authorization server may grant a different set of scopes from those requested. A successful sign-in alone does not guarantee every resource search is supported. The app handles individual resource-search failures separately.

### Redirect URI

The redirect URI is built from the current launch page URL:

~~~js
redirectUri: new URL("index.html", window.location.href).toString()
~~~

For the published app, this resolves to:

~~~text
https://sanikachitre.github.io/Smart-App-HL7/index.html
~~~

The authorization server redirects the browser back to this page after authorization. The redirect URI must be accepted by the SMART sandbox configuration.

### Starting and completing authorization

In launch.html, **FHIR.oauth2.authorize({...})** starts authorization and sends the browser to the sandbox authorization flow. The SMART client library handles the protocol redirect and authorization response.

In index.html, **FHIR.oauth2.ready()** resumes the authorized session and provides the client used for authorized FHIR requests. The SDK handles the authorization-code/token exchange and makes the resulting authorized client available to the app. The app then reads **client.patient.id** and requests patient-scoped FHIR resources.

The app does not skip SMART authorization or read from an unauthenticated open FHIR endpoint.

## Requirement 4: Accurate and understandable information

The app uses patient-oriented section names and explanatory text. It avoids presenting missing information as a clinical conclusion.

- If a resource search fails, the section shows that information is unavailable. It does not label the patient as having no condition, allergy, medication, or vaccination.
- If a search succeeds but returns no entries, the section says no information is available in that section. This does not prove that the patient has no such clinical history.
- Allergy information includes a reminder that an empty section does not establish that the patient has no allergies.
- MedicationRequest records are described as prescriptions or medication orders. A request does not confirm that a patient is currently taking the medicine.
- Observation entries are displayed from returned FHIR data. The app is not a diagnostic tool and does not interpret results against clinical reference ranges.
- The result selector filters observations already retrieved; it does not alter the underlying FHIR data.

## Requirement 5: Responsible development

### Synthetic data

The app is intended to be demonstrated with synthetic patients from the SMART Health IT sandbox. Do not enter, upload, or demonstrate real patient information.

### Secrets and tokens

No patient password, client secret, or fixed access token is intentionally stored in the repository. The public client ID is configuration, not a secret. The SMART client library handles the authorization response and authorized session in the browser. Because this is a static browser app, an access token is necessarily available to the authorized browser session while the app is running; this architecture is suitable only for the synthetic sandbox demonstration and should not be treated as a production design for sensitive real-world records. Do not record or share authorization URLs containing codes, tokens, or session details.

### Limitations

- This is a learning/demo application, not a clinically validated product.
- Data completeness depends on what the sandbox returns for the selected synthetic patient and on which scopes/searches the sandbox supports.
- The app displays a subset of fields and common Observation value types; it is not a complete FHIR viewer.
- MedicationRequest is not proof of current medication use.
- The app does not write to the FHIR server.
- The summary is assembled in the browser from retrieved resources. It is not a server-generated or formally validated IPS implementation guide package.
- The app uses a public static host and a public sandbox. It is not designed for production use with real patient data.
- The sharing workflow depends on third-party demonstration services and has not yet been independently verified end to end. Treat it as experimental and use synthetic data only.

## Requirement 6: Patient-facing “Kill the Clipboard” feature

**Status: Demonstrated with synthetic sandbox data; prototype / demonstration workflow.**

The app includes a patient-facing sharing action that assembles a FHIR document-style summary from the resources displayed in the dashboard, encrypts the document in the browser, and sends it to a public third-party SMART Health Link demonstration service. When the service accepts the upload, the app displays a share link and QR code.

The workflow has been tested manually using synthetic sandbox data: the generated link opened in the recipient viewer and displayed an International Patient Summary, and the QR code was scanned successfully. This manual testing confirms that the demonstration flow worked in the tested scenario, but it does not constitute formal security testing, independent interoperability validation, or production-readiness assessment. The intended benefit is to let a patient share an existing summary instead of manually re-entering the same information.

This is a demonstration integration, not a claim that the app or sharing service is certified or production-ready. The recipient link should be treated as sensitive because anyone who obtains it may be able to view the shared information. Use synthetic sandbox data only, share links privately, and explain that the workflow depends on third-party demonstration services.

## Deployment

The repository is published with GitHub Pages from the main branch and repository root. The app is a static site and does not require a backend server.

To check deployment status, open the repository's **Actions** tab and inspect the latest **pages build and deployment** run. A successful workflow indicates that GitHub Pages built and deployed the files; it does not by itself prove that SMART sign-in, FHIR retrieval, or the sharing workflow works in a browser.

## Credential demonstration recording

The credential instructions require a screen-and-microphone recording, ideally 6–8 minutes and no longer than 10 minutes. The recording should show and explain:

1. The app working, its intended patient user, purpose, and improvements.
2. The sandbox, patient-specific FHIR resources, requests, and how returned data is used.
3. The actual SMART configuration in launch.html and index.html: launch type, iss, client ID, scopes, redirect URI, FHIR.oauth2.authorize(), and FHIR.oauth2.ready().
4. How missing or unavailable information is presented and the limitations of the summary.
5. Synthetic data use, token/secret handling, and app limitations.
6. Demonstrate the tested sharing workflow: generate the link and QR code, then show the recipient viewer displaying the International Patient Summary. Explain that it is a third-party demonstration integration using synthetic data, not a production-certified service.

The repository and application links are only two parts of the credential submission. The final submission also requires an accessible YouTube demonstration link and the official submission form. Check the cohort instructions for the current form and deadline.

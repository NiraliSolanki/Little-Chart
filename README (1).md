# Little Chart: a child health card for parents

Little Chart is a patient-facing SMART on FHIR app. A parent signs in, sees their child's allergies, current medications, vaccines and conditions on one page, chooses what to share, and creates a QR code for a school, daycare or caregiver.

- **App (start here):** https://niralisolanki.github.io/Little-Chart/launch.html
- **Source code:** https://github.com/NiraliSolanki/Little-Chart
- **Demo video:** ADD-YOUR-YOUTUBE-LINK

All patient data is synthetic. Do not use this app with real health information.

## Launch instructions

- **Sandbox:** SMART Health IT, FHIR R4 (`launch.smarthealthit.org`)
- **Launch mode:** patient standalone launch
- **Settings to enter:** none. The app already contains the public settings it needs.

1. Open the `launch.html` link above. The sandbox's **Patient Login** page appears.
2. Check that **Ossie Rodriguez** is selected. Leave the password as it is, since the sandbox accepts any password.
3. Click **Login**, then **Approve** if an approval page appears.
4. **Success looks like this:** the Little Chart page shows "Ossie Rodriguez" and a list of allergies that includes "Allergy to peanuts".
5. **Try this:** under **Share this card**, untick **Vaccines received** and click **Create QR code**. Scan the code, or copy the link into a new tab. The shared card opens in a viewer without the vaccine records.

To view a different child, open [the patient picker](https://niralisolanki.github.io/Little-Chart/choose-patient.html), click **Browse patients** and allow the pop-up.

## Requirement 1: Working app and clear purpose

**User:** a parent or guardian of a child.

**Problem:** parents rewrite the same allergy, medication and vaccine details for each school, daycare, camp and babysitter.

**What the user can do:** see the key information in one place, choose which sections to share, and share them with a QR code.

**What changed from the starter app:**

| Starter app | Little Chart |
| --- | --- |
| Always shares the whole summary | Parent chooses which sections to share; conditions are off by default |
| Shows names only | Adds allergy reaction, risk level and status, medication instructions, and vaccine dates |
| Lists medications and conditions of any status | Requests active medications and conditions only |
| Lists each vaccine dose separately | Groups doses by vaccine, with all dates |
| Shows "None recorded" for both an empty section and a failed request | Uses different messages for "nothing returned" and "could not be loaded" |
| Loads up to 20 records per section, with no warning | Loads up to 100, and says so if there are more |
| Requests Observation (test results) | Does not request it, because the card does not need it |

## Requirement 2: FHIR data retrieval and use

The app reads from the SMART Health IT R4 sandbox. `{id}` is the patient chosen at sign-in.

| Resource | Request | Use |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name, birth date, age |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=100` | Allergy, reaction, risk level (`criticality`), status |
| MedicationRequest | `GET MedicationRequest?patient={id}&status=active&_count=100` | Medication name and instructions |
| Immunization | `GET Immunization?patient={id}&_count=100` | Vaccine name and dates (completed only) |
| Condition | `GET Condition?patient={id}&clinical-status=active&_count=100` | Condition name and start date |

**How they relate:** each clinical resource refers to its Patient, through `patient` or `subject`. Searching with `patient={id}` returns that child's records only.

**Code:** in `index.html`, `loadSummary()` and `search()` request the data. `showSummary()` and the `...Row()` functions display it. `ipsBundle()` reuses it to build the shared card.

## Requirement 3: SMART workflow and settings

Library: [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/)

| Component | In this app |
| --- | --- |
| Launch type | Standalone. The user starts at `launch.html`, not inside an EHR. The server address is set in the code, and the patient context comes from sign-in. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{launch options}/fhir`. The library uses it to find the server's SMART configuration, which lists the authorization and token addresses. |
| Client ID | `my_web_app`. It identifies the app and is public. A client secret proves an app's identity, and this app has none. An access token is temporary permission to read data, issued after sign-in. |
| Scopes | See the next table. |
| Redirect URI | `index.html`. The browser returns here after authorization. It must match the registered address, so that the code is not sent to another site. (This sandbox accepts any address; a real server would require registration.) |
| Starting authorization | `FHIR.oauth2.authorize()` in `launch.html` sends the browser to the authorization server. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` exchanges the code for an access token and returns a client for FHIR requests. |

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Asks the server to supply the patient chosen at sign-in |
| `openid fhirUser` | Identifies the signed-in user (kept from the starter app; the page does not display it) |
| `patient/Patient.read` | Name and birth date |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/MedicationRequest.read` | Medications |
| `patient/Immunization.read` | Vaccines |
| `patient/Condition.read` | Conditions |

A server can grant fewer scopes than the app requests. If it refuses a request for one section, that section says it could not be loaded and the others still appear.

**The flow, in order:**

1. `launch.html` calls `authorize()`, and the browser goes to the sandbox.
2. The user signs in and approves access.
3. The sandbox returns the browser to `index.html` with a short-lived authorization code.
4. `ready()` sends that code to the token address. It also sends a PKCE verifier, which proves that the same browser started the sign-in.
5. The sandbox returns an access token and the patient's id.
6. The library adds the token to each FHIR request.

## Requirement 4: Accurate and understandable information

- A missing detail shows **Not recorded**.
- An empty allergy section says: "No allergy records were returned. This does not mean your child has no allergies." The other sections use similar wording.
- A failed request says the section could not be loaded, so it is not mistaken for an empty one.
- Records marked as entered in error or refuted are left out.
- The page tells parents that the record may be incomplete or out of date.

**Data limitations:** active medications and conditions depend on the status recorded in the source. Medicines bought without a prescription may not appear. The app does not check whether vaccines are up to date.

## Requirement 5: Responsible development

- **Synthetic data:** the app uses made-up patients from the SMART Health IT sandbox.
- **Secrets:** the app has no client secret or password. Access tokens stay in the browser's session storage. They are not in this repository, the shared card or the video.
- **Read-only:** the app cannot change a health record.
- **AI use:** AI tools helped write the code and this README.
- **Implementation limitations:** the app works with one sandbox and shows one child at a time. It has not been tested with real parents or checked by a clinician. The shared card follows the structure of an International Patient Summary, but it has not been validated against the full specification. It is not suitable for emergencies.

## Requirement 6: "Kill the Clipboard" feature

**What it shares:** the child's Patient record and the sections the parent ticks. A section left out is marked as withheld.

**How it works:**

1. The app builds a summary document from the FHIR data.
2. It encrypts the document in the browser.
3. It uploads the encrypted file to the public [SMART Health Links demo server](https://api.vaxx.link).
4. It puts the file's address and the decryption key in a SMART Health Link, shown as a QR code.
5. The recipient scans the code, and a [demo viewer](https://viewer.tcpdev.org/) decrypts and displays the summary.

**How it reduces repeated entry:** the school or caregiver opens information from the health record, so the parent does not have to write it out on another form.

**Works now:** choosing sections, creating the link and QR code, and opening the card in the viewer.

**Planned:** a passcode, an expiry date, and a way to cancel a link. Until then, anyone who has the link can open the card.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts sign-in with the demo child |
| `index.html` | Completes sign-in, shows the card, creates the QR code |
| `choose-patient.html` | Optional page for choosing another sandbox patient |

Built from the [Smart-App starter](https://github.com/samoanGuy7/Smart-App).

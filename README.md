# Little Chart: a child health card for parents

Little Chart is a patient-facing SMART on FHIR app. A parent signs in, chooses a child, sees that child's allergies, current medications, vaccines and conditions on one page, chooses who the card is for and what to share, previews it, and creates a QR code that expires.

- **App (start here):** https://niralisolanki.github.io/Little-Chart/launch.html
- **Source code:** https://github.com/NiraliSolanki/Little-Chart
- **Demo video:** http://youtube.com/watch?v=sBsqngby73M

All patient data is synthetic. Do not use this app with real health information.

## Launch instructions

- **Sandbox:** SMART Health IT, FHIR R4 (`launch.smarthealthit.org`)
- **Launch mode:** patient standalone launch
- **Settings to enter:** none. The app already contains the public settings it needs.

1. Open the `launch.html` link above and click **Login**. The parent, Beth Sanford, is already selected. This is a demo step. The password box is already filled in and is not checked.
2. Choose **Ossie Rodriguez**. The sandbox's **Authorize App Launch** page appears.
3. Click **Approve**.
4. **Success looks like this:** the Little Chart page shows "Ossie Rodriguez" and a list of allergies that includes "Allergy to peanuts".
5. **Try this:** under **Share this card**, choose **Babysitter** and notice that the suggested sections change. Type the passcode `demo1234`, click **Preview card**, then **Create QR code**. Copy the link into a new tab and enter the passcode. The shared card opens and shows that vaccines were not shared.
6. Go back to Little Chart, click **Cancel this link**, and reload the shared card. It should no longer open.

To see the second child, click **Switch child**, choose **Jorge Brekke** and click **Approve**.

To view any other sandbox patient, open [the patient picker](https://niralisolanki.github.io/Little-Chart/choose-patient.html), click **Browse patients** and allow the pop-up.

## Requirement 1: Working app and clear purpose

**User:** a parent or guardian of a child.

**Problem:** parents rewrite the same allergy, medication and vaccine details for each school, daycare, camp and babysitter.

**What the user can do:** sign in, choose between their children, see the key information in one place, get suggested sections for a school, babysitter or camp, change them, preview the card, and share it with a QR code that expires and can have a passcode.

**What changed from the starter app:**

| Starter app | Little Chart |
| --- | --- |
| Goes straight to the sandbox login, where the user picks from its patient list | Parent signs in (demo step), chooses between their children, and can switch from the card |
| Always shares the whole summary | Suggests sections for a school, babysitter or camp, and the parent decides |
| Shares the complete records, including any address and identifiers in the Patient record | Shares only listed fields: for the Patient record, name, birth date and gender |
| Creates the link with no preview | Shows a preview made from the same document that will be shared |
| Link has no expiry, passcode or cancel button | Link expires after 1, 7 or 30 days, can have a passcode, and can be cancelled |
| Shows names only | Adds allergy reaction, risk level and status, medication instructions, and vaccine dates |
| Lists medications and conditions of any status | Requests active medications and conditions only |
| Lists each vaccine dose separately | Groups doses by vaccine, with all dates |
| Shows "None recorded" for both an empty section and a failed request | Uses different messages for "nothing returned" and "could not be loaded" |
| Loads up to 20 records per section, with no warning | Loads up to 100, and says so if there are more |
| Requests Observation (test results) | Does not request it, because the card does not need it |

## Requirement 2: FHIR data retrieval and use

The app reads from the SMART Health IT R4 sandbox. `{id}` is the patient id that the sandbox returns after approval.

| Resource | Request | Use |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name, birth date, age |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=100` | Allergy, reaction, risk level (`criticality`), status |
| MedicationRequest | `GET MedicationRequest?patient={id}&status=active&_count=100` | Medication name and instructions |
| Immunization | `GET Immunization?patient={id}&_count=100` | Vaccine name and dates (completed only) |
| Condition | `GET Condition?patient={id}&clinical-status=active&_count=100` | Condition name and start date |

**How they relate:** each clinical resource refers to its Patient, through `patient` or `subject`. Searching with `patient={id}` returns that child's records only.

**Code:** in `index.html`, `loadSummary()` and `search()` request the data. `showSummary()` and the `...Row()` functions display it. `ipsBundle()` reuses it to build the preview and the shared card. `onlySharedFields()` limits which fields are shared.

## Requirement 3: SMART workflow and settings

Library: [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/)

| Component | In this app |
| --- | --- |
| Launch type | Standalone. The user starts at `launch.html`, not inside an EHR. The server address is set in the code. The parent chooses a child, and `launch.html` puts that child's id in the sandbox's launch options. The options also tell the sandbox to act as if the parent has already logged in, so it shows only its approval page. After approval, the sandbox returns the id with the access token, and `index.html` uses that returned id. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{launch options}/fhir`. The library uses it to find the server's SMART configuration, which lists the authorization and token addresses. |
| Client ID | `my_web_app`. It identifies the app and is public. A client secret proves an app's identity, and this app has none. An access token is temporary permission to read data, issued after approval. |
| Scopes | See the next table. |
| Redirect URI | `index.html`. The browser returns here after authorization. It must match the registered address, so that the code is not sent to another site. (This sandbox accepts any address; a real server would require registration.) |
| Starting authorization | `FHIR.oauth2.authorize()` in `launch.html` sends the browser to the authorization server. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` exchanges the code for an access token and returns a client for FHIR requests. |

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Asks the server to return the id of the child whose record is open |
| `openid fhirUser` | Identifies the signed-in user (kept from the starter app; the page does not display it) |
| `patient/Patient.read` | Name and birth date |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/MedicationRequest.read` | Medications |
| `patient/Immunization.read` | Vaccines |
| `patient/Condition.read` | Conditions |

A server can grant fewer scopes than the app requests. If it refuses a request for one section, that section says it could not be loaded and the others still appear.

**The flow, in order:**

1. The parent clicks the demo sign-in and chooses a child. The demo sign-in only controls which step the page shows. It does not give access to any data. `launch.html` calls `authorize()`, and the browser goes to the sandbox.
2. The parent approves access to that child's record.
3. The sandbox returns the browser to `index.html` with a short-lived authorization code.
4. `ready()` sends that code to the token address. It also sends a PKCE verifier, which proves that the same browser started the request.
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
- **Implementation limitations:** the app works with one sandbox. The parent sign-in is a demo and checks no password. In a real system, the parent would sign in with the health organization, not with this app. The demo parent and her two children are listed in the code. Ossie's sandbox record names Beth Sanford as her mother, but Jorge is not related to them in the sandbox data. He was added to show a parent with two children. A real version would get the list from the health record, after checking which children the parent may see. Each approval opens one child's record, so switching children means approving access again. It has not been tested with real parents or checked by a clinician. The shared card follows the structure of an International Patient Summary, but it has not been validated against the full specification. It is not suitable for emergencies.

## Requirement 6: "Kill the Clipboard" feature

**What it shares:** the child's name, birth date and gender, and the sections the parent chooses. A section left out says "Not shared by the parent", so it is not mistaken for "none".

**How it works:**

1. The parent chooses who the card is for. The app suggests sections, and the parent can change them. The suggestions are examples, not any school's or camp's official requirements.
2. The parent chooses when the link expires and can add a passcode.
3. The app builds a summary document from the FHIR data and shows a preview of it.
4. The app encrypts the document in the browser and uploads it to the public [SMART Health Links demo server](https://api.vaxx.link), with the expiry time and any passcode. The decryption key is not sent to that server.
5. The app puts the file's address, the key and the expiry time in a SMART Health Link, shown as a QR code. If there is a passcode, the link says one is needed but does not contain it.
6. The recipient scans the code. A [demo viewer](https://viewer.tcpdev.org/) asks for any passcode, then decrypts and displays the summary.
7. While the page is open, the parent can cancel the link.

**How it reduces repeated entry:** the school or caregiver opens information from the health record, so the parent does not have to write it out on another form.

**Works now:** suggested sections, preview, expiry, optional passcode, QR code and cancelling a link.

**Limits:** the demo server enforces the expiry, passcode and cancelling. A link cannot be cancelled after the page is closed. Cancelling does not remove copies that someone already opened or saved.

**Planned:** a list of active links that the parent can return to, and a history of who opened them.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Demo parent sign-in and child choice, then starts SMART authorization |
| `index.html` | Completes sign-in, shows the card, preview and QR code |
| `choose-patient.html` | Optional page for choosing another sandbox patient |

Built from the [Smart-App starter](https://github.com/samoanGuy7/Smart-App).

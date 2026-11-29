# JWTOffline requirements and traceability
This iteration retains 23 functional requirements and adds a workspace capacity target to the eight existing non-functional requirements. The corrected edition adds keyboard activation for Home history (FR-21, NFR-8).
## Functional requirements
| ID | Priority | Story | Use case | Requirement |
| --- | --- | --- | --- | --- |
| FR-1 | High | US-1.1 | UC1 | Accept pasted compact tokens with surrounding whitespace or a leading Bearer prefix. |
| FR-2 | High | US-1.1 | UC1 | Split tokens into header, payload and signature segments. Decode header and payload from Base64URL locally. |
| FR-3 | High | US-1.1 | UC1 | Display indented header and payload JSON in original key order and preserve claim values. |
| FR-4 | High | US-1.4 | UC1 | Report malformed segments, Base64URL and JSON in plain language and keep the app responsive. |
| FR-5 | High | US-1.3 | UC2 | Display valid exp, iat and nbf claims as dates and times in the local time zone. |
| FR-6 | High | US-1.3 | UC2 | Identify active, expired, not-yet-active and no-expiry states. Show time remaining or elapsed where applicable. |
| FR-7 | Medium | US-1.2 | UC1 | Show the header algorithm and the encoded signature segment length in characters. Label empty signatures. |
| FR-8 | Medium | US-1.2 / US-2.3 | UC1 / UC3 | Copy formatted header JSON, formatted payload JSON or the generated compact token to the clipboard in one action. |
| FR-9 | High | US-2.1 | UC3 | Validate typed header and payload JSON objects before signing. Show line and column for syntax errors where available. |
| FR-10 | High | US-2.2 | UC3 / UC4 | Offer HS256, HS384, HS512, RS256, RS384 and RS512. Set alg from the choice and default typ to JWT when absent. |
| FR-11 | High | US-2.2 | UC3 / UC4 | Sign with an HMAC secret or an unencrypted PKCS#1 or PKCS#8 PEM RSA private key, and output a compact JWT. |
| FR-12 | Medium | US-2.3 | UC3 | Open the newly generated token directly in Decode. |
| FR-13 | High | US-3.1 | UC5 | Verify an HMAC-signed token against a supplied secret. |
| FR-14 | Medium | US-3.2 | UC5 | Verify an RSA-signed token against a supplied PEM public key. |
| FR-15 | High | US-3.3 | UC5 | Display the verification outcome and reason. Reject unsigned tokens and unsupported algorithms. |
| FR-16 | Medium | US-3.1 | UC1 / UC5 | Send the current token from Decode to Verify. |
| FR-17 | Medium | US-4.1 | UC6 | Save a decoded token to Workspace with a label. |
| FR-18 | Medium | US-4.2 | UC7 | List saved tokens with algorithm, time-claim status and save time. Filter by label without case sensitivity. |
| FR-19 | Low | US-4.3 | UC6 | Rename or delete the selected saved token. |
| FR-20 | Medium | US-4.2 | UC7 | Open a saved token in Decode by double-clicking its row or using Open in decoder. |
| FR-21 | Low | US-4.4 | UC8 | Keep up to 20 distinct recently decoded, generated or successfully verified tokens in the session, newest first. Reopen a selected token with Enter or a double-click. |
| FR-22 | Medium | US-4.5 | UC6 | Save tokens in a local file and reload them. Warn when a workspace file cannot be read. Preserve the prior state after a failed write. |
| FR-23 | High | US-5.1 | UC1-UC8 | Provide side navigation among all five screens in one window and retain screen input during navigation. |

## Non-functional requirements
| ID | Quality | Target |
| --- | --- | --- |
| NFR-1 | Privacy | Process JWTs locally with zero network calls. Keep signing and verification key input out of the saved workspace. |
| NFR-2 | Performance | Decode or verify tokens up to 8 KB in under 100 ms in the warmed benchmark. Make Home usable in under 3 seconds on a typical student laptop. |
| NFR-3 | Usability | A first-time user should decode a sample token and identify its subject in 30 seconds without instruction. |
| NFR-4 | Security | Use constant-time HMAC signature comparison through the signing library. Reject unsigned tokens and set the signing algorithm from the chosen option. |
| NFR-5 | Reliability | Handle malformed token or JSON input, corrupt workspace data and storage errors without an uncaught error in the affected workflow. |
| NFR-6 | Portability | Run on Windows, macOS and Linux with JDK 17 or newer. Application logic and runtime libraries use Java, with JavaFX providing platform-specific UI components. |
| NFR-7 | Maintainability | Separate core and workspace logic from JavaFX and keep storage behind an interface. Aim for at least 80% line coverage in each of the core and workspace packages. |
| NFR-8 | Accessibility | Make actions keyboard reachable and text meet WCAG AA contrast. Convey status in words as well as color. |
| NFR-9 | Workspace capacity | Support 1,000 saved demo-sized JWTs in a single-user workspace. In the local repository benchmark, target median reload and persisted rename below 500 ms each and label search below 100 ms. Preserve saved records across reload. |

## User stories and use cases

### Decode and inspect

- **US-1.1 (Developer).** Paste a token and understand its content without using a website. Readable header and payload appear as soon as the token can be decoded.
- **US-1.2 (Developer).** See the signing algorithm and copy token details for debugging. The algorithm and encoded signature length are visible. Buttons copy the exact formatted JSON.
- **US-1.3 (QA engineer).** Read token dates and see whether the token is active. Present time claims show in local time and the status banner explains expiry or earliest use.
- **US-1.4 (Developer).** Understand input errors so a bad paste can be corrected. Malformed compact tokens show a message that identifies the problem.
- **UC1 Decode token.** Developer or QA engineer pastes a compact token. Decode displays readable JSON and signature metadata. On malformed input it shows an error. The user can copy, save or send the token to Verify.
- **UC2 Inspect time claims.** After UC1 decodes a token, Decode displays readable local dates and a time-status banner. Missing expiry and invalid time values produce distinct messages.

### Encode and verify

- **US-2.1 (Developer).** Enter claims and correct JSON errors before signing. The app checks both JSON objects and reports the position of a syntax error when available.
- **US-2.2 (Developer).** Select an algorithm and sign with a compatible key. A supported choice and valid input produce a compact JWT with the selected algorithm.
- **US-2.3 (Developer).** Copy a generated token or inspect it immediately. The copy and Decode actions use the generated token verbatim.
- **US-3.1 (Developer).** Check an HMAC token with its secret. A matching signature verifies, and Decode can send the token to Verify.
- **US-3.2 (Developer).** Check an RSA token with its public key. Verify accepts supported RSA PEM public keys.
- **US-3.3 (QA engineer).** Know why signature verification succeeded or failed. The result states the algorithm or gives the failure reason. Unsigned and unsupported algorithms are rejected.
- **UC3 Build and sign token.** The user enters JSON in Encode and selects Generate token. The app validates the JSON, uses the algorithm and key from UC4, then displays a compact JWT. The user can copy it or open it in Decode.
- **UC4 Choose algorithm and signing key.** During UC3, the user selects one of six algorithms and supplies the corresponding secret or private key. An incompatible or missing key produces an error.
- **UC5 Verify signature.** The user pastes a token or sends it from Decode, enters the matching key, and runs verification. Verify displays success or explains why the signature check failed.

### Workspace, history and navigation

- **US-4.1 (Developer).** Save a useful decoded token with a label. The saved token appears in Workspace with the chosen label.
- **US-4.2 (Developer).** Find and reopen saved tokens. A case-insensitive label filter narrows the list. Double-click and Open in decoder load the selected token.
- **US-4.3 (Developer).** Rename or delete saved tokens. Workspace updates the selected entry and persists the change.
- **US-4.4 (Developer).** Return to recent tokens during the same session. Home keeps the latest 20 distinct tokens. Pressing Enter on a selected item or double-clicking it opens it in Decode.
- **US-4.5 (Developer).** Retain a workspace after closing the app. Saved entries reload on startup, corrupt data raises a warning, and a failed write leaves the previous saved state intact.
- **US-5.1 (Developer).** Move between tools in one window. The sidebar opens all five screens and ordinary navigation preserves draft input.
- **UC6 Manage workspace.** The user saves a decoded token with a label or selects a saved row to rename or delete. The change persists locally. Failed writes surface an error and preserve existing state.
- **UC7 Search and open saved token.** The user filters Workspace by label and reopens a matching row in Decode. An empty match produces an empty table.
- **UC8 View recent history.** The user opens Home to see recent distinct tokens. With the list focused, the user selects a token and presses Enter to reopen it in Decode. Double-clicking a token also opens it. A new session starts with empty history.

## Teammate input from the prior iteration

[Osmond's merged ITR2.1 update](https://github.com/isad07/JWToffline/pull/3) records changes to the test plan and identifies manual UI checks that were still open.

| Topic | Recorded test note | Deliverable 2.2 response |
| --- | --- | --- |
| Signature length | The prior test plan checked the description in code and left screen rendering for manual validation. | FR-7 and TC-009 document the encoded character count and what the Decode view displayed. |
| JSON error location | The updated tests checked line and column information for malformed header or payload JSON. | FR-9 and TC-021 document error positions and the empty output observed in Encode. |
| Workspace recovery | The updated plan recorded rollback, retry and first-launch warnings, with manual UI validation still open. | FR-22 and TC-059 to TC-061 separate persistence checks from the observed Workspace warning. |

## Traceability
The [traceability matrix](traceability-matrix.csv) maps all 32 requirements to the affected prototype features and [test cases](test-cases.md).

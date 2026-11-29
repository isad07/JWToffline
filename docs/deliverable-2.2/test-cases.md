# JWTOffline test plan and cases

## Test plan

JUnit covers the core and workspace logic, including fixed-input JWT cases, RSA and HMAC checks, seeded robustness inputs, temporary workspaces and architecture checks. JaCoCo records line coverage. Separate JavaFX checks opened the actual App window and drove its controls against a temporary home directory with demonstration tokens.

- Run `mvn clean verify` using JDK 17 to run the full suite and generate coverage in `target/site/jacoco/index.html`.
- A functional case passes when all mapped JUnit assertions or its listed application-level observations succeed.
- Report failures with the requirement, input, expected and actual result, and a test or repeatable steps. Preserve the test evidence before retrying.
- The written results focus on functional cases. Non-functional checks retain their measurements and remaining procedure in the case records.

## Execution evidence

On November 28, 2026, Windows and Eclipse Temurin JDK 17.0.16 with JavaFX 17.0.20 and Maven 3.9.12 ran the full clean verification build. The command ran from a populated Maven cache in offline mode. JUnit 5.10.1 ran **94 tests in 12 suites**, with zero failures, errors or skips. **51 functional cases** passed across JUnit and application-level checks. These case counts group the detailed scenarios and are distinct from the JUnit invocation count.

The [Ubuntu GitHub Actions run](https://github.com/isad07/JWToffline/actions/runs/46209789509) succeeded on the corrected prototype commit `389c5d3`. JaCoCo 0.8.12 recorded the following Windows build coverage.

| Package | Covered / executable lines | Line coverage |
| --- | ---: | ---: |
| core | 215 / 220 | 97.73% |
| workspace | 134 / 143 | 93.71% |
| ui | 0 / 460 | 0.00% |
| JWTOffline | 349 / 823 | 42.41% |

TC-062 verified the Home history correction on Windows. Enter opened Decode with the exact selected token, and the double-click action also passed. The separate JavaFX checks are outside Maven's JaCoCo run. The app completed its core workflow with JVM socket access blocked. Physical network disconnection, macOS interaction, the group usability study and full accessibility assessment remain open.

### Workspace capacity benchmark

TC-063 measured repository operations with synthetic demo-sized tokens. Each median is based on 11 timed runs after three warm-ups. JavaFX rendering and larger workspaces were outside the benchmark.

| Saved records | Fixture bytes | Reload (ms) | Label search (ms) | Persisted rename (ms) |
| ---: | ---: | ---: | ---: | ---: |
| 100 | 39591 | 0.73 | 0.04 | 1.97 |
| 1000 | 397881 | 2.82 | 0.23 | 4.56 |

### JUnit suite inventory

| Suite | Tests |
| --- | ---: |
| ArchitectureTest | 4 |
| ClaimInspectorTest | 13 |
| JsonTest | 9 |
| JwtDecoderTest | 12 |
| JwtEncoderTest | 9 |
| KeyParserTest | 4 |
| PerformanceTest | 3 |
| RobustnessTest | 4 |
| SignatureVerifierTest | 14 |
| FileTokenRepositoryTest | 11 |
| InMemoryTokenRepositoryTest | 6 |
| TokenHistoryTest | 5 |

### Defect and gap follow-up

- **D-01.** Huge JSON exponents previously escaped JSON error handling. TC-053 reproduced the problematic input and confirmed it is reported as invalid JSON.

- **D-02.** Enter left the user on Home when a recent token was selected. TC-062 reproduced the defect on the original build and confirmed Enter opens Decode with the exact selected token after the fix.

- **G-1.** Signing-algorithm coverage omitted signature length. TC-009 checks the encoded length in JUnit and on the Decode screen.

- **G-2.** JSON validation coverage omitted error position. TC-021 checks the line and column with both a JUnit assertion and an invalid Encode payload.

- **G-4.** Workspace load warnings lacked UI evidence. TC-061 showed the warning and confirmed the corrupt copy was retained.

- **Storage retry.** A failed disk write could leave changed in-memory data. TC-059 confirms prior data is preserved and retry succeeds. TC-060 checks startup when the storage path is blocked.

- **G-3.** Automated JavaFX coverage is deferred. The separate JavaFX checks exercised real controls. The Maven JaCoCo report records UI at 0%, so broader GUI automation remains open.

## Detailed cases

### TC-001 Decode a valid HS256 token

- **Requirement(s)** FR-2, FR-3
- **Type** Unit
- **Automated by** JwtDecoderTest#decodesHeaderAndPayload
- **Preconditions** The well known jwt.io example token is available (HS256, sub 1234567890, name John Doe).
- **Steps**

    1. Call JwtDecoder.decode() with the example token.
    2. Read the header map, payload map, and signature segment.

- **Expected** Header has alg HS256 and typ JWT. Payload has sub "1234567890", name "John Doe", iat 1516239022. Signature segment is returned unchanged.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-002 Accept a "Bearer " prefix and extra whitespace

- **Requirement(s)** FR-1
- **Type** Unit
- **Automated by** JwtDecoderTest#acceptsBearerPrefixAndWhitespace
- **Preconditions** Example token available.
- **Steps**

    1. Build the input "  Bearer <token>\n".
    2. Call JwtDecoder.decode() on it.

- **Expected** Token decodes. The raw token stored is the bare token with no prefix or whitespace.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-003 Show header and payload as indented JSON in original key order

- **Requirement(s)** FR-3
- **Type** Unit
- **Automated by** JwtDecoderTest#prettyPrintsJson, JsonTest#keepsKeyOrderWhenPrinting, JsonTest#parsesNestedValues, JsonTest#escapesStrings
- **Preconditions** Example token available.
- **Steps**

    1. Decode the token and call prettyHeader() and prettyPayload().
    2. Parse and print a JSON object whose keys are not alphabetical.
    3. Parse nested objects, arrays, and strings with quotes.

- **Expected** Header prints as {"alg": "HS256", "typ": "JWT"} over four indented lines. Keys keep the order they had in the token. Nested values and escaped strings survive the round trip.
- **Actual** All 4 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-004 Empty input gives a plain message

- **Requirement(s)** FR-4
- **Type** Unit
- **Automated by** JwtDecoderTest#rejectsEmptyInput
- **Preconditions** None.
- **Steps**

    1. Call decode() with "   ".

- **Expected** A JwtException with the message "Paste a token to decode". No other exception.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-005 Wrong number of parts gives a plain message

- **Requirement(s)** FR-4
- **Type** Unit
- **Automated by** JwtDecoderTest#rejectsWrongNumberOfParts
- **Preconditions** None.
- **Steps**

    1. Call decode() with "abc.def" (two parts).

- **Expected** A JwtException whose message says a JWT has 3 parts.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-006 Bad Base64URL in the header is reported

- **Requirement(s)** FR-4
- **Type** Unit
- **Automated by** JwtDecoderTest#rejectsBadBase64
- **Preconditions** None.
- **Steps**

    1. Call decode() with "@@@.e30.sig".

- **Expected** A JwtException saying the header is not valid Base64URL.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-007 Payload that is not JSON is reported

- **Requirement(s)** FR-4
- **Type** Unit
- **Automated by** JwtDecoderTest#rejectsPayloadThatIsNotJson, JsonTest#rejectsBrokenJson, JsonTest#rejectsLenientJsonSyntax
- **Preconditions** None.
- **Steps**

    1. Decode a token whose payload is Base64URL of "hello".
    2. Parse {"a":}, {"a":1 (unclosed), {"a":1} extra, and [1,2] where an object is needed.
    3. Parse lenient JSON: single quotes, unquoted keys, 01, trailing comma, comments.

- **Expected** Each case ends in a JwtException starting with "Invalid JSON" or saying the payload is not valid JSON. Lenient syntax is rejected, not silently accepted.
- **Actual** All 3 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-008 Claim values are shown exactly as sent

- **Requirement(s)** FR-3
- **Type** Unit
- **Automated by** JsonTest#preservesLargeIntegerClaims, JsonTest#preservesPreciseDecimalClaims, JsonTest#preservesIntegersBeyondLongRange, JsonTest#preservesNullClaimsAndDoesNotHtmlEscapeValues, JwtDecoderTest#protectsNestedHeaderAndPayloadValues, JwtDecoderTest#snapshotsNestedValuesFromConstructorInputs
- **Preconditions** None.
- **Steps**

    1. Parse claims 9007199254740993, 9223372036854775808, 12345.67890123456789, null values, and the text <tag>&=é.
    2. Try to change the maps returned by the decoder.
    3. Change the input map after building a DecodedJwt.

- **Expected** Numbers are not rounded, null stays null, and nothing is HTML escaped. The decoded maps cannot be modified and do not change when the input changes.
- **Actual** All 6 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** Medium

### TC-009 Signing algorithm and encoded signature length are reported

- **Requirement(s)** FR-7
- **Type** Unit
- **Automated by** JwtDecoderTest#allowsUnsignedTokenWithEmptySignature, JwtDecoderTest#describesAlgorithmAndSignatureLength, JwtDecoderTest#distinguishesMissingAlgorithmFromNone
- **Preconditions** None.
- **Steps**

    1. Decode a token with alg "none" and an empty signature.
    2. Decode tokens whose header is {} and {"alg":null}.
    3. Open the Payments sample in Decode and read the signature line.

- **Expected** Unsigned and missing-algorithm cases are distinct. Decode shows HS512 and 86 encoded signature characters for the Payments sample.
- **Actual** All 3 mapped JUnit invocations passed. Decode displayed HS512 and an encoded signature length of 86 characters for the Payments sample.
- **Status** Pass
- **Priority** Medium

### TC-010 Copy header, payload, and generated token

- **Requirement(s)** FR-8
- **Type** JavaFX control check
- **Automated by** Separate JavaFX control check
- **Preconditions** App running. A token decoded on the Decode screen and one generated on the Encode screen.
- **Steps**

    1. Select Copy header, then compare the clipboard with Header.
    2. Repeat with Copy payload and the Payload pane.
    3. Generate a token on Encode, select Copy token, and compare with Signed token.

- **Expected** Each paste matches what is shown on screen exactly. One click per copy.
- **Actual** Copy header, Copy payload and Copy token each put the exact displayed text on the Windows clipboard.
- **Status** Pass
- **Priority** Medium

### TC-011 Token with a future exp shows as valid

- **Requirement(s)** FR-6
- **Type** Unit
- **Automated by** ClaimInspectorTest#validWhenExpInFuture
- **Preconditions** ClaimInspector built with a fixed clock.
- **Steps**

    1. Inspect a payload whose exp is 2 hours after the clock time.

- **Expected** Status VALID with the message "Expires in 2 hours".
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-012 Token past exp shows as expired

- **Requirement(s)** FR-6
- **Type** Unit
- **Automated by** ClaimInspectorTest#expiredWhenExpInPast, ClaimInspectorTest#expiredExactlyAtExp
- **Preconditions** Fixed clock.
- **Steps**

    1. Inspect a payload whose exp is 90 seconds before the clock time.
    2. Inspect a payload whose exp equals the clock time exactly.

- **Expected** Status EXPIRED. exp 90 seconds ago reads "Expired 1 minute ago". The exact boundary second also counts as expired.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-013 Token before nbf shows as not valid yet

- **Requirement(s)** FR-6
- **Type** Unit
- **Automated by** ClaimInspectorTest#notYetValidBeforeNbf
- **Preconditions** Fixed clock.
- **Steps**

    1. Inspect a payload whose nbf is 30 seconds ahead and exp one hour ahead.

- **Expected** Status NOT_YET_VALID (nbf wins over a future exp), with the message "Starts in 30 seconds".
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-014 Token without exp shows no expiry

- **Requirement(s)** FR-6
- **Type** Unit
- **Automated by** ClaimInspectorTest#noExpiryWhenExpMissing, ClaimInspectorTest#distinguishesNullExpiryFromMissingExpiry
- **Preconditions** Fixed clock.
- **Steps**

    1. Inspect a payload with no exp.
    2. Inspect a payload with "exp": null.

- **Expected** Missing exp gives NO_EXPIRY and "No expiry set (exp claim missing)". An exp of null is not treated as missing; it is flagged as an invalid time claim.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-015 exp, iat, and nbf shown as readable local times

- **Requirement(s)** FR-5
- **Type** Unit
- **Automated by** ClaimInspectorTest#formatsTimeClaimsInOrder, ClaimInspectorTest#formatsFractionalSecondsOnEitherSideOfTheEpoch
- **Preconditions** Fixed clock in a known time zone.
- **Steps**

    1. Inspect a payload with iat 1516239022 and exp one hour later, clock zone UTC.
    2. Inspect iat 0.5 and iat -0.5.

- **Expected** Claims are listed in the order exp, iat. iat reads "2018-01-18 01:30:22 Z". 0.5 reads 1970-01-01 00:00:00 Z and -0.5 reads 1969-12-31 23:59:59 Z (rounded down).
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-016 Bad time claims are flagged, not crashed on

- **Requirement(s)** FR-5, FR-4
- **Type** Unit
- **Automated by** ClaimInspectorTest#reportsNonNumericExpAsInvalid, ClaimInspectorTest#rejectsOutOfRangeAndNonFiniteTimestampsWithoutThrowing, ClaimInspectorTest#handlesDatesOutsideTheDisplayableRange, ClaimInspectorTest#checksAllPresentTimeClaims
- **Preconditions** Fixed clock.
- **Steps**

    1. Inspect exp "tomorrow".
    2. Inspect exp set to Long.MAX_VALUE, Long.MIN_VALUE, Double.MAX_VALUE, NaN, and both infinities.
    3. Set each of exp, iat, nbf to "bad date" in turn.
    4. Inspect iat equal to Instant.MAX.

- **Expected** Every case gives INVALID_TIME_CLAIM with a message starting "Invalid <claim>:" and the claim shown as "Invalid timestamp". No exception is thrown.
- **Actual** All 4 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** Medium

### TC-017 Durations read naturally

- **Requirement(s)** FR-6
- **Type** Unit
- **Automated by** ClaimInspectorTest#humanDurations
- **Preconditions** None.
- **Steps**

    1. Format 1 s, 45 min, 3 days, and -120 s.

- **Expected** Text is "1 second", "45 minutes", "3 days", and "2 minutes" (negative values use the absolute time).
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** Low

### TC-018 Encoder reproduces a known HS256 token

- **Requirement(s)** FR-11
- **Type** Unit
- **Automated by** JwtEncoderTest#reproducesKnownHs256Token
- **Preconditions** Known header, payload, and secret "your-256-bit-secret".
- **Steps**

    1. Encode the jwt.io header and payload with HS256.

- **Expected** Output is byte for byte the same as the published example token.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-019 alg and typ are set from the chosen algorithm

- **Requirement(s)** FR-10, NFR-4
- **Type** Unit
- **Automated by** JwtEncoderTest#setsAlgAndTypAutomatically, JwtEncoderTest#headerAlgIsOverriddenBySelectedAlgorithm
- **Preconditions** None.
- **Steps**

    1. Encode with an empty header and HS384.
    2. Encode with header {"alg":"none","kid":"k1"} and HS512.

- **Expected** Header gets alg HS384 and typ JWT. In the second case alg becomes HS512 (the header cannot pick its own algorithm) and kid is kept.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-020 All six algorithms sign and verify

- **Requirement(s)** FR-10, FR-11, FR-14
- **Type** Unit
- **Automated by** SignatureVerifierTest#roundTripsAllHmacAlgorithms, SignatureVerifierTest#roundTripsRsaWithPublicKey, JwtEncoderTest#signsWithRsaPrivateKey
- **Preconditions** A fresh 2048 bit RSA key pair as PKCS#8 and SPKI PEM.
- **Steps**

    1. Sign a token with HS256, HS384, HS512 and verify each with the same secret.
    2. Sign with RS256, RS384, RS512 and verify with the public key.

- **Expected** All six tokens are compact (three parts) and verify successfully.
- **Actual** All 3 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-021 Invalid JSON is caught before signing

- **Requirement(s)** FR-9
- **Type** Unit
- **Automated by** JwtEncoderTest#rejectsInvalidHeaderJsonWithPosition, JwtEncoderTest#rejectsInvalidPayloadJson
- **Preconditions** None.
- **Steps**

    1. Encode with payload {"sub": } and a separate malformed multiline header. Assert the errors identify line 1 and line 2 respectively, and include a numeric column.

- **Expected** JwtException starting with "Invalid JSON". The message includes the line and column of the error. No token is produced.
- **Actual** All 2 mapped JUnit invocations passed. Invalid Encode payload JSON produced a line and column message. Signed token output stayed empty.
- **Status** Pass
- **Priority** High

### TC-022 Missing or unusable keys are explained

- **Requirement(s)** FR-11
- **Type** Unit
- **Automated by** JwtEncoderTest#rejectsMissingKey, JwtEncoderTest#rejectsGarbageRsaKey, KeyParserTest#reportsMissingAndMalformedKeys, KeyParserTest#rejectsNonRsaKeys, KeyParserTest#rejectsPublicKeyWherePrivateKeyIsRequired
- **Preconditions** None.
- **Steps**

    1. Encode HS256 with an empty secret.
    2. Encode RS256 with "not a key".
    3. Parse null, empty, garbage, and a PEM with an invalid body as both key types.
    4. Parse an EC key pair, and an RSA public key where a private key is required.

- **Expected** Each case gives a JwtException with a message saying what kind of key was expected, for example "Enter a secret to sign with".
- **Actual** All 5 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-023 PKCS#1 RSA private keys are accepted

- **Requirement(s)** FR-11
- **Type** Unit
- **Automated by** KeyParserTest#readsPkcs1KeysAndUsesThemForRsaSigning
- **Preconditions** A fresh 2048 bit RSA key pair.
- **Steps**

    1. Convert a fresh key pair to PKCS#1 "RSA PRIVATE KEY" and "RSA PUBLIC KEY" PEM.
    2. Parse both, sign an RS256 token with the private key, verify with the public key.

- **Expected** Both keys load with the same bytes as the originals and the token verifies.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** Medium

### TC-024 Numbers in claims are not rounded when signing

- **Requirement(s)** FR-11
- **Type** Unit
- **Automated by** JwtEncoderTest#signsWithoutRoundingHeaderOrPayloadNumbers
- **Preconditions** None.
- **Steps**

    1. Encode a header with 0.1234567890123456789 and a payload with 12345.67890123456789 and 9223372036854775808.
    2. Decode the parts and verify.

- **Expected** Header and payload text match the input exactly and the signature verifies.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** Medium

### TC-025 Open a generated token in the decoder

- **Requirement(s)** FR-12
- **Type** JavaFX control check
- **Automated by** Separate JavaFX control check
- **Preconditions** App running on the Encode screen.
- **Steps**

    1. Generate any HS256 token.
    2. Click "Open in decoder".

- **Expected** The Decode screen opens with the new token filled in and already decoded.
- **Actual** Open in decoder transferred the exact generated HS256 token and decoded the itr22-demo subject.
- **Status** Pass
- **Priority** Medium

### TC-026 Correct HMAC secret passes

- **Requirement(s)** FR-13
- **Type** Unit
- **Automated by** SignatureVerifierTest#acceptsCorrectHmacSecret
- **Preconditions** Example token and its secret.
- **Steps**

    1. Verify the example token with "your-256-bit-secret".

- **Expected** Result is valid with the message "Signature verified (HS256)".
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-027 Wrong HMAC secret fails with a reason

- **Requirement(s)** FR-13, FR-15
- **Type** Unit
- **Automated by** SignatureVerifierTest#rejectsWrongHmacSecret
- **Preconditions** Example token.
- **Steps**

    1. Verify with "wrong-secret".

- **Expected** Result is invalid and the message starts with "Signature does not match".
- **Actual** One mapped JUnit invocation passed. Verify displayed the signature mismatch reason after a wrong demo secret was entered.
- **Status** Pass
- **Priority** High

### TC-028 Edited payload is detected

- **Requirement(s)** FR-13, NFR-4
- **Type** Unit
- **Automated by** SignatureVerifierTest#detectsTamperedPayload, SignatureVerifierTest#verifiesOriginalBytesWithoutReformattingJson
- **Preconditions** Example token.
- **Steps**

    1. Replace the payload with one where name is "Admin", keep the old signature, verify.
    2. Sign a header and payload that contain extra spaces, newlines, and <tag>&é directly with HMAC256, then verify.

- **Expected** Tampered token fails. The untouched token with odd spacing still passes.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-029 RSA token checked against a public key

- **Requirement(s)** FR-14
- **Type** Unit
- **Automated by** SignatureVerifierTest#roundTripsRsaWithPublicKey, SignatureVerifierTest#rejectsRsaTokenWithOtherPublicKey
- **Preconditions** Two different RSA key pairs.
- **Steps**

    1. Sign with key pair A and verify with public key A.
    2. Verify the same token with public key B.

- **Expected** Public key A passes. Public key B fails.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** Medium

### TC-030 alg "none" and unsupported algorithms are refused

- **Requirement(s)** FR-15, NFR-4
- **Type** Unit
- **Automated by** SignatureVerifierTest#refusesAlgNone, SignatureVerifierTest#reportsUnsupportedAlgorithm, SignatureVerifierTest#reportsMissingAlgorithmInsteadOfUnsignedToken
- **Preconditions** None.
- **Steps**

    1. Verify a token with alg "none" and the key "anything".
    2. Verify a token with alg ES256.
    3. Verify tokens with header {} and {"alg":null}.

- **Expected** All are invalid. Messages mention "none", read "Unsupported algorithm: ES256", and say the header has no alg value.
- **Actual** All 3 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-031 Missing key and broken token are explained

- **Requirement(s)** FR-15, FR-4
- **Type** Unit
- **Automated by** SignatureVerifierTest#explainsMissingKey, SignatureVerifierTest#reportsMalformedTokenInsteadOfThrowing
- **Preconditions** None.
- **Steps**

    1. Verify an HS256 token with an empty key.
    2. Verify the text "not-a-token".

- **Expected** "Enter the secret that was used to sign this token", and an invalid result for the broken token. No exception reaches the caller.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-032 Signature check is separate from expiry

- **Requirement(s)** FR-15
- **Type** Unit
- **Automated by** SignatureVerifierTest#checksSignatureIndependentlyOfTimeClaims, SignatureVerifierTest#allowsInspectingMalformedDateClaimsButReportsVerificationError
- **Preconditions** None.
- **Steps**

    1. Verify a correctly signed token with exp in 1970 and nbf, iat in 2100.
    2. Sign a token whose exp is "not a date", decode it, then verify it.

- **Expected** The first token verifies (expiry is shown on the Decode screen, not by the verifier). The string exp still decodes for inspection, and verification returns an invalid result starting "Could not verify:" instead of crashing.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** Medium

### TC-033 Send the decoded token to the Verify screen

- **Requirement(s)** FR-16
- **Type** JavaFX control check
- **Automated by** Separate JavaFX control check
- **Preconditions** App running. A token decoded on the Decode screen.
- **Steps**

    1. Click "Verify signature" on the Decode screen.

- **Expected** The Verify screen opens with the same token in its input box.
- **Actual** Verify opened with the exact Payments token from Decode already filled in.
- **Status** Pass
- **Priority** Medium

### TC-034 Save a token with a label

- **Requirement(s)** FR-17
- **Type** Unit
- **Automated by** InMemoryTokenRepositoryTest#savesAndFindsToken, InMemoryTokenRepositoryTest#blankLabelBecomesUntitled, InMemoryTokenRepositoryTest#rejectsEmptyToken
- **Preconditions** Empty repository.
- **Steps**

    1. Save "  Login token " with "abc.def.ghi ".
    2. Save with a blank label.
    3. Save a blank token.

- **Expected** Label and token are trimmed and listed. Blank label becomes "Untitled token". Blank token is rejected.
- **Actual** All 3 mapped JUnit invocations passed. Save to workspace accepted the label Payments demo and acknowledged the save. Workspace showed the new row.
- **Status** Pass
- **Priority** Medium

### TC-035 Find saved tokens by label, newest first

- **Requirement(s)** FR-18
- **Type** Unit
- **Automated by** InMemoryTokenRepositoryTest#searchMatchesLabelIgnoringCase, FileTokenRepositoryTest#keepsSaveTimeAndOrderAfterReload
- **Preconditions** Repository with "Staging admin" and "Prod reader".
- **Steps**

    1. Search "ADMIN".
    2. Search "".
    3. Save two tokens a day apart, reopen the file, list them.

- **Expected** Search is case insensitive and returns one hit; empty search returns all. List is newest first and save times are kept.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** Medium

### TC-036 Rename and delete a saved token

- **Requirement(s)** FR-19
- **Type** Unit
- **Automated by** InMemoryTokenRepositoryTest#renamesAndDeletes
- **Preconditions** One saved token.
- **Steps**

    1. Rename to "new".
    2. Rename to " ".
    3. Delete it twice.

- **Expected** Rename works, blank rename returns false, first delete returns true, second returns false, list is empty.
- **Actual** One mapped JUnit invocation passed. Workspace renamed Payments demo to Restart test and deleted the Expired QA sample.
- **Status** Pass
- **Priority** Low

### TC-037 Sample tokens decode and verify

- **Requirement(s)** FR-17
- **Type** Integration
- **Automated by** InMemoryTokenRepositoryTest#sampleDataDecodesAndVerifiesWithDemoSecret
- **Preconditions** Repository built with sample data.
- **Steps**

    1. Decode each of the 3 sample tokens.
    2. Verify each with "jwtoffline-demo-secret".

- **Expected** Three tokens, all decode, all verify. Checks repository, decoder, and verifier together.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** Low

### TC-038 Workspace table and opening a saved token

- **Requirement(s)** FR-18, FR-20
- **Type** JavaFX control check
- **Automated by** Separate JavaFX control check
- **Preconditions** App running with the sample tokens in the workspace.
- **Steps**

    1. Open the Workspace screen and check the columns.
    2. Type "pay" in the filter box.
    3. Double click the remaining row.
    4. Go back, select a row, click "Open in decoder".

- **Expected** Columns show label, algorithm, status, and save time. Filter leaves only "Payments service (HS512)". Both double click and the button open the token on the Decode screen.
- **Actual** Four workspace columns displayed. PAY returned one row. Double-click and Open in decoder both opened the Payments token.
- **Status** Pass
- **Priority** Medium

### TC-039 Recent history on the Home screen

- **Requirement(s)** FR-21
- **Type** Unit
- **Automated by** TokenHistoryTest#newestFirstWithoutDuplicates, TokenHistoryTest#deduplicatesBearerAndRawTokens, TokenHistoryTest#dropsOldestPastLimit, TokenHistoryTest#ignoresBlankTokens, TokenHistoryTest#limitMustBePositive
- **Preconditions** Empty TokenHistory.
- **Steps**

    1. Add a, b, a.
    2. Add "  Bearer a.b.c", "a.b.c", and "  bEaReR   a.b.c  ".
    3. With limit 2, add 1, 2, 3.
    4. Add a blank token and null.
    5. Create a history with limit 0.

- **Expected** Order is a, b with no duplicate. All Bearer forms count as one token. With limit 2 the list is 3, 2. Blank and null are ignored. Limit 0 is rejected. The app uses the default limit of 20.
- **Actual** All 5 mapped JUnit invocations passed. Home showed the generated token first and the reopened Payments token second, with no duplicate.
- **Status** Pass
- **Priority** Low

### TC-040 Workspace survives closing and reopening

- **Requirement(s)** FR-22
- **Type** Unit
- **Automated by** FileTokenRepositoryTest#savedTokensSurviveReopening, FileTokenRepositoryTest#renameAndDeleteArePersisted, FileTokenRepositoryTest#searchWorksAfterReload
- **Preconditions** Temporary folder from JUnit @TempDir.
- **Steps**

    1. Save a token, then open a new FileTokenRepository on the same file.
    2. Save two, rename one, delete the other, reopen.
    3. Save two, reopen, search.

- **Expected** Reopened repository has the same tokens with the same ids, labels, and times. Rename and delete are kept. Search works on reloaded data.
- **Actual** All 3 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-041 First launch creates the workspace file

- **Requirement(s)** FR-22
- **Type** Unit
- **Automated by** FileTokenRepositoryTest#firstLaunchCreatesFileWithSampleTokens, FileTokenRepositoryTest#missingFileWithoutSeedingStartsEmpty
- **Preconditions** File and its folder do not exist.
- **Steps**

    1. Open with sample seeding on.
    2. Open with sample seeding off.

- **Expected** With seeding, the folder and file are created and hold the 3 sample tokens. Without seeding, the workspace is empty and no file is written until the first save.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** Medium

### TC-042 Damaged workspace file does not stop the app

- **Requirement(s)** FR-22, NFR-5
- **Type** Unit
- **Automated by** FileTokenRepositoryTest#corruptFileStartsEmptyAndKeepsBackup, FileTokenRepositoryTest#entryWithMissingFieldsIsTreatedAsCorrupt
- **Preconditions** workspace.json contains "{ this is not json" or an entry with no token.
- **Steps**

    1. Open the repository on the damaged file.

- **Expected** Workspace starts empty, a warning is available, and the old file is copied to workspace.json.corrupt so nothing is lost.
- **Actual** All 2 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-043 Saved tokens are there after restarting the app

- **Requirement(s)** FR-22
- **Type** JavaFX control check
- **Automated by** Separate JavaFX control check
- **Preconditions** Start the app against a new temporary home directory so the three sample entries are seeded.
- **Steps**

    1. Save a decoded sample under a new label.
    2. Rename the saved token to Restart test and delete another sample token.
    3. Close the first process and launch another using the same temporary home.
    4. Search for both labels and reopen Restart test.

- **Expected** Restart test reopens with the original token. The deleted sample stays absent.
- **Actual** A separate JVM reopened the renamed Restart test token with its original contents. The deleted sample stayed absent.
- **Status** Pass
- **Priority** High

### TC-044 Side navigation keeps each screen's input

- **Requirement(s)** FR-23
- **Type** JavaFX control check
- **Automated by** Separate JavaFX control check
- **Preconditions** App running.
- **Steps**

    1. Paste a token on Decode.
    2. Switch to Encode, type a payload.
    3. Switch to Verify, then back to Decode and Encode.

- **Expected** One window. Every screen is reachable from the side menu, and the token and payload typed earlier are still there.
- **Actual** All five sidebar screens opened in one window. Decode input and Encode payload and result survived navigation.
- **Status** Pass
- **Priority** High

### TC-045 No networking code in the app

- **Requirement(s)** NFR-1
- **Type** Static
- **Automated by** ArchitectureTest#noSourceFileUsesNetworking, ArchitectureTest#sourcesAreFound
- **Preconditions** Tests run from the project folder.
- **Steps**

    1. Scan every .java file under src/main/java for java.net, HttpURLConnection, and Socket usage.

- **Expected** No file matches. The guard test confirms the scan actually found the source files.
- **Actual** All 2 mapped JUnit invocations passed.
- **Priority** High

### TC-046 Secrets are never written to disk

- **Requirement(s)** NFR-1
- **Type** Unit
- **Automated by** FileTokenRepositoryTest#fileStoresOnlyTokensAndLabels
- **Preconditions** Temporary folder.
- **Steps**

    1. Save a token signed with the demo secret.
    2. Read workspace.json as text.

- **Expected** The file holds the label and token but not the secret.
- **Actual** One mapped JUnit invocation passed.
- **Priority** High

### TC-047 App works with the network turned off

- **Requirement(s)** NFR-1
- **Type** Manual
- **Automated by** Manual
- **Preconditions** Built app and cached dependencies. Use a test JVM that denies socket permissions, or disconnect the network for the physical-device variant.
- **Steps**

    1. Confirm a socket connection is blocked.
    2. Start the app and decode, sign, verify and save demo tokens.

- **Expected** Every feature works with no error or delay.
- **Actual** Java 17 denied socket access in the app process. A probe connection was blocked, then the app decoded, signed, verified and saved with cached dependencies. The physical network-disconnect procedure remains unrun.
- **Priority** Medium

### TC-048 Decode an 8 KB token in under 100 ms

- **Requirement(s)** NFR-2
- **Type** Performance
- **Automated by** PerformanceTest#decodes8kbTokenUnder100ms
- **Preconditions** An HS256 token of about 8 KB built in @BeforeAll.
- **Steps**

    1. Warm up with 5 decodes.
    2. Time 21 decodes and take the median.

- **Expected** Median is under 100 ms.
- **Actual** One mapped JUnit invocation passed.
- **Priority** High

### TC-049 Verify an 8 KB token in under 100 ms

- **Requirement(s)** NFR-2
- **Type** Performance
- **Automated by** PerformanceTest#verifiesHmac8kbTokenUnder100ms, PerformanceTest#verifiesRsa8kbTokenUnder100ms
- **Preconditions** 8 KB HS256 and RS256 tokens and their keys.
- **Steps**

    1. Warm up 5 times.
    2. Time 21 verifications of each and take the median.

- **Expected** Both verify as valid and both medians are under 100 ms.
- **Actual** All 2 mapped JUnit invocations passed.
- **Priority** High

### TC-050 App starts in under 3 seconds

- **Requirement(s)** NFR-2
- **Type** Manual
- **Automated by** Manual
- **Preconditions** Typical student laptop, app built with mvn package.
- **Steps**

    1. Launch the built application in a fresh JVM and time from the JavaFX launcher to the first Home layout.
    2. Repeat for three fresh JVMs.

- **Expected** Every start is under 3 seconds.
- **Actual** Three fresh JVMs reached Home layout in 0.510 s, 0.561 s and 0.528 s. Measurements start at the JavaFX launcher and exclude Maven startup.
- **Priority** Medium

### TC-051 New user decodes a token within 30 seconds

- **Requirement(s)** NFR-3
- **Type** Usability
- **Automated by** Manual
- **Preconditions** Three classmates who have not used the app. A sample token on the clipboard.
- **Steps**

    1. Ask each person to "find out who this token belongs to" with no instructions.
    2. Time until they read the sub claim. Note anything confusing.

- **Expected** All three succeed in 30 seconds or less.
- **Actual** The three-person first-use timing session remains unrun.
- **Priority** Medium

### TC-052 Random input never crashes the logic

- **Requirement(s)** NFR-5, FR-4
- **Type** Robustness
- **Automated by** RobustnessTest#decoderOnlyThrowsJwtExceptionForRandomInput, RobustnessTest#encoderOnlyThrowsJwtExceptionForRandomJson, RobustnessTest#verifierNeverThrowsAndNeverPassesGarbage
- **Preconditions** Seeded random generators so every run uses the same inputs.
- **Steps**

    1. Send 2,000 random strings and random three part tokens to the decoder.
    2. Send 1,000 random header and payload pairs to the encoder.
    3. Send 1,000 random tokens and keys to the verifier.

- **Expected** Decoder and encoder only ever throw JwtException, which every screen catches and shows. Verifier never throws and never reports a random token as valid.
- **Actual** All 3 mapped JUnit invocations passed.
- **Status** Pass
- **Priority** High

### TC-053 Number with a huge exponent (regression for D-01)

- **Requirement(s)** NFR-5, FR-4
- **Type** Robustness
- **Automated by** RobustnessTest#hugeExponentIsReportedAsInvalidJson
- **Preconditions** None.
- **Steps**

    1. Parse {"exp":1e9999999999}.
    2. Decode and verify a token whose payload is that JSON.

- **Expected** A JwtException with a readable message. Before the fix this threw NumberFormatException, which the screens do not catch.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-054 Build and tests pass on Linux with JDK 17

- **Requirement(s)** NFR-6
- **Type** CI
- **Automated by** .github/workflows/build.yml
- **Preconditions** Push to a tracked branch.
- **Steps**

    1. GitHub Actions runs mvn -B verify on ubuntu-latest with Temurin 17.

- **Expected** Build succeeds and the JaCoCo report is uploaded.
- **Actual** Linked GitHub Actions run succeeded on Ubuntu with Temurin 17 for prototype commit 389c5d3.
- **Priority** Medium

### TC-055 App runs on Windows and macOS

- **Requirement(s)** NFR-6
- **Type** Manual
- **Automated by** Manual
- **Preconditions** One Windows and one macOS machine with JDK 17 or newer.
- **Steps**

    1. Clone the repo and run mvn javafx:run.
    2. Decode, encode, verify, and save a token.

- **Expected** App starts and every screen works on both systems.
- **Actual** The Windows JavaFX flow exercised all five screens. macOS launch and interaction remain unrun. Linux evidence is the JDK 17 CI build in TC-054.
- **Priority** Medium

### TC-056 Logic packages have no UI code

- **Requirement(s)** NFR-7
- **Type** Static
- **Automated by** ArchitectureTest#corePackageHasNoUiCode, ArchitectureTest#workspacePackageHasNoUiCode
- **Preconditions** Tests run from the project folder.
- **Steps**

    1. Scan core and workspace sources for javafx imports.

- **Expected** No file in core or workspace imports JavaFX.
- **Actual** All 2 mapped JUnit invocations passed.
- **Priority** Medium

### TC-057 Line coverage of core and workspace is at least 80%

- **Requirement(s)** NFR-7
- **Type** Coverage
- **Automated by** JaCoCo (mvn verify)
- **Preconditions** Full test suite runs.
- **Steps**

    1. Run mvn verify.
    2. Open target/site/jacoco/index.html and read line coverage for the core and workspace packages.

- **Expected** Both packages are at 80% line coverage or higher.
- **Actual** JaCoCo measured 97.73% core and 93.71% workspace line coverage. JavaFX UI measured 0.00% in Maven.
- **Priority** Medium

### TC-058 Keyboard only use and readable status

- **Requirement(s)** NFR-8
- **Type** Manual
- **Automated by** Manual
- **Preconditions** App running. Mouse unplugged.
- **Steps**

    1. Use Tab, Shift+Tab, Enter, and Space to decode, encode, verify, and save.
    2. Check text contrast of banners with a contrast checker.
    3. Focus Recent tokens on Home, select a row and press Enter.

- **Expected** Every action is reachable by keyboard. Text meets WCAG AA. Status banners use words, not only color.
- **Actual** Tab, Shift+Tab and Space operated the sidebar. Enter reopened the selected recent token in Decode on the corrected build (TC-062). Success, error and warning banners used words and had contrast ratios of 4.70:1, 5.72:1 and 5.82:1. Full keyboard and WCAG assessment remains open.
- **Priority** Low

### TC-059 Failed workspace writes preserve state and permit retry

- **Requirement(s)** FR-22, NFR-5
- **Type** Unit
- **Automated by** FileTokenRepositoryTest#failedWritesPreserveTokensAndAllowRetry
- **Preconditions** A temporary workspace has a saved token and the storage directory can be temporarily blocked.
- **Steps** Save a token, block the storage directory, attempt save/rename/delete, restore access, and retry.
- **Expected** Failed writes raise JwtException, preserve the original tokens and file, and allow a later successful retry.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-060 Initial workspace write failure allows startup

- **Requirement(s)** FR-22, NFR-5
- **Type** Unit
- **Automated by** FileTokenRepositoryTest#initialWriteFailureProducesWarningInsteadOfStoppingStartup
- **Preconditions** A file occupies the path where a new workspace directory would be created.
- **Steps** Open a first-launch workspace whose storage directory is blocked by a file.
- **Expected** Construction succeeds with an empty repository and warning instead of an uncaught exception.
- **Actual** One mapped JUnit invocation passed.
- **Status** Pass
- **Priority** High

### TC-061 Show the corrupt-workspace warning in the app

- **Requirement(s)** FR-22, NFR-5
- **Type** JavaFX application check
- **Automated by** Separate JavaFX control check
- **Preconditions** Use a temporary home directory with a malformed .jwtoffline/workspace.json file.
- **Steps**

    1. Launch the app using the temporary home.
    2. Open Workspace and check the table and status message.
    3. Check for workspace.json.corrupt alongside the original.

- **Expected** Home opens and Workspace shows an empty list with a readable warning. The original data is retained in a .corrupt copy.
- **Actual** With malformed workspace JSON, Home opened and Workspace showed an empty list and a readable warning. The corrupt copy was retained.
- **Status** Pass
- **Priority** High

### TC-062 Reopen a recent token using Enter

- **Requirement(s)** FR-21, NFR-8
- **Type** JavaFX keyboard regression
- **Automated by** Separate JavaFX control check
- **Preconditions** Open the Windows app with a sample token in Home history. Focus the Recent tokens list.
- **Steps**

    1. With no row selected, press Enter.
    2. Select a row with the keyboard and press Enter. Compare the Decode input with the selected token.
    3. Return to Home and double-click a history row.

- **Expected** Enter with no selection keeps Home open. Enter on a selected row and double-click both load the corresponding token in Decode.
- **Actual** On the original build, pressing Enter with a token selected left Home open. On the corrected build, Enter opened Decode with the exact selected token. Enter with no selection kept Home open, and double-click opened the selected token in Decode.
- **Status** Pass
- **Priority** Medium

### TC-063 Reload and edit a workspace of 1,000 records

- **Requirement(s)** FR-18, FR-22, NFR-9
- **Type** Repository benchmark
- **Automated by** Separate Java workspace benchmark
- **Preconditions** Windows with JDK 17 and the built app. Create temporary JSON workspaces with 100 and 1,000 uniquely labeled, timestamped demo JWT records. Every tenth label starts with Target.
- **Steps**

    1. Warm up three times, then time 11 reload, label-search and persisted-rename cycles for each file.
    2. Check row counts, newest-first order and the exact case-insensitive filter results. Reopen after each rename.
    3. Save and delete one additional token and reopen the file after each change.

- **Expected** At 1,000 rows, median reload and persisted rename each take under 500 ms and median search takes under 100 ms. Filtering returns 10 or 100 rows as appropriate. Save, rename and delete persist with the expected counts.
- **Actual** At 100 records, median reload was 0.73 ms, filtering was 0.04 ms and persisted rename was 1.97 ms. At 1,000 records, median reload was 2.82 ms, filtering was 0.23 ms and persisted rename was 4.56 ms. Both files reopened with the expected counts and saved changes. The filter returned 10 and 100 matching rows respectively.
- **Status** Pass
- **Priority** Medium

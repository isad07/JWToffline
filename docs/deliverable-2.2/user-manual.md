# JWTOffline user manual

## Install and start

1. Install JDK 17 and Apache Maven. Check that `java -version` and `mvn -version` work in your terminal and that Maven is using Java 17.
2. Clone `https://github.com/isad07/JWToffline.git`, enter the `JWToffline` folder, and run `git checkout ITR2.2` to use the corrected Deliverable 2.2 build.
3. Run `mvn javafx:run`. The first Maven run downloads the dependencies. The app processes tokens locally once it opens.
4. To run the tests and build the JAR, use `mvn clean verify`. Open `target/site/jacoco/index.html` for line coverage.

## Home and recent tokens

Use the Home cards or the left sidebar to open Decode, Encode, Verify, or Workspace. Home lists up to 20 distinct tokens you decoded, generated, or successfully verified in the current session, newest first. To reopen one in Decode, focus **Recent tokens**, select a row with the keyboard, and press **Enter**. You can also double-click the row. Use Workspace to keep tokens across sessions.

## Decode a token

1. Open Decode and paste a compact JWT. The app accepts surrounding whitespace and a leading Bearer prefix. It displays the header and payload as soon as the token can be read.
2. Read the algorithm, encoded signature length, and time-claim banner. The time table shows local dates for `exp` (expiry), `iat` (issued at), and `nbf` (earliest use) when present.
3. Select **Copy header** or **Copy payload** to copy formatted JSON, **Verify signature** to send the token to Verify, or **Save to workspace** to enter a label. **Clear** empties the decoder.

## Build and sign a token

1. Open Encode. Enter a JSON object in Payload. Header is optional. An example payload is `{"sub":"itr22-demo","role":"tester"}`.
2. Pick HS256, HS384, HS512, RS256, RS384, or RS512. Use an HMAC secret for HS algorithms or an unencrypted PKCS#1 or PKCS#8 PEM private key for RS algorithms. Keep the PEM boundary lines.
3. Select **Generate token**. The selected algorithm sets `alg`, and the app defaults `typ` to JWT when no value is provided. If the JSON is invalid, use the reported position when available to fix it before generating again.
4. Select **Copy token** to copy the compact result or **Open in decoder** to inspect it.

## Verify a signature

1. Paste a token on Verify or open it from Decode.
2. Enter the signing secret for an HMAC token or an RSA public key in `PUBLIC KEY` or `RSA PUBLIC KEY` PEM format. For the bundled demo tokens use `jwtoffline-demo-secret`.
3. Select **Verify signature**. The result gives the verified algorithm or the reason the check failed. Inspect the time claims on Decode separately. An expired token can still have a matching signature.
4. Select **Clear** to empty the token and key fields.

## Organize the workspace

The first launch seeds three demo tokens. Type part of a label into **Search by label** to filter the table. Select a row and use **Open in decoder**, **Rename**, or **Delete**. You can also double-click a row to open it in Decode. The table shows an algorithm, a time-claim status, and a save time for each row.

The file is `~/.jwtoffline/workspace.json`, where `~` means your home directory. Saved JWTs and labels are stored alongside their IDs and timestamps. Treat this file as sensitive if you save real tokens. The app does not store the Encode or Verify key fields in the workspace file.

## Troubleshooting

- **Java or Maven cannot run.** Check your installation and PATH. Use JDK 17 for the supplied JaCoCo configuration.
- **A token will not decode.** Copy the complete token and check the three dot-separated parts. Read the error above the JSON panes.
- **A token will not verify.** Check the key and the algorithm. An RSA verification needs the public key paired with the private key used to sign. The demo secret applies to the bundled samples.
- **A workspace operation fails.** Check that your home directory has free space and that the workspace folder is writable. Retry the operation after fixing access.
- **The workspace opens empty with a warning.** Look for `workspace.json.corrupt` in the workspace folder and retain the copy before repairing the data. Back up your current file before replacing it.

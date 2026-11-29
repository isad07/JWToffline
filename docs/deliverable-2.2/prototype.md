# JWTOffline prototype

## Changes since Deliverable 2.1

- Home reopens the selected recent token in Decode when the user presses Enter with the list focused. Double-click also opens the token.
- Decode displays the algorithm and the number of encoded signature characters. Empty signatures are labeled as such.
- Encode reports JSON syntax positions where available, so the input can be corrected before signing.
- Workspace shows a warning on startup when the saved data cannot be read. It starts empty and keeps a copy of the damaged file when possible.
- Workspace changes are rolled back in memory when saving to disk fails. The user can retry when the storage problem is corrected.

The five screens share one JavaFX window. Core JWT logic handles JSON, encoding, decoding, claims and signatures. The Workspace uses a local JSON file behind a repository interface, and Home history remains in memory for the session.

## JavaFX screenshots

The images were captured from the running JavaFX app on Windows at 1100 × 720 using the bundled sample tokens and a generated demo token.

1. [Home](screenshots/01-home.png) shows the four tool shortcuts, sidebar, and empty session history at startup.
2. [Decode](screenshots/02-decode.png) shows the bundled Payments token, formatted JSON, local time claims, and its HS512 signature length of 86 characters.
3. [Encode](screenshots/03-encode.png) shows an HS256 token generated from the test subject `itr22-demo`.
4. [Verify](screenshots/04-verify.png) shows the Payments token verified using the bundled demonstration secret.
5. [Workspace](screenshots/05-workspace.png) shows the renamed Restart test entry and the confirmation after deleting the Expired QA sample from the temporary test workspace.

## Keyboard verification

TC-062 captured the [selected demo token on Home](screenshots/06-home-recent-selected.png) and the [same token in Decode after pressing Enter](screenshots/07-decode-after-enter.png).

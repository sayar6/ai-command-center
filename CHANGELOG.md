# Changelog

## Unreleased

- Updated the relay WebSocket library to ws 8.23.1, which fixes a memory exhaustion issue (GHSA-37g9-w4hg-h9qr).
- Wi-Fi access: the access code travels after “#” in the pairing link and is accepted only in the Authorization header; the bridge refuses connections from public addresses, sends a Content-Security-Policy and other security headers, and no longer starts by itself on a different network. Approving a phone for internet access now asks to compare fingerprints first.
- Added `Resources/sign-local.sh --remove` to delete the local signing certificate and its trust setting.
- Repository checks now build the Mac app with the Xcode 26 SDK, run the routing and phone bridge tests, run and audit the relay, and Dependabot watches npm, Docker and GitHub Actions.
- Split the Codex argument list into steps so the app also compiles with the Swift toolchain shipped in older Xcode releases.
- Added CodeQL code scanning for Swift, JavaScript and GitHub Actions workflows.
- The phone page picks up a new access link opened in a tab that is already showing the board, and `sign-local.sh --remove` reports when the certificate's trust setting could not be removed.

## 0.7.29 (build 52) · 2026-12-02

- Added an anonymised interface screenshot to the README files.
- Added a link to the Telegram community and support group.
- Added a Ukrainian desktop interface and Ukrainian setup and project guides.

## 0.7.26 (build 49) · 2026-12-02

- Initial public source release. Manage projects on a Mac, run Codex CLI or Claude Code, and pass an implementation request from a read-only architect to a developer. Blocked requests remain unsuccessful. Includes Android 0.7.2 (build 25), Wi-Fi access and a self-hosted relay with no preconfigured endpoint. English is the default, with installation guides in eleven languages.

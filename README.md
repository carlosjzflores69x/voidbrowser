# VoidBrowser
**Made with claude.**

**Your browser. Your data. Nobody else's.**


A privacy-focused browser for Windows and iOS. VoidBrowser collects no telemetry, analytics, or account data.

## What makes Void different

1. **No accounts or sign-ins.**
2. **No telemetry or analytics.** VoidBrowser does not send browsing data to its own servers.
3. **Local data.** Bookmarks, history, and settings are stored on-device in an encrypted database.

## Features

- **Tabbed browsing, bookmarks, and history** — Stored locally in a SQLCipher-encrypted database.
- **HTTPS-only navigation** — Blocks HTTP navigations unless the user allows them for a site.
- **Fingerprint and cookie scripts** — Best-effort JavaScript protections; these do not replace browser-engine privacy controls.

## Platform support

- **Windows 10/11:** Uses WebView2 (Chromium). Native request interception applies the bundled EasyList and EasyPrivacy filters.
- **iOS:** Uses Apple's WKWebView. Browsing, tabs, local bookmarks/history, and HTTPS-only navigation are available. iOS does not currently have native request interception in this app, so ad/tracker filter rules and blocked-request counts are not active. WebKit/iOS controls cookie and WebRTC behavior; VoidBrowser does not currently guarantee WebRTC leak prevention or the same fingerprint resistance as on Windows.

The iOS build is currently intended for the iOS Simulator. It is not signed for App Store or device distribution.

## Download

Download the latest Windows installer from [GitHub Releases](https://github.com/carlosjzflores69x/voidbrowser/releases). iOS Simulator builds are published as workflow artifacts.

## Build from source

### Prerequisites

- [Node.js](https://nodejs.org/) 20.x
- [pnpm](https://pnpm.io/) 10.x
- [Rust](https://rustup.rs/) stable toolchain
- Windows 10/11 with [WebView2 runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
- For iOS Simulator builds: macOS with Xcode and the iOS Simulator

### Steps

```bash
git clone https://github.com/glebschkv/voidbrowser.git
cd voidbrowser
pnpm install
pnpm tauri build
```

On Windows, the installer will be in `src-tauri/target/release/bundle/nsis/`.

On macOS, initialize and build the iOS Simulator app:

```bash
pnpm tauri ios init
pnpm tauri ios build --target aarch64-apple-ios-sim --debug
```

The iOS Simulator build and Rust tests also run in the `iOS Simulator` GitHub Actions workflow. Download its `voidbrowser-ios-simulator` artifact to try the `.app` in the Simulator.

## Privacy

VoidBrowser collects no data. Period. No telemetry, no analytics, no crash reports, no accounts. We have no servers — there is nothing to subpoena, hack, or breach. See [PRIVACY.md](PRIVACY.md) for the full policy.

## Tech stack

| Layer | Technology |
|-------|-----------|
| App framework | Tauri v2 |
| Backend | Rust |
| Frontend | SolidJS + TypeScript |
| CSS | Tailwind CSS 4 |
| Ad blocking | adblock (Brave's engine) |
| Encrypted storage | SQLCipher |
| Encryption | ChaCha20-Poly1305 + Argon2 |

## License

[Mozilla Public License 2.0](LICENSE)

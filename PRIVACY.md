# VoidBrowser Privacy Notes

VoidBrowser does not send telemetry, analytics, crash reports, account data, or browsing history to its own servers. This does not cover requests made by websites you visit or by the operating system and its embedded web engine.

## Local storage

Bookmarks, history, and settings are stored in a local SQLCipher-encrypted database. VoidBrowser uses the operating-system credential store for the encryption key when available and falls back to a key file in the app data directory if the credential store cannot be used. On iOS, app data is kept within the iOS app sandbox.

## Browsing data

Web browsing runs in an embedded system web engine. Windows uses WebView2 in incognito mode. iOS uses Apple's WKWebView, and storage lifecycle and tracking protections are subject to WebKit and iOS behavior. VoidBrowser does not promise that all iOS web data is erased when the app closes.

## Network requests and protections

Page navigation is initiated by the user. EasyList and EasyPrivacy rules are bundled with the app and are not fetched as background updates. Windows uses native WebView2 request interception for those rules and disables WebView2 SmartScreen. The iOS version currently has no native request interception, so its bundled ad/tracker rules are not enforced. It also does not guarantee WebRTC leak prevention or Windows-equivalent fingerprint resistance.

Websites, WebView2, WebKit, and the operating system may make their own network requests and apply their own policies. VoidBrowser cannot control or make guarantees about those requests.

## License

This project is licensed under the Mozilla Public License 2.0. You can read the source code and verify the app's behavior.

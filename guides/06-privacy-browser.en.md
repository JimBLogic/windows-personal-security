# Windows privacy and safer browsing

[Español](06-privacy-browser.es.md) · [Home](../README.md) · [Tool catalog](../tools.en.md)

**Estimated time:** 20–30 min · No additional privileges for the basic path; no tests performed on your device.

## 1. Review Windows app permissions

![Privacy and security settings guide](../assets/privacy.en.svg)

Open Settings → Privacy & security. Review Camera, Microphone and Location under app permissions. Decide per application instead of denying access indiscriminately; a voice chat, meeting or game may need the microphone. Windows desktop applications are not always individually controlled by these settings. [Official guidance](https://support.microsoft.com/en-us/windows/privacy/windows-privacy-settings-that-apps-use).

Review Diagnostics & feedback. Optional diagnostic data and required telemetry are different; disable optional sharing if that matches your preferences and the control is available, without blocking updates or disabling security services. [Microsoft explanation](https://support.microsoft.com/en-us/windows/privacy/diagnostics-feedback-and-privacy-in-windows).

## 2. Firefox + uBlock Origin (free route)

![Firefox privacy panel guide](../assets/browser.en.svg)

**Visual reference from Mozilla Support** · [Global tracking protection settings](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_adjust-your-global-enhanced-tracking-protection-settings). Identify the shield and the active mode. Compare Standard and Strict before changing anything.

1. Install Firefox from its [official download page](https://www.mozilla.org/en-US/firefox/new/), or update your existing copy via its Help → About Firefox page. Don't import every old add-on.
2. Open Settings → Privacy & Security. Begin with Enhanced Tracking Protection Standard; try Strict only if it matches your needs, and test logins/video afterward.
3. Install [uBlock Origin](https://github.com/gorhill/uBlock) from the official Mozilla Add-ons link in the project's README, check the publisher and permissions, then leave standard lists initially. Avoid overlapping blockers. Browser support differs; don't assume that full uBlock Origin is available on every Chromium browser.
4. Open a familiar site and inspect Firefox's shield and the extension's local summary. A tracker count is not a universal privacy score. If a site breaks, diagnose that site and revert the narrow change rather than lowering all protections.

[Firefox official ETP guide](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop).

## 3. Choose fewer tools well

Use bookmarks to official login pages, a password manager and MFA (chapter 02). For sensitive communication use a suitable encrypted channel (Signal or appropriately encrypted Proton Mail). Optional services do not replace basic patching, backups or account security.

**Verification:** test a normal site login, video playback and a voice call after changes; keep privacy settings and results locally. Do not publish cookies, browsing history or account identifiers.

**Advanced:** a separate browser profile for banking or other high-value tasks can reduce extension exposure. A profile is not a security sandbox or an anonymity guarantee; do not install extensions you cannot justify.

[Back to guide](../README.md) · [Sources and attribution](../SOURCES.en.md)

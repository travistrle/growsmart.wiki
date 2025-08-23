# How to release

## Pre-Release

### MacOS

When downloading and attempting to open the macOS .dmg file built via GitHub Actions (using electron-builder), users encounter a "damaged" error message, preventing the app from launching. This is caused by macOS Gatekeeper security features, which flag unsigned and unnotarized apps downloaded from the internet as potentially unsafe. Locally built versions work fine because they bypass these quarantine checks.

* **Symptoms:** Error like "GrowSmart.app is damaged and can't be opened. You should move it to the Trash."
* **Root Cause:** The app lacks code signing with an Apple Developer ID certificate and notarization (Apple's automated malware scan). This is common for unsigned Electron apps in CI environments.

**Quick Workaround for Testing**
For development or internal testing, bypass Gatekeeper's quarantine on the downloaded app:

1. Download and mount the .dmg file.
2. In Terminal, run:

`xattr -cr /Application/GrowSmart.app`

This removes the quarantine attributes, allowing the app to open. Alternatively, right-click the app and select "Open" to prompt macOS to allow it.
Note: This is not suitable for end-user distribution, as it requires manual steps and doesn't address security concerns.

**Proper Solution for Distribution**

To eliminate the error entirely and ensure smooth installation for users:

1. Enroll in Apple Developer Program: Sign up at [developer.apple.com](https://developer.apple.com/programs/) ($99/year) to obtain a Developer ID Application certificate.
2. Configure Code Signing and Notarization:
* Update your package.json under the "build" section:

```json
"build": {
  // ... existing config
  "mac": {
    "target": ["dmg"],
    "hardenedRuntime": true,
    "gatekeeperAssess": false,
    "entitlements": "build/entitlements.mac.plist",  // Create this plist file with app entitlements
    "entitlementsInherit": "build/entitlements.mac.plist"
  }
}
```
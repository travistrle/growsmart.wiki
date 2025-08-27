# How to release

## Common Commands

```bash
# Install github commandline
$ brew install gh

# update package.json file to the correct version
# create mr
$ git tag v1.0.0 && git push --tags
$ gh release create v1.0.0 --title "v1.0.0" --notes "Release notes here" --prerelease
$ git tag -d v0.0.1-alpha.1
$ git push --delete origin v0.0.1-alpha.1
```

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
  "mac": {
    "target": ["dmg"],
    "hardenedRuntime": true,
    "gatekeeperAssess": false,
    "entitlements": "build/entitlements.mac.plist",
    "entitlementsInherit": "build/entitlements.mac.plist"
  }
}
```

* Example entitlements.mac.plist (create in build/ folder):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
  <true/>
  <key>com.apple.security.cs.allow-jit</key>
  <true/>
</dict>
</plist>
```

3. Set Up Secrets in GitHub:

Export your Developer ID certificate as a .p12 file and base64-encode it.
In GitHub repo settings > Secrets > Actions, add:

CSC_LINK: Base64-encoded certificate.
CSC_KEY_PASSWORD: Certificate password.
APPLE_ID: Your Apple ID email.
APPLE_APP_SPECIFIC_PASSWORD: App-specific password (generate at appleid.apple.com).
APPLE_TEAM_ID: Your team ID from developer.apple.com.

4. Update GitHub Workflow:

* In release.yml, modify the macOS build command to enable signing:

```yaml
- name: Build and publish macOS
  run: pnpm run build:mac -- --publish always --mac-sign
  env:
    GH_TOKEN: ${{ secrets.GH_TOKEN }}
    CSC_LINK: ${{ secrets.CSC_LINK }}
    CSC_KEY_PASSWORD: ${{ secrets.CSC_KEY_PASSWORD }}
    APPLE_ID: ${{ secrets.APPLE_ID }}
    APPLE_APP_SPECIFIC_PASSWORD: ${{ secrets.APPLE_APP_SPECIFIC_PASSWORD }}
    APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
```

5. Rebuild and Test: Trigger a new release. The build will now sign the app and notarize it with Apple, making the .dmg Gatekeeper-compliant.

**Resources:**

* Electron Builder Code Signing Guide: [electron.build/code-signing](https://www.electron.build/code-signing)
* Apple Notarization Docs: [developer.apple.com/documentation/security/notarizing_macos_software_before_distribution](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)

This setup ensures your app installs seamlessly on macOS without warnings, ideal for production releases. For alphas, the workaround suffices.


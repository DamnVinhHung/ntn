---
title: Breaking Gatekeeper
description: Running unverified app bundles and executables on macOS
---
By default, an app bundle must be:
1. Code signed by a Developer ID certificate
2. Sent to Apple for malware scan and get approved

Otherwise, it will be blocked by Gatekeeper.

## Short answer

Gatekeeper looks for quarantine extended attributes before any further checks.
The following command will remove such flag and unblock any app.
```sh
xattr -cr /Path/To/Bundle.app
```

Apple Silicon users:
If the app is not signed, or was modified, you must self-sign it (again) with this command
```sh
codesign --force --deep --sign - /Path/To/Bundle.app
```

## Known workarounds

(On arm64 macOS, AMFI enforces code integrity and block "No signature" and "Broken signature" apps in all cases)

### macOS < 10.12 (verification needed)

|                                        | Note                                                                                                          | No signature | Broken signature | Self-signed | Developer ID signed | Approved by Apple |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------ | ---------------- | ----------- | ------------------- | ----------------- |
| Double click                           |                                                                                                               | ❌            | ❌                | ❌           | ❌                   | ✔️                |
| Context menu > Open<br>(Control-click) | User is warned before opening for first time                                                                  | ❌            | ❌                | ✔️          | ✔️                  | ✔️                |
| Open Anyway                            | User is warned before opening for first time                                                                  | ❌            | ❌                | ✔️          | ✔️                  | ✔️                |
| Allow From Anywhere                    | Sets Gatekeeper and XProtect to permissive mode<br>Installing `EnableAssessment=false` profile works the same | ✔️           | ✔️               | ✔️          | ✔️                  | ✔️                |
| Clear extended attributes              |                                                                                                               | ✔️           | ✔️               | ✔️          | ✔️                  | ✔️                |

### macOS < 15.0

|                                        | Note                                                                                                                                                                                                                 | No signature | Broken signature | Self-signed | Developer ID signed | Approved by Apple |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------------- | ----------- | ------------------- | ----------------- |
| Double click                           |                                                                                                                                                                                                                      | ❌            | ❌                | ❌           | ❌                   | ✔️                |
| Context menu > Open<br>(Control-click) | User is warned before opening for first time                                                                                                                                                                         | ❌            | ❌                | ✔️          | ✔️                  | ✔️                |
| Open Anyway                            | User is warned before opening for first time                                                                                                                                                                         | ❌            | ❌                | ✔️          | ✔️                  | ✔️                |
| Allow From Anywhere                    | Sets Gatekeeper and XProtect to permissive mode<br>Hidden from Settings UI.<br>`spctl --global-disable` unhides it and set to Anywhere<br>Installing `EnableAssessment=false` profile unhides it and set to Anywhere | ✔️           | ✔️               | ✔️          | ✔️                  | ✔️                |
| Clear extended attributes              |                                                                                                                                                                                                                      | ✔️           | ✔️               | ✔️          | ✔️                  | ✔️                |

### macOS >= 15.0

|                                        | Note                                                                                                                                                                                                                                                                         | No signature | Broken signature | Self-signed | Developer ID signed | Approved by Apple |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------------- | ----------- | ------------------- | ----------------- |
| Double click                           |                                                                                                                                                                                                                                                                              | ❌            | ❌                | ❌           | ❌                   | ✔️                |
| Context menu > Open<br>(Control-click) |                                                                                                                                                                                                                                                                              | ❌            | ❌                | ❌           | ❌                   | ✔️                |
| Open Anyway                            | User is warned before opening for first time                                                                                                                                                                                                                                 | ❌            | ❌                | ✔️          | ✔️                  | ✔️                |
| Allow From Anywhere                    | Sets Gatekeeper to permissive mode<br>Hidden from Settings UI.<br>`spctl --master-disable` unhides it, but doesn't automatically set to Anywhere. User is warned before changing this setting.<br>Installing `EnableAssessment=false` profile unhides it and set to Anywhere | ✔️           | ✔️               | ✔️          | ✔️                  | ✔️                |
| Clear extended attributes              |                                                                                                                                                                                                                                                                              | ✔️           | ✔️               | ✔️          | ✔️                  | ✔️                |


## Conclusions

[There's no way to disable Gatekeeper or XProtect](https://eclecticlight.co/2026/08/06/can-you-disable-gatekeeper-and-xprotect/).
You can run apps if you try hard enough, but you can't stop those security checks from happening.

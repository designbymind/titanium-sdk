# Local SDK additions

All local SDK source work is consolidated in this checkout on branch
`feat/ios-sdk-additions`, based on `14_0_0_GA` (269fc733a8).
The additions are tracked on this local feature branch and have not been pushed
upstream. No SDK/app build, global installation, or GitHub publication was
performed during consolidation.

## iOS notifications

- Native proxy, overlay, host ownership, keyboard/safe-area and rotation layout:
  [TiUINotificationProxy.swift](../iphone/Classes/TiUINotificationProxy.swift).
- Capsule, glass appearance, animations, symbols/weights and swipe actions:
  [TiUINotificationCard.swift](../iphone/Classes/TiUINotificationCard.swift).
- Duration constants: `iphone/Classes/UIModule.m`.
- App target source registration: `iphone/iphone/Titanium.xcodeproj/project.pbxproj`.
- API: `apidoc/Titanium/UI/Notification.yml` and `apidoc/Titanium/UI/UI.yml`.
- Tests: `tests/Resources/ti.ui.notification.test.js`, registered in `tests/Resources/app.js`.
- Demos: `tests/manual/notifications/` (Classic and Alloy).
- Design/Android parity notes: [ios-notification.md](ios-notification.md).
- Usage guide and patch/install records: sibling `TitaniumSDK-14-notifications-artifacts/`.

## Navigation subtitles

- `Window.subtitle` and `Window.largeSubtitle` implementation:
  [TiUIWindowProxy.m](../iphone/TitaniumKit/TitaniumKit/Sources/Modules/TiUIWindowProxy.m).
- API: `apidoc/Titanium/UI/Window.yml`.
- Tests: `tests/Resources/ti.ui.navigationwindow.test.js`.
- Demo: `tests/manual/navigation-subtitles/`.
- Retained compiled framework: `iphone/TitaniumKit/build/TitaniumKit.xcframework`.
- Patch/install records: sibling `TitaniumSDK-14-subtitles-artifacts/`.

## iOS system font weights

- All nine system weights support upright and italic styles. `normal` aliases `regular`.
- Implementation: [WebFont.m](../iphone/TitaniumKit/TitaniumKit/Sources/API/WebFont.m).
- API and regression coverage: `apidoc/Titanium/UI/Font.yml` and `tests/Resources/ti.ui.label.test.js`.

## Button configuration

- `ButtonConfiguration.ellipsize`:
  [TiUIiOSButtonConfigurationProxy.m](../iphone/Classes/TiUIiOSButtonConfigurationProxy.m).
- Button size/layout invalidation for configuration/title changes:
  [TiUIButton.m](../iphone/Classes/TiUIButton.m).
- API: `apidoc/Titanium/UI/iOS/ButtonConfiguration.yml`.
- Tests: `tests/Resources/ti.ui.button.test.js`.

## Preservation and dependencies

The former button-configuration checkout already contained the union of all
three checkouts' uncommitted source files, verified byte-for-byte. Dependencies
are now physically owned by this checkout's `node_modules/`; no old-directory
symlink is required. Additional ignored files and compiled framework output were
also retained. The upstream origin is `https://github.com/tidev/titanium-sdk.git`.

Restorable snapshots (including each original `.git`, index and working files)
and the SHA-256 verification manifest are kept in sibling
`Backups/SDK-source-consolidation-20261206/`. The only excluded top-level folder
was `node_modules`, which was moved intact into this checkout. These snapshots
preserve the original staging/index and repository states separately from the
combined feature worktree.

The preview distribution repository remains separately in `TitaniumSDKPreviews/`.
Published release archives, source patches, validation records and rollback
backups remain in their existing artifact/backup directories.

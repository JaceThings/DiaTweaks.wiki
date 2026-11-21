Part of [Discoveries](Discoveries).

### Dia shows website notifications itself

Dia posts website notifications from the main app through `UNUserNotificationCenter`, not through its alert helper apps. At startup, the browser engine's notification bridge is pointed at `ADKApplication` (`-display:` / `-close:`), which hands requests to `NotificationsController` and `UserNotificationsClient` under bundle identifier `company.thebrowser.dia`. The two alert helper apps inside Dia's frameworks (`Browser Helper (Alerts)` and `Browser Helper (Aperitif Alerts)`) keep The Browser Company's signature, and macOS never registers them in the notification store for Dia.

### What `usernoted` actually checks on macOS 27.0.1

On macOS 27.0.1, `UserNotifications` talks to `usernotificationsd`, which checks that the caller's bundle identifier matches (`Entitlement check success: matching bundle identifiers`) and forwards the audit token to `usernoted`.

When a client connects, `usernoted` validates it with `SecCodeCheckValidity(code, kSecCSDefaultFlags, NULL)`. Any failure other than `errSecCSUnsigned` (`-67062`) logs `Failed to validate application at <path> <status>` and adds the bundle identifier to an in-memory failed-validation set; every `UNUserNotificationCenter` call then fails with `UNErrorCodeNotificationsNotAllowed` before any authorization check or delivery log runs. If validation passes, `usernoted` matches or appends a per-signature source entry (multiple signing identities under one bundle identifier are supported) and checks no entitlements for local notifications (`aps-environment` is checked only on the separate remote push service).

Both an untrusted self-signed certificate like `DiaPatches Local Signing` and an ad-hoc signature pass `SecCodeCheckValidity(code, 0, NULL)` on macOS 27.0.1, even with `Contents/Resources/Assets.car` symlinked outside the bundle.

### Reading `group.com.apple.usernoted.plist`

macOS 27 keeps per-app notification settings in `~/Library/Group Containers/group.com.apple.usernoted/Library/Preferences/group.com.apple.usernoted.plist` (not `com.apple.ncprefs.plist`).

- `auth` is only the bitmask of requested `UNAuthorizationOptions` (`7` = badge | sound | alert). It does **not** mean Allow Notifications is on.
- The Allow Notifications switch is bit 25 (`0x02000000`) of `flags`; bit 23 (`0x00800000`) records that permission was asked. When bit 25 is `0` and bit 23 is `1`, `usernoted` reports `authorizationStatus: Denied` (both for local requests and remote pushes) even while `auth` is `7` and banner/sound/badge bits stay enabled.
- Nothing in `usernoted` clears bit 25 for a changed code signature; it is only cleared when the user declines the prompt or turns Allow Notifications off in System Settings.

An earlier version of this page misread `auth = 7` with `flags = 0x1080200e` (bit 25 off) on macOS 27.0.1 as macOS denying an allowed patched Dia.

### What remains open on macOS 27.2.1

Website notification banners have been reported broken after patching on macOS 27.2.1 (with Allow Notifications on, the page firing `onerror`, and `diatweaks restore` restoring banners). Two differences between the original Dia and a patched Dia could fail if macOS 27.2.1 tightened `usernoted`'s validation flags:

- `DPPrepareIcons` replaces `Contents/Resources/Assets.car` with a symlink pointing outside the bundle, so `codesign --verify --deep --strict` (`kSecCSRestrictSymlinks`) fails with `invalid destination for symbolic link in bundle` (and `file modified` after an icon switch).
- `DiaPatches Local Signing` is imported into the login keychain without trust settings (`CSSMERR_TP_NOT_TRUSTED`), so it fails `kSecCSCheckTrustedAnchors`.

Separately, in Dia 1.58's web engine, a `Notification` object only dispatches `onerror` when the page isn't a secure context or its site permission isn't granted; a failure inside `UNUserNotificationCenter` only logs `Unable to present notification` and does not fire `onerror` on the page.

To capture what `usernoted` and `usernotificationsd` log right after a failed test notification:

```sh
log show --last 5m --info --debug --predicate '(process == "usernoted" OR process == "usernotificationsd") AND (eventMessage CONTAINS[c] "dia" OR eventMessage CONTAINS "Failed to validate")'
```

Part of [Discoveries](Discoveries).

### Dia shows website notifications itself

Dia posts notifications through macOS's UserNotifications from the main app: `ADKApplication` is the notification center its browser engine calls to display or close one, and a `UserNotificationsClient` adds, removes and handles replies to them. Dia logs `[company.thebrowser.dia] Creating a user notification center` when it starts. The two alert helper apps in Dia's frameworks (`Browser Helper (Alerts)` and `Browser Helper (Aperitif Alerts)`) keep The Browser Company's signature, because DiaTweaks only signs the main app.

### macOS takes the notification and shows nothing

Seen on macOS 27.0.1 with Dia 1.58.0. macOS accepts a notification from a patched Dia: `usernotificationsd` only checks that the bundle identifier matches (`Entitlement check success: matching bundle identifiers`), and `usernoted` logs `Delivering … to [ .alert .lockScreen .notificationCenter ]`. Notification Center then adds it to storage and logs `Ignoring … not visible`, with `canDisplayWhileCenterIsClosed: false` and `visibility: []`. The settings it holds for Dia read `authorizationStatus: Denied`, while Alert, Banner, Sound and Badge read Enabled, and pushes sent to Dia are delivered `without presenting`. On the page, the notification fails with an error event and no banner shows.

To look on your Mac, run this right after a notification:

```sh
log show --last 2m --info --debug --predicate 'process == "usernoted" AND eventMessage CONTAINS "company.thebrowser.dia"'
```

### What macOS keeps for Dia

macOS 27.0.1 keeps per-app notification settings in `~/Library/Group Containers/group.com.apple.usernoted/Library/Preferences/group.com.apple.usernoted.plist`, not in `com.apple.ncprefs.plist`, which is gone. Dia's entry reads Allow Notifications **on**, the same value as other apps that are allowed to notify on that Mac, so this isn't the switch being off. The entry holds one source for each copy of Dia that has talked to macOS, and each source carries a code requirement:

- the original Dia: a requirement that names The Browser Company's team identifier,
- a patched Dia: a requirement that names only the certificate it was signed with, or the copy's own hash,
- the push source, with no requirement at all.

Apps with several sources are normal, so this alone doesn't show that re-signing is the cause. The log doesn't show it either: macOS reports `Denied` for the push source too, which has no requirement, and all 237 notifications it logged for Dia over three days (236 pushes, one local) were treated that way.

### What we don't know

- Why macOS reports `Denied`. The one test we have is the report that banners come back after `diatweaks restore`. We haven't compared the same Mac before and after, and we couldn't find Apple documentation that says what happens to a notification permission when an app's signature changes.
- Whether switching Dia's Allow Notifications off and on under **System Settings → Notifications** changes anything. We haven't tried it.
- Whether DiaTweaks could do anything about it. It signs the main app with your certificate and keeps only the camera, microphone and location entitlements, because macOS won't launch a re-signed Dia that claims the rest (application and team identifiers, `aps-environment` for push, shared keychain groups, passkeys). Whether those matter for notifications is open.

`diatweaks restore` puts the original Dia back, and banners come back with it.

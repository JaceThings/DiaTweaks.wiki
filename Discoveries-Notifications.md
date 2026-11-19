Part of [Discoveries](Discoveries).

### Dia shows website notifications itself

Dia posts notifications through macOS's UserNotifications from the main app: `ADKApplication` is the notification center its browser engine calls to display or close one, and a `UserNotificationsClient` adds, removes and handles replies to them. Dia logs `[company.thebrowser.dia] Creating a user notification center` when it starts. The two alert helper apps in Dia's frameworks (`Browser Helper (Alerts)` and `Browser Helper (Aperitif Alerts)`) keep The Browser Company's signature, because DiaTweaks only signs the main app.

### macOS takes the notification and shows nothing

Seen on macOS 27.0.1 with Dia 1.58.0. macOS accepts a notification from a patched Dia: `usernotificationsd` only checks that the bundle identifier matches (`Entitlement check success: matching bundle identifiers`), and `usernoted` logs `Delivering … to [ .alert .lockScreen .notificationCenter ]`. Notification Center then adds it to storage and logs `Ignoring … not visible`, with `canDisplayWhileCenterIsClosed: false` and `visibility: []`. The settings it holds for Dia read `authorizationStatus: Denied`, while Alert, Banner, Sound and Badge read Enabled, and pushes sent to Dia are delivered `without presenting`. On the page, the notification fails with an error event and no banner shows.

To look on your Mac, run this right after a notification:

```sh
log show --last 2m --info --debug --predicate 'process == "usernoted" AND eventMessage CONTAINS "company.thebrowser.dia"'
```

### What DiaTweaks can't change

The original Dia is signed with entitlements tied to The Browser Company's provisioning profile: its application and team identifiers, `aps-environment` for push, shared keychain groups and passkeys. macOS won't launch a re-signed Dia that claims them, so DiaTweaks keeps only the camera, microphone and location entitlements. We haven't found a way to get banners back on a patched Dia. `diatweaks restore` puts the original back, and with it the banners.

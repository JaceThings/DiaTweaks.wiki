Part of [Discoveries](Discoveries).

As of DiaTweaks 1.2, none of the five Password Managers tweaks is experimental, so Settings shows them without the badge: Allow 1Password, Allow Bitwarden, Allow Proton Pass, Allow iCloud Passkeys and Allow iCloud Passwords.

### Helpers check who started them

Apple's Passwords helper has a launch constraint, and 1Password's helper checks the parent browser's code signature. A patched Dia, signed on your Mac, passes neither, but the original Dia, kept unpatched, passes both.

### 1Password's helper is sandboxed

It can only read apps under `/Applications`. A clone there (`clonefile`, instant on APFS) works; one in `~/Library` doesn't.

### Launch Services registers any app in `/Applications`

Hidden folders included, and it may then send links and "open Dia" to it. Run `lsregister -u` on the copy after starting it.

### Dia doesn't need Chrome's folder

Extensions find their helpers through a `NativeMessagingHosts` folder. Dia uses Chrome's when it exists or can be created, and its own `Dia/User Data/NativeMessagingHosts` otherwise. On a Mac without Chrome, macOS can refuse to create Chrome's folder, so the tweaks that write a helper file try Chrome's folder first and fall back to Dia's.

`diapatch` reads the same places when it starts a helper. It looks for 1Password's file in Chrome's folder, then Dia's, then `/Library/Google/Chrome` and Chromium's. It finds Apple's helper through three copies of Chrome's manifest, two of which sit in macOS's own system folders (`/System/Library/Templates/Data` and `/System/Cryptexes/App`), so Chrome doesn't have to be installed.

### Proton Pass only sets up its helper for browsers it knows

The Proton Pass app writes `me.proton.pass.nm.json` for the browsers it recognizes, and Dia isn't one. Allow Proton Pass writes that file when it's missing, pointing at `Contents/Resources/assets/proton_pass_nm_host` inside the app, with the three Proton Pass extension IDs as `allowed_origins`. It finds the app by its bundle ID, `me.proton.pass.electron`, then in `/Applications` and `~/Applications`.

Turning it off deletes the file only if its `name` and `description` are the ones this tweak writes, so a file Proton Pass wrote itself stays. The file points straight at Proton Pass's own helper, so nothing runs through the original Dia.

### A passkey has to run on the site's own origin

Allow iCloud Passkeys has the original Dia open the site that asked and run the passkey request there, because a passkey only works on the origin it was made for. Some sites redirect their front page to another address, such as a sign-in subdomain, and a request run there would ask for the wrong site.

So `diapatch` watches the page's requests over the DevTools protocol. It lets the site's own address through and stops every other page request. If the site would send the window elsewhere, or answers with an error, it serves a small page of its own at the site's address and runs the request there.

Chromium refuses WebAuthn on a page made this way, since it has no certificate details, unless the profile sets `webauthn.allow_with_broken_certs`. `diapatch` sets it in the helper's own profiles. A real certificate error still stops the request.

### Another manager may already handle passkeys

Some managers, such as Proton Pass, handle passkeys themselves by replacing `navigator.credentials.create` and `get` on the page. The page script of Allow iCloud Passkeys (`extension/page.js`) checks that both are still Chromium's own before it wraps them, and does nothing if a manager got there first, so the manager's prompt wins. If a manager loads later, it wraps this script instead, and Apple Passwords only gets what the manager passes on.

The script also says conditional (autofill) passkeys are unavailable, unless a manager has wrapped `get` after it, so a sign-in field never starts the original Dia by itself.

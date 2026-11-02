Apple's iCloud Passwords extension fills and saves your Apple Passwords in Dia again. Without it, a patched Dia gets "iCloud Passwords couldn't connect to a helper application".

## Turn it on

It's off by default, since it keeps the original Dia running in the background. Open **Dia → Settings → Patches** and switch on **Allow iCloud Passwords**. Or run:

```sh
diatweaks enable icloudPasswords
```

Then add **iCloud Passwords** from the Chrome Web Store and click its icon. If it asks for a code, type the 6-digit code macOS shows you.

## FAQ

<details>
<summary><strong>Why is there a second Dia in the Dock?</strong></summary>

macOS only lets Apple's password helper run under the Dia Apple approved, so DiaTweaks keeps a copy of the original Dia running while the extension is connected and passes the extension's messages through it. That copy has no windows, and it quits 10 minutes after the extension last used it, or when Dia quits.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. It doesn't change anything you see in Dia.

</details>

The 1Password extension connects to the 1Password app in Dia again. Without it, a patched Dia gets stuck on "waiting for potential partner browser authorization".

## Why use it

If you use 1Password, its browser extension stops working in a patched Dia, so you can't fill or save logins from it.

Turn it on if 1Password is your password manager. The tradeoff is a hidden copy of the original Dia running in the background while the extension is connected, which uses some memory.

## Turn it on

It's off by default, since it keeps the original Dia running in the background. Open **Dia → Settings → Patches** and switch on **Allow 1Password**. Or run:

```sh
diatweaks enable onePassword
```

Then unlock the 1Password app. The extension picks it up within a minute.

## FAQ

<details>
<summary><strong>Why is there a second Dia running?</strong></summary>

1Password only talks to browsers whose signature it knows, and a patched Dia is signed on your Mac. So DiaTweaks keeps a copy of the original Dia in a hidden `/Applications/.DiaTweaks` folder, runs it without windows while the extension is connected, and passes the extension's messages through it. It's the same copy that [Allow iCloud Passwords](Allow-iCloud-Passwords) uses, and it quits 10 minutes after an extension last used it, or when Dia quits. Uninstalling DiaTweaks deletes the folder.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. It doesn't change anything you see in Dia.

</details>

<details>
<summary><strong>Why did it switch itself off?</strong></summary>

It checks its setup when you turn it on and each time Dia opens: 1Password's browser support, DiaTweaks' background helper and the files DiaTweaks keeps. If something's missing, it sets it up again, up to three times. If that doesn't fix it, it switches itself off and an alert says what's wrong, like 1Password not having set up its browser support yet, or the helper being off in **System Settings → General → Login Items & Extensions**.

</details>

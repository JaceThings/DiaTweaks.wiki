The Bitwarden extension can reach the Bitwarden app in Dia, so you can unlock it with Touch ID. Without it, a Mac that has never had Chrome can get "Browser integration is not set up". It hasn't been confirmed against every Bitwarden version, so if the extension doesn't connect, please say so on the [issue tracker](https://github.com/JaceThings/DiaTweaks/issues).

## Why use it

Bitwarden's extension talks to its app through a small helper file. The app only sets that file up for the browsers it knows, and Dia isn't one of them. Dia reads it from Chrome's folder, so on a Mac that has never had Chrome the file can be missing, and the extension says browser integration isn't set up.

Turn it on if Bitwarden is your password manager and you want to unlock it with Touch ID. If the extension already connects to the app in Dia, you don't need it. If you only type your master password, you don't need it either.

## Turn it on

It's off by default. Open **Dia → Settings → Patches → Password Managers** and switch on **Allow Bitwarden**. Or run:

```sh
diatweaks enable bitwarden
```

It needs the Bitwarden app installed. Then set up Touch ID the way Bitwarden does for other browsers:

1. Open the Bitwarden app, log in, and switch on Touch ID unlock in its settings. Leave the app running.
2. In the Bitwarden extension in Dia, open **Settings → Account security** and switch on **Unlock with biometrics**.
3. Press **Continue**. Dia should ask for permission to talk to the Bitwarden app, so press **Allow**.

If your Bitwarden app has an **Allow browser integration** switch under **Settings → Options**, switch it on too.

## FAQ

<details>
<summary><strong>I press Continue and nothing happens</strong></summary>

Dia doesn't show the permission question when the extension is in its small window, and this tweak can't change that. Open the extension in a normal tab instead: choose **Pop out** in the extension, copy the address of the window it opens, and open that address in a normal Dia tab. Press **Continue** there and press **Allow**.

</details>

<details>
<summary><strong>What does it change?</strong></summary>

It writes one file, `com.8bit.bitwarden.json`, inside `~/Library/Application Support/Google/Chrome/NativeMessagingHosts` — or `~/Library/Application Support/Dia/User Data/NativeMessagingHosts` on Macs where Chrome's folder doesn't exist and macOS blocks creating it — pointing at the helper inside the installed Bitwarden app. It creates the folders on the way if they aren't there.

It only writes the file when it's missing. If Bitwarden already wrote that file, it leaves it alone and never changes it.

</details>

<details>
<summary><strong>Does it open a second Dia like Allow 1Password?</strong></summary>

No. This tweak only writes the one file and starts nothing.

</details>

<details>
<summary><strong>What happens when I turn it off?</strong></summary>

It deletes only the file it wrote. A file written by Bitwarden stays, and so do the folders.

</details>

<details>
<summary><strong>It says "Couldn't write … NativeMessagingHosts: You don't have permission"</strong></summary>

When `~/Library/Application Support/Google/Chrome/NativeMessagingHosts` already exists on your Mac, Dia reads extension helpers from there. If that folder, or the Google folder it sits in, isn't yours to write to (usually because an installer or a command run with `sudo` made it), take it back by running the command the alert shows in Terminal and typing your Mac password when asked:

```sh
sudo chown -R "$(whoami)" "$HOME/Library/Application Support/Google" && chmod -R u+rwX "$HOME/Library/Application Support/Google"
```

Then turn the switch on again. Chrome keeps working as before, since the folder still belongs to you.

On a Mac without Chrome where macOS blocks creating Chrome's folder, Dia and DiaTweaks automatically fall back to Dia's own `~/Library/Application Support/Dia/User Data/NativeMessagingHosts` folder instead, so no Terminal command is needed.

</details>

<details>
<summary><strong>It says the Bitwarden app isn't installed</strong></summary>

The alert says "The Bitwarden desktop app isn't installed. Install it, then try again." DiaTweaks asks macOS where Bitwarden is installed and looks for its helper inside the app. If it can't find the app, it switches itself off. Install Bitwarden, then turn this on again.

</details>

<details>
<summary><strong>It says Bitwarden's file points to something that isn't there</strong></summary>

The file in Chrome's folder isn't the one this tweak wrote, and it points to a helper that isn't there, usually because the Bitwarden app was moved or replaced. This tweak leaves files it didn't write alone, so quit and reopen Bitwarden, as the alert says, then turn this on again.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. It doesn't change anything you see in Dia.

</details>

<details>
<summary><strong>Why did it switch itself off?</strong></summary>

It checks its setup when you turn it on and each time Dia opens: the Bitwarden app, and the file that tells the extension where to connect. If something's missing, it sets it up again, up to three times. If that doesn't fix it, it switches itself off and an alert says what's wrong, like the Bitwarden app not being installed or the folder not being writable.

</details>

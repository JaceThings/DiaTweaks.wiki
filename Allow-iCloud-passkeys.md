
Lets sites sign you in with passkeys saved in Apple Passwords, which a patched Dia can't reach on its own. It's on by default and experimental.

<!-- Screenshot coming soon. -->

## Turn it off

Open **Dia → Settings → Patches**, switch off **Allow iCloud passkeys**, and relaunch Dia when it asks. Or run:

```sh
diatweaks disable passkeys
```

## How it works

Apple only lets browsers it has approved use iCloud passkeys, and patching Dia removes that approval. DiaTweaks already keeps the original, unpatched Dia on your Mac, because it builds the patched one from it. When a site asks for a passkey, DiaTweaks opens that original Dia at the same site in a small window behind the Touch ID prompt. You approve the passkey, the site gets it, and that window closes.

## FAQ

<details>
<summary><strong>Is it safe?</strong></summary>

Your passkeys never leave Apple Passwords, and you approve each one with Touch ID or your password, the same as in any browser. The original Dia is signed by The Browser Company and isn't changed. It only opens the site that asked, and it quits as soon as you're done.

</details>

<details>
<summary><strong>Why does a second Dia open?</strong></summary>

It's the original Dia doing the one thing the patched Dia can't. It opens behind the Touch ID prompt, so you'll mostly see the prompt, and it closes by itself.

</details>

<details>
<summary><strong>Why doesn't a site suggest my passkey in its sign-in field?</strong></summary>

Passkey suggestions in sign-in fields are off, or every page with one would open the original Dia. Use the site's "Sign in with a passkey" button instead.

</details>

<details>
<summary><strong>It asked me to sign in to Dia.</strong></summary>

The original Dia signs in with your Dia account by itself. If it ever can't, sign in with your Dia email in the window that opens, and your passkey carries on after.

</details>

<details>
<summary><strong>There's an extension called DiaTweaks Passkeys.</strong></summary>

That's how the patched Dia hands passkey requests over. It's there while this tweak is on and goes away when you turn it off and relaunch.

</details>

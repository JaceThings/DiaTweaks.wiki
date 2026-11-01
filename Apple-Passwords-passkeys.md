
Lets you sign in with passkeys saved in Apple Passwords, which a patched Dia can't reach on its own. It's experimental.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Apple Passwords passkeys**, then relaunch Dia. Or run:

```sh
diatweaks enable passkeys
```

## How it works

When a site asks for a passkey, DiaTweaks opens the unpatched copy of Dia it keeps, at the same site, in a window the size of the Touch ID prompt. You approve the passkey there, the site gets it, and that copy of Dia quits.

## Good to know

This tweak is experimental.

- The first passkey takes a few seconds while the second copy of Dia starts.
- Passkey autofill, where a site suggests a passkey in its sign-in field, is off. Use the site's "Sign in with a passkey" button instead.
- The second copy of Dia signs in with your Dia account the first time. If it ever asks you to sign in, do it in the window that opens and the passkey continues.
- DiaTweaks adds a small extension to Dia for this, listed in Dia's extensions while the tweak is on.

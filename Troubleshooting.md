## Is it Dia or DiaTweaks?

When something looks wrong, the quickest way to tell is to pause every tweak at once, keeping your settings, and try again.

In **Dia → Settings → Patches** (or **Dia → Settings → Home**), click **Pause Tweaks**.

Every live tweak turns off right away, and each one keeps its own settings. Your switches stay in their saved positions, greyed out so nothing is lost. A few tweaks only stop after Dia relaunches (Turn Off AI, Little Dia, Allow iCloud Passkeys, Split TLS ClientHello, Skip Account, Launch Flags, Local Tweaks, App Icon and Morning Brief Language); if any of those are on, Dia offers to relaunch so everything is off.

If the problem is still there with everything paused, it's Dia's own. If it goes away, resume and switch tweaks off one at a time to find the one that does it.

Click **Resume Tweaks** (or **Resume and Relaunch** if Dia relaunched while paused) to put back your exact setup. Nothing you had chosen is lost: pausing never changes a tweak's own settings, and it survives a DiaTweaks update.

You can also pause and resume from Terminal:

```sh
diatweaks pause
diatweaks resume
```

`diatweaks pause` names any launch-time tweaks that need a relaunch, and `diatweaks list` still shows which ones you had on.

## Dia quit right after opening

If Dia crashes twice while opening, DiaTweaks steps in by itself. If you have [local tweaks](Local-Tweaks), it turns off only those first. If it keeps happening, it turns off every patch and says so at the top of **Dia → Settings → Patches**, with a **Turn Patches Back On** button. If it still keeps happening, DiaTweaks stays off until the next DiaTweaks update. This is separate from pausing: it is about a crash, and it clears itself once Dia opens normally.

## A tweak does nothing

Open its page in **Dia → Settings → Patches**. Some tweaks need another one on first, and some do nothing while another is on; the page says which. A few only take effect after Dia is quit and opened again, and the page says that too.

If you can't find the tweak at all, it may be experimental. Switch on **Show Experimental Tweaks** in **Dia → Settings → Home**, or click **Show** at the bottom of **Patches**.

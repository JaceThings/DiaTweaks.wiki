Press **⌘** and a number to switch to that profile, in the order of the dots at the bottom of the sidebar, like Arc's spaces. Dia's shortcuts for the sidebar's items move to **⌃** and a number, so nothing is lost.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Switch Profiles with ⌘1–9**. Or run:

```sh
diatweaks enable profileShortcuts
```

## FAQ

<details>
<summary><strong>Why doesn't Dia's own Shortcuts setting do this?</strong></summary>

Dia lets you set ⌘1 for a profile there, but a page takes ⌘ and a number before Dia's menu sees it, and the sidebar's items already have it. This swaps the two and catches the keys before the page does.

</details>

<details>
<summary><strong>What does ⌘9 do?</strong></summary>

It goes to your last profile, as ⌃9 went to the last sidebar item.

</details>

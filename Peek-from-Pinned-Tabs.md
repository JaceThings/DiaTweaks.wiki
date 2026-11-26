Dia 1.59 includes its own Shift-Click Peek, so DiaTweaks' Peek is deprecated. It and this option live in **Dia → Settings → Patches → App → Local Tweaks → Available** now: click **Install** or run `diatweaks local install Peek`, relaunch Dia, then switch it on.

With [Peek on Shift-Click](Peek-on-Shift-Click) on, a link that leaves a pinned tab's site opens in Peek, like Arc, instead of in a new tab. Links on the same site still open in the pinned tab.

![Peek from Pinned Tabs, off and on](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-peekPinnedLinks.png)

## Why use it

A pinned tab is meant to stay on one site. Without this, a link that leaves the site opens a new tab and adds clutter next to your pins.

Use it for pinned mail, chat or feed tabs where you often follow links out. Turn it off if you want those links as normal tabs.

## Turn it on

Install [Peek on Shift-Click](Peek-on-Shift-Click) from **Local Tweaks → Available** first (or run `diatweaks local install Peek`) and relaunch Dia. It's on by default once Peek is on. To change it, open **Dia → Settings → Patches → Peek on Shift-Click** and, under **Options**, use the **Peek from Pinned Tabs** switch. Or run:

```sh
diatweaks enable peekPinnedLinks
```

## Needs

[Peek on Shift-Click](Peek-on-Shift-Click). Settings greys out this switch until that's on, and `diatweaks enable peekPinnedLinks` offers to turn it on too.

## FAQ

<details>
<summary><strong>How do I keep the page?</strong></summary>

Press **⌘O** or click the expand button beside the card, as with any Peek.

</details>

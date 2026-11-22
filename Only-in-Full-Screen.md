Dia leaves a thin gap between the page and the edges of the window. This option removes it only while the window is in full screen, so a normal window keeps Dia's framed look.

## Why use it

Edge-to-edge looks right in full screen but leaves the page flush against the window edge all the time. With this on, the choice follows the window instead of a manual toggle.

- Handy if you like the framed look on the desktop and the extra room in full screen.
- Switch it off if you want the page edge-to-edge everywhere.

## Turn it on

Open **Dia → Settings → Patches → Edge-to-Edge Web Pages** and, under **Options**, switch on **Only in Full Screen**. Or run:

```sh
diatweaks enable fullScreenOnly
```

## Needs

[Edge-to-Edge Web Pages](Edge-to-Edge-Web-Pages). Settings greys out this switch until that's on, and `diatweaks enable fullScreenOnly` offers to turn it on too.

## FAQ

<details>
<summary><strong>Does it follow each window?</strong></summary>

Yes. Every window decides for itself, so a window in full screen goes edge-to-edge while a normal window next to it keeps its padding.

</details>

<details>
<summary><strong>What about a window tiled to one side of the screen?</strong></summary>

A tiled window isn't in full screen, so it keeps the padding. Only a window in macOS full screen goes edge-to-edge.

</details>

<details>
<summary><strong>Why is the gap back when Chat is open?</strong></summary>

With Chat open, Dia shows the page as a card next to it. Edge-to-edge steps aside until you close Chat, in full screen too.

</details>

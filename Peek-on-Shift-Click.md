Dia 1.59 includes its own Shift-Click Peek, so DiaTweaks' Peek is deprecated and no longer built in. It's an optional tweak now, for anyone who still wants its card, the Genie effect or drag-to-Peek. Install it from **Dia → Settings → Patches → App → Local Tweaks → Available**.

Shift-click a link to preview it in a card over the page. The card grows out of the link you clicked, and shrinks back into it when you close it.

![Shift-clicking links on an X profile to peek at them](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-peek.webp)

## Use it

Hold **Shift** and click a link. Holding Shift over a link starts loading it, so the page is usually ready by the time you click.

- **Close it:** click outside the card, press **Escape** or **⌘W**, or click **×** beside it. It shrinks back into the link.
- **Open it as a tab:** press **⌘O** or click the expand button. The card grows straight into the tab without flashing the page behind, and works while the preview is still loading.
- **Open it beside the page:** click the split button to put it in a split view.
- **Chat with the Peek page:** press **⌘E** or click the **Chat** button in the toolbar to open AI Side Chat beside the card without closing it. Chat reads the Peek page while it's open, and returns to the page behind when you hide or close Peek.

Each Peek stays pinned to the tab you opened it from. Switching to another tab hides the card while keeping its page open, and switching back restores it where you left off. Closing or unloading that tab closes its Peek automatically.

The tab you peeked from shows a small badge while its card is open.

## Why use it

Opening a link in a new tab pulls you away from the page you were reading, and you have to find your way back.

Use it to check an article, a profile or a search result and then dismiss it, or to keep it as a tab with ⌘O if it's worth it.

## Turn it on

Dia 1.59 has its own Peek, so this one isn't built in any more. To use it, open **Dia → Settings → Patches → App → Local Tweaks → Available** and click **Install** next to **Peek**, or run:

```sh
diatweaks local install Peek
```

Relaunch Dia, then open **Dia → Settings → Patches** and switch on **Peek on Shift-Click**. Or run:

```sh
diatweaks enable peek
```

If you had it on before the move, it shows first in **Local Tweaks → Available**, marked **Previously on**.

## Options

On the same page, under **Options**:

| Option | What it does | To begin with |
|---|---|---|
| **Show Address Toolbar** | Show back, forward, reload and the address across the top of the card | On |
| **Genie effect** | The card bends as it travels, like a window going into the Dock. Switch it off for a plain zoom | On |
| **Darken the page behind** | How dark the page behind the card gets | 45% |
| **Speed** | How fast the card opens and closes, from 25% to 300% | 90% |

Also under **Options**:

- [Peek from Pinned Tabs](Peek-from-Pinned-Tabs) opens links that leave a pinned tab's site in Peek instead of a new tab.
- [Drag Links to Peek](Drag-Links-to-Peek) shows a small card above a link you drag; drop the link on it to open it in Peek.

## FAQ

<details>
<summary><strong>Why doesn't Shift-click do anything right after Dia starts?</strong></summary>

Peek starts once you open or switch to a tab. Do that once and it works from then on.

</details>

<details>
<summary><strong>Can I have more than one card open?</strong></summary>

Yes, one per tab. Switching to another tab hides the current card without closing it so you can open a separate Peek on the new tab and return to the first one later.

</details>

<details>
<summary><strong>Can I use AI Side Chat on a Peek page?</strong></summary>

Yes. Press **⌘E** or click the **Chat** button in the toolbar to open AI Side Chat alongside the Peek card; the card resizes cleanly in the left pane and Chat reads the Peek page (including selected text) until you switch away or close Peek.

</details>

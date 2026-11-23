When you ⌘-click or middle-click a link in a pinned tab, the new tab opens in your regular tab list instead of being pinned too.

## Why use it

Dia pins the new tab too, so every ⌘-click adds another tab to your pinned ones. This sends it to your regular tabs instead, where you close it like any other.

- Handy if you open a lot of links from pinned tabs like mail, chat or a feed.
- Skip it if you like tabs opened from a pinned tab to stay with it.

## Turn it on

Open **Dia → Settings → Patches**, then **Pinned Tabs** under **Sidebar & Tab Bar**, and switch on **Open ⌘-Clicked Links as Regular Tabs**. Or run:

```sh
diatweaks enable openPinnedCmdClicksUnpinned
```

## FAQ

<details>
<summary><strong>Which clicks does it change?</strong></summary>

A ⌘-click or middle-click on a link to a web page, from a pinned tab or a favorite. A normal click works as Dia does it, and so do links in tabs that aren't pinned.

</details>

<details>
<summary><strong>Does it unpin my pinned tab?</strong></summary>

No. Only the new tab is unpinned. It takes the same step as right-clicking it and choosing **Unpin**, so the pinned tab stays put.

</details>

<details>
<summary><strong>The new tab showed up pinned for a moment.</strong></summary>

Dia builds the tab's row a moment after the tab, and the tweak unpins it as soon as the row is there. It keeps trying for about a second.

</details>

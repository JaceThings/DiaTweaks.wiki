Marks any tab holding an open or parked built-in Peek with `👀` across sidebar rows, top-bar tabs and pinned tiles, so you can always spot where you left a Peek when switching between tabs.

## Use it

Shift-click a link to open Dia's built-in Peek. A small `👀` badge appears on the tab you opened it from. Switch to another tab and Dia parks the Peek on that origin tab while the `👀` stays visible on the tab row, top tab or pinned tile. Point at the tab and the `👀` hides so it never covers the close button or title; switch back to the tab and your Peek is right where you left it. Closing Peek, expanding it into a tab or Split View, or closing or unloading the origin tab clears its `👀` right away.

## Why use it

Dia's built-in Peek stays parked per tab when you switch away, with no mark in the sidebar or tab bar to show which tab still has a card open. After moving across a few tabs, parked Peeks are easy to lose track of.

## Turn it on

It's off by default. Open **Dia → Settings → Patches**, find **Links**, and switch on **Show Peek Indicator on Tabs**. Or run:

```sh
diatweaks enable peekTabIndicator
```

There are no options. Dia's own Peek has to be on too: in **Dia → Settings → Tabs**, turn on **Open Peek when clicking links with Shift held**. On a version of Dia from before its built-in Peek, Settings reads **Unavailable on this Dia version** and leaves the switch off.

## Works with

[AI Side Chat in Peek](AI-Side-Chat-in-Peek). A parked Peek isn't the tab you're looking at, so the badge is the quickest way to see which tab still holds a card open, and Chat reads that card's page again when you return to it.

[Genie Animation for Peek](Genie-Animation-for-Peek). The card still warps out of the link and back into it, and the badge sits on the tab while the card is parked.

## FAQ

<details>
<summary><strong>Can more than one tab have a 👀 badge at once?</strong></summary>

Yes, one per tab holding an open or parked Peek.

</details>

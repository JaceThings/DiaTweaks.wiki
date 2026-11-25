Press ⌘W on a pinned or favorite Split View to unload it in place, keeping both panes, the way right-clicking it and choosing **Close** already does. Pinned splits also get a split icon, so you can tell them apart at a glance.

## Why use it

Dia treats a pinned or favorite Split View as one item, but ⌘W closes only the pane you're on. That breaks the split and leaves a single unsplit tab behind, so the setup you saved is gone.

This makes ⌘W do what right-clicking the item and choosing **Close** does: the split unloads where it is, both panes stay in Favorites or Pinned, and it loads again when you open it. Regular tabs and unpinned Split Views keep Dia's own ⌘W, which closes the pane you're on.

## Turn it on

It's off by default. Open **Dia → Settings → Patches → Pinned Tabs** and switch on **Unload Pinned Splits**. Or run:

```sh
diatweaks enable pinnedSplitClose
```

It works with pinned tabs in the sidebar, in the top tab bar, and as icon tiles in Favorites.

## FAQ

<details>
<summary><strong>What happens to a regular Split View?</strong></summary>

Nothing changes. ⌘W still closes the pane you're on, as it does without this tweak.

</details>

<details>
<summary><strong>What if a Peek card, a sheet, or the Command Bar is open?</strong></summary>

⌘W goes to that first, exactly as before. The tweak only steps in when the window itself would close a pane of a pinned or favorite Split View.

</details>

<details>
<summary><strong>What if the same split is open in another window?</strong></summary>

Only the split you're looking at is unloaded. A pinned split that's open in another window, or sitting behind another tab, is left alone.

</details>

<details>
<summary><strong>Why does a pinned split show a split icon?</strong></summary>

Dia draws no icon for a Split View item, which makes it hard to pick out from single pinned tabs. This adds the same split symbol Dia uses elsewhere. If Dia ever draws its own icon for the item, that one wins and the tweak leaves it alone.

</details>

<details>
<summary><strong>What happens when I turn it off?</strong></summary>

⌘W goes back to Dia's own behavior straight away, and the split icons it added are removed. Nothing else about your tabs changes.

</details>

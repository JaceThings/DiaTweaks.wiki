Double-click the top border of a Dia window to fill or zoom it, like a title bar. It does whatever **System Settings** says a title bar double-click does.

## Why use it

Dia fills its window with content, so there's no title bar to double-click. Every other Mac app fills or zooms its window there.

Use it if you reach for the top of the window to resize it. Skip it if you'd rather keep the window the size it is.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Zoom on Double-Click**. Or run:

```sh
diatweaks enable zoomOnDoubleClick
```

## Works with

- **Edge-to-Edge** takes the thin border away, so the toolbar, sidebar and page reach the top of the window. The empty parts of the toolbar, sidebar header and tab strip still take the double-click along the very top edge. Tabs, buttons and the page don't.

## FAQ

<details>
<summary><strong>What does a double-click do?</strong></summary>

What **System Settings → Desktop & Dock → Double-click a window's title bar to** says: fill, zoom, minimize, or nothing. Change it there and the tweak follows, no restart needed.

</details>

<details>
<summary><strong>Where exactly do I click?</strong></summary>

The thin border along the very top edge of the window, above the toolbar, sidebar and tabs.

</details>

<details>
<summary><strong>Will it zoom the window when I double-click a tab or a button?</strong></summary>

No. A double-click on a tab, its close button, the new tab button, the window buttons, the address field, a pinned extension or the page is left to Dia, with tabs in the sidebar or at the top. Only the empty parts of the toolbar, sidebar header and tab strip count.

</details>

<details>
<summary><strong>Does it work with Command, Option, Control or Shift held?</strong></summary>

No. It only acts on a plain double-click, so those clicks keep their usual meaning.

</details>

<details>
<summary><strong>What about full screen, Settings and Little Dia?</strong></summary>

It leaves them alone. Full screen windows, Settings (which has its own title bar), Little Dia windows, dialogs and sheets don't change.

</details>

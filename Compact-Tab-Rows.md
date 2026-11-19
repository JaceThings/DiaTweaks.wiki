
Makes the sidebar's tabs and folders as short as they were before Dia 1.57, 37 points a row instead of 41, so more tabs fit. It only changes the sidebar, so it does nothing with tabs at the top. If that's still too tall, **Row Size** has a Small step.

<!-- Screenshot: the same sidebar off, then on.
     Drag it into the wiki editor in place of the placeholder below. -->

_Screenshot coming soon._

## Why use it

Dia 1.57 made every row in the sidebar 4 points taller. With a long list that adds up: 20 tabs take 80 points more than before.

- Handy if you keep lots of tabs or folders open.
- Small is for a very long list: rows are 30 points and tab, folder and New Tab titles are a point smaller, so nearly a quarter more rows fit than with Compact.
- On a Dia whose rows are already 37 points, Compact does nothing.

## Turn it on

Open **Dia → Settings → Patches** and, under **Sidebar & Tab Bar**, switch on **Compact Tab Rows**. Or run:

```sh
diatweaks enable compactTabRows
```

Pick the size on the same page, under **Options → Row Size**. It's Compact to begin with, which is what the tweak always did, and the change applies at once.

## FAQ

<details>
<summary><strong>What changes?</strong></summary>

Each tab, folder and the New Tab row is 4 points shorter, and the tab's highlight is 34 points tall instead of 38. Open folders shrink by their header and every row inside them. With Compact, icons, titles and spacing between rows stay as they are. With Small, rows are 30 points and the titles of tabs, folders and the New Tab row are 12 points instead of 13; icons stay the same size. The tabs in a strip at the top are never changed. The card that opens from a tab group there is a small list like the sidebar, so it takes the chosen size too.

</details>

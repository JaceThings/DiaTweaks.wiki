With [Hide Toolbar](Hide-Toolbar) on, keeps Dia's bookmarks bar at the top of the page while the address bar above it stays hidden.

## Why use it

Dia puts the bookmarks bar right under the toolbar, so hiding the toolbar hides your bookmarks too. This leaves them where they were.

- Use it if you click bookmarks all day but never need the address bar.
- Leave it off if you want the page to start at the very top.

## Turn it on

Open **Dia → Settings → Patches → Hide Toolbar** and, under **Showing the Toolbar**, switch on **Keep Bookmarks Bar**. Or run:

```sh
diatweaks enable keepBookmarksBar
```

## Needs

[Hide Toolbar](Hide-Toolbar). Settings greys out this switch until that's on, and `diatweaks enable keepBookmarksBar` offers to turn it on too.

## FAQ

<details>
<summary><strong>Does it show a bookmarks bar if I don't have one?</strong></summary>

No. It only keeps the bar Dia already shows. If Dia's bookmarks bar is off, nothing changes.

</details>

<details>
<summary><strong>Can I still click my bookmarks?</strong></summary>

Yes. The bar takes clicks as it does with the toolbar showing.

</details>

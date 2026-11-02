
With [Hide toolbar](Hide-toolbar) on, new tab pages keep the toolbar and the bookmarks bar, so you can click a bookmark or type an address straight away. Once a site opens, they hide again.

| Tabs in the sidebar | Tabs at the top |
|:---:|:---:|
| ![Show toolbar on new tab pages off, then on, with tabs in the sidebar](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-showToolbarOnNewTab.webp) | ![Show toolbar on new tab pages off, then on, with tabs at the top](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/horizontal-showToolbarOnNewTab.webp) |

## Turn it on

Open **Dia → Settings → Patches** and switch on **Show toolbar on new tab pages**. Or run:

```sh
diatweaks enable showToolbarOnNewTab
```

## Needs

[Hide toolbar](Hide-toolbar). Settings only shows this switch while that's on, and `diatweaks enable showToolbarOnNewTab` offers to turn it on too.

## FAQ

<details>
<summary><strong>Does the bookmarks bar show too?</strong></summary>

Yes, if Dia shows it (**View → Show Bookmarks Bar**). It stays with the toolbar.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. It only depends on whether the tab you're on is a new tab page.

</details>

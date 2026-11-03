
Hides the bar above the page with the address, navigation buttons and extensions, and moves the page up into its place. It's experimental.

![Hide toolbar](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-hideToolbar.webp)

## Turn it on

Open **Dia → Settings → Patches** and switch on **Hide toolbar**. Or run:

```sh
diatweaks enable hideToolbar
```

## Works with

- [Reveal toolbar on hover](Reveal-toolbar-on-hover) shows the toolbar again while the pointer is at the top of the page.
- [Command bar](Command-bar) opens ⌘L's bar over the page, where a new tab's opens, while the toolbar is hidden.
- [Hide sidebar button](Hide-sidebar-button) and [Hide Chat button](Hide-Chat-button) are greyed out in Settings while this is on, because their buttons are hidden with the toolbar.

## FAQ

<details>
<summary><strong>Where did the bookmarks bar go?</strong></summary>

Dia puts it right under the toolbar, so it hides too. With Reveal toolbar on hover, it comes back with the toolbar.

</details>

<details>
<summary><strong>Can I still click at the top of the page?</strong></summary>

Yes. The hidden toolbar doesn't take clicks, so the top of the page works as usual.

</details>

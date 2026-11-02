A new tab opens as Dia's command bar over the page you're on, like Arc, instead of as a new tab page. It's the same bar the new tab page has, so its suggestions, chats, `@` and `/` all work as usual.

![Command bar off, then on](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-commandBar.webp)

## Turn it on

Open **Dia → Settings → Patches** and switch on **Command bar**. Or run:

```sh
diatweaks enable commandBar
```

## Use it

Press your New Tab shortcut or click **New Tab**, then type. Press **Return** or click a suggestion to open it in a new tab. Press **Escape** or **⌘W**, or click outside the bar, to go back to the page you were on.

Close a window's last tab and the window goes blank, with no new tab page and no bar, until you press your New Tab shortcut. With no page behind it, the bar doesn't blur or darken anything.

## Options

On the same page, under **Options**:

- **Position**: **macOS center** puts the bar centred across the screen, a little above the middle, kept inside the Dia window. **Center of the window** puts it in the middle of the window.
- [Blur the page behind](Blur-the-page-behind) and [Darken the page behind](Darken-the-page-behind), both on to begin with. They cover the page, not the sidebar.
- The sliders below them, which you can also type a number into, and **Blur the sidebar too**. To go back to the defaults, set them to these:

| Option | Default |
| --- | --- |
| Room above the bar in macOS center | 30% |
| Darkness | 24% |
| Blur radius | 4 pt |
| Blur the sidebar too | Off |

## FAQ

<details>
<summary><strong>Why does a New Tab show in the sidebar while the bar is open?</strong></summary>

The bar opens a real tab and waits there, so whatever you pick loads in it. Going back closes it.

</details>

<details>
<summary><strong>What about a new window?</strong></summary>

It opens with the bar over it. Going back closes the window.

</details>

<details>
<summary><strong>Does ⌘L change?</strong></summary>

No. ⌘L still opens Dia's own bar in the address field.

</details>

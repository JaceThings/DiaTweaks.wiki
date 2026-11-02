Puts a macOS material or Liquid Glass behind the tabs and sidebar instead of your theme color, so they pick up the color of whatever is behind the window.

![Several materials and glasses](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/images/window-materials.png)

## Turn it on

Open **Dia → Settings → Patches** and switch on **Window material**. Or run:

```sh
diatweaks enable windowMaterial
```

Pick the material on the same page, under **Options → Material**. It's Abutted Sidebar glass to begin with.

## FAQ

<details>
<summary><strong>What can I pick?</strong></summary>

Every material macOS offers apps, such as Sidebar, Popover and HUD Window, and on macOS 26 every kind of Liquid Glass macOS has, including ones it keeps for itself, like Dock, Control Center and Abutted Sidebar. A few, like Sidebar and Window Background, are nearly solid in light mode.

</details>

<details>
<summary><strong>Why does the new tab page look like glass too?</strong></summary>

It has no background of its own, so it shows the window's. Web pages draw their own.

</details>

<details>
<summary><strong>Can I pick the material from Terminal?</strong></summary>

Not yet. `diatweaks` turns it on and off, and Settings picks the material.

</details>

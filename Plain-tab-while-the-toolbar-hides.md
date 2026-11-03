
With tabs at the top and [Hide toolbar](Hide-toolbar) on, the selected tab keeps the page colour and its normal title instead of the site's colour. As the toolbar fades in on hover, the tab takes the site's colour again, so the two still run into each other.

![Plain tab while the toolbar hides off, then on](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/horizontal-plainSelectedTab.webp)

## Turn it on

Open **Dia → Settings → Patches** and switch on **Plain tab while the toolbar hides**. Or run:

```sh
diatweaks enable plainSelectedTab
```

## Needs

[Hide toolbar](Hide-toolbar). Settings only shows this switch while that's on, and `diatweaks enable plainSelectedTab` offers to turn it on too.

## FAQ

<details>
<summary><strong>Why does nothing change with tabs in the sidebar?</strong></summary>

Dia only fills the selected tab with the site's colour when tabs are at the top.

</details>

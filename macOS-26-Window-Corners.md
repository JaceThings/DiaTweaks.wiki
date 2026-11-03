Rounds browser windows to 26 points, like apps with a toolbar on macOS 26, instead of the smaller corners Dia's windows get. The page's corners that meet the window's grow with them so the gap around the page stays even, while the ones by the sidebar keep Dia's size. The sidebar that floats over the page when it's hidden, the pinned tabs and buttons in the window's corners, and the toolbar buttons in the page's top corners, like Chat, round to match. Toolbar buttons only round the corner they share.

| Tabs in the sidebar | Tabs at the top |
|:---:|:---:|
| ![macOS 26 window corners off, then on, with tabs in the sidebar](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-windowCorners.webp) | ![macOS 26 window corners off, then on, with tabs at the top](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/horizontal-windowCorners.webp) |

## Turn it on

Open **Dia → Settings → Patches** and switch on **macOS 26 Window Corners**. Or run:

```sh
diatweaks enable windowCorners
```

## FAQ

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. With [Hide Window Controls](Hide-Window-Controls) on, the pinned tabs sit in the corner and round to match it.

</details>

<details>
<summary><strong>Does it work with edge-to-edge web content?</strong></summary>

Yes. The page reaches the window's edge with the same 26 point corners.

</details>

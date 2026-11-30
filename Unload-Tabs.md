Adds **Unload Tab** to a tab's right-click menu, including pinned tabs in both the sidebar and top tab bar, and **Unload Tabs in Group** to a tab group's. It frees the memory the page uses while keeping the tab where it is, and the page loads again when you open it.

![Unload Tab in a tab's right-click menu](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-unloadTab.png)

## Why use it

Tabs you've left open for later—including pinned tabs—keep their pages in memory. Unload Tab frees that memory without closing or unpinning the tab, or losing its place.
Handy when your Mac is slow or low on memory and you have heavy pages, like web apps or video sites, that you want to keep pinned or open but aren't using. Skip it for pages with unsaved work, since they reload from scratch.

## Use it

Right-click any loaded tab or pinned tab (sidebar rows, sidebar icon tiles, or top-bar pinned tabs) and choose **Unload Tab**. If it's the tab you're on, you go back to the tab you were on before, then it unloads. The tab stays pinned where it is and reloads from scratch when you open it again, so anything you'd typed into it that the site didn't save is gone.

To unload a whole group at once, right-click the group's name and choose **Unload Tabs in Group**. It works on collapsed groups too. If you're on a tab in the group, you go back to the tab you were on before, then they all unload. If that tab is in the group too, the one you're on stays loaded and the rest unload.

## Turn it on

It's off by default. Open **Dia → Settings → Patches** and switch on **Unload Tabs**. Or run:

```sh
diatweaks enable unloadTab
```

## FAQ

<details>
<summary><strong>Why is Unload Tab greyed out?</strong></summary>

The page is on screen somewhere Dia can't leave, such as another window, or it's the only tab in the window, so there's nowhere to go back to.

</details>

<details>
<summary><strong>Why isn't Unload Tab in the menu?</strong></summary>

It only shows for a tab whose page has loaded, isn't unloaded already, and isn't split. When a tab's page can only be matched by its address, it also stays out if another tab shares that address, so it never unloads the wrong one.

</details>

<details>
<summary><strong>Why does an unloaded tab look the same?</strong></summary>

Dia doesn't mark the tabs it unloads itself, or hasn't loaded yet, so an unloaded tab looks like any other. Unload Tab leaves its menu until you open the tab again. Dia keeps some pages loaded, such as one playing audio.

</details>

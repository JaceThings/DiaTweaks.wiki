Keeps one hidden new tab ready in the background so the [command bar](Open-New-Tabs-in-Command-Bar) opens at once when you press your New Tab shortcut or click **New Tab** or **+**, instead of waiting for Dia to make a tab. It's experimental and off by default. It has been tried on Dia 1.58.0 (build 91177) with tabs in the sidebar. If something looks wrong, please say so on the [issue tracker](https://github.com/JaceThings/DiaTweaks/issues).

## Why use it

Without it, opening the command bar has to create a new tab first, which adds a brief pause before the bar appears. With it, a hidden tab is prepared while Dia is idle, so the bar shows right away.
Leave it off if you use tabs at the top, use [Open New Tabs Next to Current](Open-New-Tabs-Next-to-Current), or prefer not to keep a hidden empty tab ready in the background.

## Turn it on

It's off by default and experimental, so Settings hides it until you switch on **Show Experimental Tweaks** in **Dia → Settings → Home**, or click **Show** at the bottom of **Patches**. Then open **Dia → Settings → Patches → Open New Tabs in Command Bar** and, under **Behavior**, switch on **Open the Bar Instantly**. Or run:

```sh
diatweaks enable commandBarSpare
```

## How it works

- Once Dia is in front and idle for about two seconds over a page, it prepares one hidden new tab and parks the command bar over it out of sight.
- Pressing your New Tab shortcut, or clicking **New Tab** in the sidebar or **+** in the tab strip, shows that parked bar immediately.
- Closing the bar with **Escape**, your New Tab shortcut, **⌘W**, or a click outside parks the hidden tab again so the next bar opens immediately too.
- Choosing a result opens it in that tab, shows the tab in the sidebar, and prepares a new spare once Dia is idle again.
- No spare is prepared in split view, in full screen, while a sheet or popover is open, or while you are typing in Dia's own fields.
- Choosing **File → New Tab** from the menu still opens a new tab the usual way.
- If Dia quits or restarts while a spare is parked or a bar is open, the unused empty tab is closed shortly after the next launch (unless it is the space's only tab or you are already using it).

## Needs

[Open New Tabs in Command Bar](Open-New-Tabs-in-Command-Bar) and [Hide New Tab Until Opened](Hide-New-Tab-Until-Opened), with tabs in the sidebar. Settings greys out this switch until both are on, and `diatweaks enable commandBarSpare` offers to turn them on too.

## Works with

- [Hide New Tab Until Opened](Hide-New-Tab-Until-Opened): required so the prepared tab stays hidden in the sidebar.
- [Open New Tabs Next to Current](Open-New-Tabs-Next-to-Current): **Open the Bar Instantly** stays inactive while that option is on.

## FAQ

<details>
<summary><strong>Why does it need tabs in the sidebar?</strong></summary>

The top tab bar can't collapse around a hidden parked tab, so spares are only kept while tabs are in the sidebar. Switching to tabs at the top drops any parked spare immediately.

</details>

<details>
<summary><strong>Why isn't it used with Open New Tabs Next to Current?</strong></summary>

The spare tab is prepared ahead of time, before you open the bar, so it can't be placed next to whichever tab you happen to be on later.

</details>

<details>
<summary><strong>Does it keep a hidden tab in every window?</strong></summary>

No. It keeps at most one hidden spare at a time for the active window.

</details>

<details>
<summary><strong>What happens to the spare if Dia quits?</strong></summary>

Its tab ID is noted while it is parked or open, and if it is still empty and isn't the space's only tab, it is closed shortly after the next launch. Turning the option off drops any parked spare right away.

</details>

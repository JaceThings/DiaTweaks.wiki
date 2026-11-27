Starts loading a link in the background while you hold **Shift** over it, so Dia's built-in Peek opens with the page already loading or rendered when you click.

## Use it

Hold **Shift** over a link for about 0.2 seconds. DiaTweaks starts warming the page out of sight. Shift-click the link and Peek opens with that page instead of starting from a blank card.

The warmed page is discarded cleanly when you:

- Release **Shift**.
- Move off the link.
- Leave it idle for 25 seconds.
- Type a capital letter with **Shift**, so ordinary typing never loads anything.

So hidden pages never pile up behind the scenes. It works even when [Hide Link Address](Hide-Link-Address) is on.

## Why use it

Peek is at its best when the page is there as the card grows out of the link. Without a head start, you often watch it load.

Use it if you peek at many links and want them ready right away. Warming a link loads that page, so leave it off if you don't want sites loaded for links you only pass over with Shift held.

## Turn it on

It's off by default. Open **Dia → Settings → Patches**, find **Links**, and switch on **Preload Peek on Hover**. Or run:

```sh
diatweaks enable peekPreload
```

There are no options. It works alongside Dia's own setting: in **Dia → Settings → Tabs**, turn on **Open Peek when clicking links with Shift held**. On a version of Dia from before its built-in Peek, Settings reads **Unavailable on this Dia version** and leaves the switch off.

## Works with

[Hide Link Address](Hide-Link-Address). Holding Shift over a link still warms it with the address hidden.

[Genie Animation for Peek](Genie-Animation-for-Peek). The card still warps out of the link, and the page is usually ready as it lands.

## FAQ

<details>
<summary><strong>Does it load every link I move over?</strong></summary>

No. Only a link you hold **Shift** over for 0.2 seconds, one at a time. Moving on, letting go of **Shift** or waiting 25 seconds throws the page away.

</details>

<details>
<summary><strong>Does DiaTweaks' own Peek preload too?</strong></summary>

Yes, it always has: [Peek on Shift-Click](Peek-on-Shift-Click) starts loading as soon as you hold Shift over a link. This tweak gives Dia's own Peek the same head start.

</details>

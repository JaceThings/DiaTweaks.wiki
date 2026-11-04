Groups your tabs by what they're for, like Arc's Tidy Tabs. A broom shows on the line above your tabs, beside **Close All**, and clicking it puts tabs about the same thing into groups that Dia names.

![The broom beside Close All, above the tabs](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/images/tidy-tabs-broom.png)

## Use it

With tabs in the sidebar, point at the line above your tabs and click the broom. The line ripples while it works. Press **⌘Z** right after to put the tabs back where they were.

The broom shows when there are more than 5 tabs below the line. It leaves favorites, pinned tabs and tabs already in a group alone, and only groups tabs that clearly belong together.

## Needs

- macOS 26 or later, with Apple Intelligence turned on in **System Settings → Apple Intelligence & Siri**. Without it, the broom still shows, and pointing at it says why it can't tidy.
- Tabs in the sidebar. With tabs at the top there's no line for the broom.

## Turn it on

It's off by default. Open **Dia → Settings → Patches** and switch on **Tidy Tabs**. Or run:

```sh
diatweaks enable tidyTabs
```

## FAQ

<details>
<summary><strong>Does it send my tabs anywhere?</strong></summary>

No. It sends each tab's title and address, without the part after `?`, to Apple's model on your Mac. Dia names the groups itself, as it does for any group.

</details>

<details>
<summary><strong>Why are the same tabs always grouped the same way?</strong></summary>

The model is asked for its single most likely answer each time, so the same tabs give the same groups.

</details>

Thanks [@baginski11](https://github.com/baginski11) (#129).

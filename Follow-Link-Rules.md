Hands links from other apps to Dia as it would without [Little Dia](Little-Dia), so Dia's Link Rules choose the profile. They open as tabs.

## Why use it

Little Dia opens a link from another app in the profile of your front window. Dia's Link Rules, also called Air Traffic Control, can send the same link to another profile, but Little Dia takes the link first, so the rule never runs. With this on, Dia handles every link from another app itself, and a rule sends it where you said. The price is that no link from another app opens in Little Dia while it's on. Skip it if you don't use Link Rules.

## Turn it on

Open **Dia → Settings → Patches → Little Dia** and, under **Options**, switch on **Follow Link Rules**. Or run:

```sh
diatweaks enable littleDiaFollowRules
```

It's off by default and takes effect at once, with no relaunch.

## What it leaves alone

- **Open Link in Little Dia** in a link's right-click menu, and **File → New Little Dia Window**, still open Little Dia, in the profile of your front window.
- [Open Links from Tabs](Open-Links-from-Tabs) still opens Little Dia over the page, in the tab's own profile.

## Needs

[Little Dia](Little-Dia). Settings greys out this switch until that's on, and `diatweaks enable littleDiaFollowRules` offers to turn it on too.

## FAQ

<details>
<summary><strong>Is this the same as holding Option?</strong></summary>

For every link from another app, yes. Option does it for one link at a time.

</details>

<details>
<summary><strong>A link still opened in the wrong profile.</strong></summary>

Check the rule in Dia's Link Rules. This only keeps Little Dia out of Dia's way. The rule decides the profile.

</details>

<details>
<summary><strong>Can Little Dia itself open in the profile a rule picks?</strong></summary>

No. Dia doesn't say which profile a rule picks, so the link has to go to Dia as a tab.

</details>

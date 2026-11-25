Shows an emoji only for the profile you're in. The other profiles keep their dots in the profile switcher.

## Why use it

With an emoji on every profile, the switcher gets busy and the one you're in is hard to pick out. This makes the current profile the only one with an emoji.

- Handy if you've set emoji for several profiles and want the active one to stand out.
- Skip it if you'd rather see every profile's emoji.

## Turn it on

Open **Dia → Settings → Patches → Profile Emoji** and, under **Options**, switch on **Only on Current Profile**. Or run:

```sh
diatweaks enable profileEmojiCurrentOnly
```

It's off by default. It works with tabs in the sidebar and at the top.

## Needs

[Profile Emoji](Profile-Emoji). Settings greys out this switch until that's on, and `diatweaks enable profileEmojiCurrentOnly` offers to turn it on too.

## FAQ

<details>
<summary><strong>Do I still pick the emoji in Settings → Profiles?</strong></summary>

Yes. Every profile keeps the emoji you chose. This only decides when it shows. Switch to another profile and its emoji appears while the one you left goes back to a dot.

</details>

<details>
<summary><strong>What about a profile with no emoji?</strong></summary>

It keeps its dot, whether or not it's the current profile. If no profile has an emoji, nothing changes.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. Beside the pinned tabs, the profile you're in shows its emoji and the others stay dots.

</details>

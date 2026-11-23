Shows a small floating address bar in the corner when you press **⌥⌘N**, instead of opening an empty [Little Dia](Little-Dia) window first. Type an address or a search and press Return, and the page opens in Little Dia.

## Why use it

An empty Little Dia window has to open before you can type in it. This asks first, then opens the page you asked for.

- Use it if you open Little Dia to look something up.
- Turn it off if you'd rather get the empty window and type there.

## Turn it on

It's on by default once Little Dia is on. To change it, open **Dia → Settings → Patches → Little Dia** and, under **Options**, use the **Ask Where to Go First** switch. Or run:

```sh
diatweaks enable littleDiaLauncher
```

## Use it

Press **⌥⌘N**, or choose **File → New Little Dia Window**.

- Type an address, or a search to use your search engine, and press **Return**.
- Press **Escape**, click away, or switch to another app to close it without opening anything.
- Press **⌥⌘N** again while it's open to close it.

It appears in the top right corner of the screen your pointer is on.

## Needs

[Little Dia](Little-Dia). Settings greys out this switch until that's on, and `diatweaks enable littleDiaLauncher` offers to turn it on too.

## FAQ

<details>
<summary><strong>What happens when it's off?</strong></summary>

**⌥⌘N** opens an empty Little Dia window with the address ready to type, as before.

</details>

<details>
<summary><strong>Which search engine does it use?</strong></summary>

Your default one, the same one Peek uses. If it can't read yours, it searches with Google.

</details>

<details>
<summary><strong>What if I press Return with nothing typed?</strong></summary>

Dia beeps and the bar stays open.

</details>


Hides every AI feature in Dia, so Dia works as a plain browser.

## Why use it

If you never use Dia's AI, it's still in a dozen places: a Chat button in the toolbar, Chats in the sidebar, a Chat suggestion every time you type in the command bar, Ask Dia when you right-click, shortcuts you can hit by accident, whole panes in Settings, and more. This one switch takes all of them away at once. Skip it if you use chat even now and then; the separate Hide tweaks let you pick and choose.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Turn Off AI**. Or run:

```sh
diatweaks enable turnOffAI
```

To send questions you type to your search engine as well, open **Dia → Settings → Advanced** and set **Address Bar** to **Prefer Search Engine**.

## What it hides

- The **Chat** button in the toolbar, and **Personalize**.
- The **Chats** button in the sidebar or tab bar.
- **Skills** under the search field on new tab pages.
- In the command bar: the **Chat** suggestion, **⌃⌘↩**, **Add tabs or files**, and the "Looking for chat?" banner. "Ask anything…" becomes "Search or enter address".
- **File → Chat…**, **New Chat**, **Focus Chat**, **Send Chat Prompt Now**, **Open Daily Brief** and **Dia → Personalize Dia**, with their shortcuts, including ones you set in Dia's Shortcuts settings.
- **Chat With This Tab**, when you right-click a tab and on the card when you point at one.
- **Ask Dia about…** when you right-click selected text.
- In Settings: the **Apps** and **Skills** panes, **Morning Brief**, the **Chat events** and **Daily report** sounds, and the chat shortcuts.

Turn it off and they all come back.

## FAQ

<details>
<summary><strong>Does it make Dia use less memory?</strong></summary>

Not by much. It hides AI rather than removing it from Dia, so the parts that run behind it are still there.

</details>

<details>
<summary><strong>Why is there a little extra space under the suggestions?</strong></summary>

Dia sizes the suggestion list for every row, the hidden Chat row included, so its space stays at the bottom.

</details>

<details>
<summary><strong>What about Hide Chat Button and the other Hide tweaks?</strong></summary>

They still work on their own. With this on, what they hide stays hidden whether they're on or off.

</details>

<details>
<summary><strong>Is Chat with Support still there?</strong></summary>

Yes. It's how you reach Dia's support team, so **Help → Chat with Support** stays.

</details>

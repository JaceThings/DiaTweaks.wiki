Stops the “Connect to Dia?” and “Reconnect to Dia?” prompts that Dia shows when you visit logged-in apps or use Chat. Apps stay disconnected, and you can still connect them yourself in Dia’s Apps settings.

![Hide Connect App Prompt off, then on](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-hideConnectAppPrompts.webp)

## Why use it

When you sign in to sites like SharePoint, Slack, Notion, or Google apps, Dia pops up a prompt offering to connect them to Chat and turn on automatic connections. If you don’t want to link work or personal apps to Chat, dismissing those prompts every time gets in the way.

- Handy if you use logged-in web apps you don’t want linked to Chat, or keep seeing reconnect prompts.
- Skip it if you want Dia to offer connecting newly signed-in apps as you browse.

## Turn it on

Open **Dia → Settings → Patches → Hide AI Prompts & Buttons** and switch on **Hide Connect App Prompt**. Or run:

```sh
diatweaks enable hideConnectAppPrompts
```

**Turn Off AI** hides these prompts too.

## FAQ

<details>
<summary><strong>Does this connect the app or enable auto-connect?</strong></summary>

No. Each prompt is dismissed through its own “Don’t connect” or “Not now” path, never the OK button, so the app stays disconnected and “Automatically connect my logged-in apps” is never saved.

</details>

<details>
<summary><strong>Can I still connect apps manually?</strong></summary>

Yes. Open **Dia → Settings → Apps** and connect any app there. This tweak only stops the automatic “Connect to Dia?” and “Reconnect to Dia?” prompts.

</details>

<details>
<summary><strong>What if I already have Turn Off AI on?</strong></summary>

**Turn Off AI** covers this tweak automatically, so the switch stays greyed out while **Turn Off AI** is on.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. Prompts stay hidden in both layouts.

</details>

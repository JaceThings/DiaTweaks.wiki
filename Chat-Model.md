Chooses which model Dia's chat uses, from the models Dia already lists. **Dia Default** leaves Dia's own choice alone. It's off by default.

## Why use it

Dia picks a chat model for you. If you'd rather use one yourself, such as a fast one for quick questions or a larger one for hard ones, this lets you.

Your account still decides which models work. Dia can turn down a model your plan doesn't include, and its own upgrade prompts still apply. Skip this if you're happy with Dia's choice.

## Turn it on

Open **Dia → Settings → Patches**, switch on **Chat Model** and pick a model from the menu under the switch. Or run:

```sh
diatweaks enable diaChatModel
```

That turns it on, and you pick the model in Settings.

If Dia's chat helper was already running when you turned it on, DiaTweaks asks to relaunch Dia: choose **Relaunch**. After that, a new model applies to the next message you send, and turning the tweak off or picking another model needs no relaunch.

## Options

The menu shows **Dia Default** and every model Dia lists in your version, in Dia's order. DiaTweaks reads the list from Dia itself, so a model Dia adds appears after you update Dia.

[Fall Back to Dia Default](Fall-Back-to-Dia-Default) decides what happens when the model you saved is no longer in that list.

## What it changes

Dia talks to its chat engine over a private socket on your Mac. DiaTweaks relays that socket and, in each chat request that names a model, swaps in the one you picked. Every other message goes through untouched.

It only touches Dia's main chat. Morning Brief, Skills and Dia's other background requests keep their own models.

## Works with

While [Turn Off AI](Turn-Off-AI) is on, this switch is hidden and Dia's chat requests aren't changed. Pause Tweaks and Safe Mode leave Dia's socket alone too.

## FAQ

<details>
<summary><strong>The chat sidebar still shows a plans screen</strong></summary>

Dia decides from your plan and chat usage whether the chat sidebar is available, and shows its upgrade screen when it isn't. This tweak only changes which model answers the messages you send, so it doesn't change that check.

If chat in a tab works but the sidebar asks you to upgrade, that's Dia's plan check. [Hide Upgrade Banner](Hide-Upgrade-Banner) only hides the banner under the command bar.

</details>

<details>
<summary><strong>A model I picked doesn't answer</strong></summary>

Dia lists models that not every account can use. If your plan doesn't include one, Dia rejects the message. Pick another model, or choose **Dia Default**.

</details>

<details>
<summary><strong>Where does the list come from?</strong></summary>

From the model list inside Dia. If a Dia update changes how that list is stored, the menu shows only **Dia Default** and chat keeps using Dia's own choice until DiaTweaks is updated.

</details>

<details>
<summary><strong>Does it work with tabs at the top?</strong></summary>

Yes. It changes which model answers, not anything you see in Dia's window.

</details>

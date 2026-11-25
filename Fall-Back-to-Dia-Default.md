Uses **Dia Default** when the model you saved is no longer in Dia's list, so a Dia update that drops a model can't leave your chat stuck on it. It's on by default.

## Why use it

Dia removes models from time to time. Without this, DiaTweaks would keep asking for the removed one and Dia would turn the message down. With it, chat goes back to Dia's own choice until you pick another model.

Turn it off if you want DiaTweaks to keep sending the saved model whatever Dia lists, for example while you wait for a model to come back.

## Turn it off

It's on by default once Chat Model is on. Open **Dia → Settings → Patches → Chat Model** and, under **Options**, switch off **Fall Back to Dia Default**. Or run:

```sh
diatweaks disable diaChatModelFallback
```

## Needs

[Chat Model](Chat-Model). Settings greys out this switch until that's on, and `diatweaks enable diaChatModelFallback` offers to turn it on too.

## FAQ

<details>
<summary><strong>Does it change the model I saved?</strong></summary>

No. Your choice stays in the menu. If the model comes back in Dia's list, chat uses it again.

</details>

<details>
<summary><strong>What if Dia's list can't be read?</strong></summary>

Then no model counts as listed, and with this on, chat uses Dia's own choice. With it off, your saved model is still sent.

</details>

Leaves every site out of AI history search until you include it yourself from the address bar. Sites you already included or excluded keep their setting.

## Why use it

Dia includes every site you visit in AI history search by default, so the address bar shows **Include in AI history search** switched on for each new site and you have to turn it off one site at a time. This tweak flips that default: a site Dia has no setting for starts excluded, and the switch only turns on when you turn it on.

- Handy if you want AI history search to cover only the sites you pick.
- Skip it if you want Dia to search everything you browse without extra steps.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Exclude Sites from AI History Search** under **AI**. Or run:

```sh
diatweaks enable excludeSitesFromAIHistory
```

**Turn Off AI** covers this tweak automatically, so the switch stays greyed out while **Turn Off AI** is on.

## FAQ

<details>
<summary><strong>Does it delete or change sites I already set?</strong></summary>

No. It only changes what Dia does for a site it has no setting for. Sites you already included or excluded keep exactly the setting they have, and nothing is written to Dia's database.

</details>

<details>
<summary><strong>Can I still include a site?</strong></summary>

Yes. Open the site menu in the address bar and switch **Include in AI history search** on. That site stays included from then on.

</details>

<details>
<summary><strong>What about sensitive sites?</strong></summary>

Unchanged. Sites Dia treats as sensitive or unavailable still show their own message and stay out of AI history search.

</details>

<details>
<summary><strong>Does turning it off put everything back?</strong></summary>

Yes. Switching the tweak off, or turning on **Pause Tweaks**, restores Dia's own default immediately, with no relaunch.

</details>

<details>
<summary><strong>Why does it say it may need an update?</strong></summary>

The tweak changes two instructions in Dia's AI history search check. If a Dia update moves them, the tweak turns itself off instead of guessing.

</details>

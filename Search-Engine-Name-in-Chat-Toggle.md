Shows your search engine's name, not “Google”, in the address field's Chat toggle and its menu, so Kagi, DuckDuckGo and the rest read right.

## Why use it

The toggle in the address field switches between Chat and a web search. Dia always calls the search side “Google”, whichever engine you chose, so the toggle, its tooltip and its menu say the wrong thing.

- Use it if your default search engine isn't Google.
- If it is Google, it changes nothing.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Search Engine Name in Chat Toggle** under **Toolbar**. Or run:

```sh
diatweaks enable destinationToggleEngineName
```

## Works with

While [Hide Toolbar](Hide-Toolbar) is on, this switch is greyed out in Settings.

## FAQ

<details>
<summary><strong>Does it change the engine I search with?</strong></summary>

No. It only changes the name Dia shows. Your search engine stays as you set it.

</details>

<details>
<summary><strong>What if I change my engine?</strong></summary>

The name follows. It reads the engine of the window you're in, so profiles with different engines show their own.

</details>

<details>
<summary><strong>Where does the name show?</strong></summary>

On the toggle, in its tooltip and accessibility label, and in the menu that lists Chat and your search engine.

</details>

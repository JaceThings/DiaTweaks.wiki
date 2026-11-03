Blurs the page behind the [command bar](Command-bar) while it's open.

![Blur the page behind off, then on](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-commandBarBlur.webp)

## Turn it off

It's on by default. Open **Dia → Settings → Patches → Open New Tabs in Command Bar** and switch off **Blur Page Behind**. Or run:

```sh
diatweaks disable commandBarBlur
```

## Options

On the [command bar](Command-bar) page, **Blur Radius** sets how strong the blur is (4 pt to begin with), and **Blur Sidebar Too** blurs the whole window behind the bar instead of only the page.

## Needs

[Command bar](Command-bar). Settings only shows this switch while that's on, and `diatweaks enable commandBarBlur` offers to turn it on too.

## Works with

[Darken Page Behind](Darken-the-page-behind). With both on, the page is blurred and darkened.

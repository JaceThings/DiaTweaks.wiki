Part of [Discoveries](Discoveries).

### Dev notifications

With `devTools` on, `com.diapatches.dev.set` flips a tweak, and `com.diapatches.dev.dump` writes every window's view tree to `views.txt` beside the dylib.

### Tab layout without clicking

It's saved per window in the `persistedWindowData` default, as `"tabLayoutStyle":{"sidebar":{}}` or `{"tabStrip":{}}`. Edit it while Dia is quit.

**View → Show Tabs in Sidebar** switches the front window while Dia runs, but clicked while a new window's command bar is still open, it does nothing.

### Driving Dia from a script

- Test in a new window of your own, and check it's in front before every keystroke. A window that's open at the start is someone's real tabs.
- System Events' ⌘T doesn't open a new tab in a second window. Clicking **File → New Tab** does.
- With several windows open, read state from the key window only. The first window in `NSApp.windows` is often another one.

### Catching a one-frame glitch

Screenshots in a loop are too slow. Record the window alone with ScreenCaptureKit at 120 fps, compare frames to the resting one, and always record stock Dia (tweak off) as well. Several glitches turned out to be Dia's own.

### Installing a build

Copy the dylib to a new file, then `mv` it over the installed one. Copying over it in place makes Dia die with "Code Signature Invalid".

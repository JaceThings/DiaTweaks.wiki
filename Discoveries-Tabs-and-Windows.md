Part of [Discoveries](Discoveries).

### Tab order

`appleScriptWindows` and then `appleScriptTabs` list tabs in on-screen order, with `tabId`, `URL` and `close:`.

### Moving tabs

The browser delegate can create tab groups, add and remove tabs, and run `moveTabGroupWithId:toNewIndex:`. The group index counts from the first unpinned tab. To move a single tab, put it alone in a temporary group, move the group, then ungroup it.

### Front window

The key window is often Settings or a popover. Walk `NSApp.orderedWindows` front to back for the first browser window.

### Tab switcher (⌃⇥)

`RecentTabsWindowController` keeps its list in `viewModel.stateSubject.currentValue`, and doesn't refresh while open. It commits as soon as a ⌘ flag change arrives, before local event monitors run. To catch ⌘W in it, hook `-[NSApplication nextEventMatchingMask:untilDate:inMode:dequeue:]`.

### Downloads

Dia opens the downloads list itself when a download starts, usually while the click on the page's link is still the current event. To tell that apart from the user asking, check the click is on the button, and count `-accessibilityPerformPress` too, as VoiceOver and Full Keyboard Access use it.

### Native messaging hosts

They're started with `posix_spawn`. Interposing it lets a tweak start a different helper.

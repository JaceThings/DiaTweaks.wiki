What we've learned about how Dia is built while making tweaks, and what worked when changing it. Class names are as they appear in a view dump (`com.diapatches.dev.dump`), and may change with any Dia update.

## Reading Dia's state

- **Swift fields.** Most of Dia is Swift. `-safeSwiftValueForKey:` (from AXCoreUtilities, loaded in every AppKit app) reads a Swift property by name, such as `spaceID`, `itemViews` or `isSelected`.
- **Swift collections come back as `__SwiftValue`.** Dictionaries usually bridge, but arrays often don't. Calling `count` or other `NSArray` methods on one crashes Dia. Parse its `description` instead, for example with a UUID regex.
- **Dictionaries keyed by a Swift struct.** Keys such as `SpaceID` describe themselves as the ID, so `[key description]` gives you a string to compare.
- **Lazy properties** are stored as `$__lazy_storage_$_name`, for example the profile dot `$__lazy_storage_$_dotView`.

## The window

- **Corners.** Dia's windows have no toolbar, so macOS gives them 16 point corners rather than the 26 points of macOS 26 apps. The private `-_setCornerRadius:` followed by `-_updateWindowCornerMask` changes them.
- **The background is tiled.** `WindowFrameBackgroundView` holds several `WindowBackgroundBaseView` tiles of `NSVisualEffectView` around the page, not one view behind it. Each tile blurs on its own, so the seams flash while the sidebar slides. Giving every tile the whole window's frame removes the seams, and the color doesn't change.
- **The theme color is a separate layer.** `WindowBackgroundOverlayTintView` sits above the tiles. To see through the window, hide it, set `window.opaque = NO` and `backgroundColor = clearColor`, and set the tiles to `NSVisualEffectBlendingModeBehindWindow` and `NSVisualEffectStateActive`. Otherwise they go flat when Dia isn't in front.
- **Two copies of the tint.** The selected tab draws its own small `WindowBackgroundOverlayTintView`. When looking for the window's tint, only take one whose grandparent is the theme frame.
- **Glass.** `NSGlassEffectView` has 24 private variants, set through `_variant`. Once drawn, a glass view keeps the variant it had, so make a new view to change variant.

## The page

- **The rounded page** is an `ARCUI.FlippedView` inside `ContentContainerView`. Its layer's `cornerRadius` does the clipping.
- **Different corners need `cornerRadii`, not a mask.** Dia crossfades a page that has a mask whenever it resizes. CALayer's private `cornerRadii` takes four sizes, in on-screen order from the top left, and animates like any property. Setting `cornerRadius` afterwards doesn't reset them.
- **Shadow and border are paths.** An `ARCUI.ShadowView` draws a `shadowPath`, masked by a `CAShapeLayer` so the shadow only shows outside the page, plus a `CAShapeLayer` stroke for the border. All three have Dia's corner shape baked in, and need reshaping with the page.
- **Dia animates those paths itself,** under the keys `pathAnimation` and `shadowPathAnimation`. A separate animation of your own drifts out of step. Reshape the animation's `fromValue` and `toValue` as Dia adds it (`-addAnimation:forKey:`), and reshape paths as Dia sets them (`-setPath:`, `-setShadowPath:`). Changing them later in layout shows Dia's shape for one frame.
- **Mask layers have no superlayer,** so walking up from a layer won't find the page it belongs to. Keep a weak map from each layer you change to its page.
- **Animation starts from the screen.** Dia often starts an animation from a path you set earlier. Remember the paths you set, and map them back to Dia's own before reshaping again.
- **Sidebar show and hide.** Dia sets the page's frame inside an `NSAnimationContext` lasting 0.25 seconds. Read `duration` and `timingFunction` in the frame setter to match it.
- **The white strip** at the page's edge while it resizes is Chromium redrawing the page a few frames late. It happens in stock Dia.

## The sidebar

- **The sidebar that floats over the page** while tabs are hidden is `FloatingSidebarContainerView`, a separate popover with its own tint and effect views. Restyle it on its own, not through the window.
- **Dia sets its corner radius outside layout.** A layout hook alone loses the change half the time. Watch the layer's `cornerRadius` with KVO, and reapply when it changes.
- **The header stack keeps room for hidden views.** Hiding the traffic lights (`ARCUI.WindowStandardButtons`) leaves a gap. `-setVisibilityPriority:NSStackViewVisibilityPriorityNotVisible forView:` closes the gap and can be undone. Changing `detachesHiddenViews` drops the view from the stack for good.
- **Profile dots.** `SpaceSwitcherItemView` redraws selection in `-updateLayer`, not `-layout`. Dia also moves the items outside layout, so spacing changes belong in `-setFrame:`. Profiles are keyed by `spaceID`, which survives renames.
- **Pinned tab border.** The colored border round the selected pinned tab is its own view, `SelectionOutlineView`, inside each `TabDockItemView`.

## Tabs and windows from code

- **Tab order.** `appleScriptWindows` and then `appleScriptTabs` list tabs in on-screen order, with `tabId`, `URL` and `close:`.
- **Moving tabs.** The browser delegate can create tab groups, add and remove tabs, and run `moveTabGroupWithId:toNewIndex:`. The group index counts from the first unpinned tab. To move a single tab, put it alone in a temporary group, move the group, then ungroup it.
- **Front window.** The key window is often Settings or a popover. Walk `NSApp.orderedWindows` front to back for the first browser window.
- **Tab switcher (⌃⇥).** `RecentTabsWindowController` keeps its list in `viewModel.stateSubject.currentValue`, and doesn't refresh while open. It commits as soon as a ⌘ flag change arrives, before local event monitors run. To catch ⌘W in it, hook `-[NSApplication nextEventMatchingMask:untilDate:inMode:dequeue:]`.
- **Downloads.** Dia opens the downloads list itself when a download starts, usually while the click on the page's link is still the current event. To tell that apart from the user asking, check the click is on the button, and count `-accessibilityPerformPress` too, as VoiceOver and Full Keyboard Access use it.
- **Native messaging hosts** are started with `posix_spawn`. Interposing it lets a tweak start a different helper.

## Password managers

- **Helpers check who started them.** Apple's Passwords helper has a launch constraint, and 1Password's helper checks the parent browser's code signature. A patched Dia, signed on your Mac, passes neither, but the original Dia, kept unpatched, passes both.
- **1Password's helper is sandboxed** and can only read apps under `/Applications`. A clone there (`clonefile`, instant on APFS) works; one in `~/Library` doesn't.
- **Launch Services registers any app in `/Applications`,** hidden folders included, and may then send links and "open Dia" to it. Run `lsregister -u` on the copy after starting it.

## Testing

- **Dev notifications.** With `devTools` on, `com.diapatches.dev.set` flips a tweak, and `com.diapatches.dev.dump` writes every window's view tree to `views.txt` beside the dylib.
- **Tab layout without clicking.** It's saved per window in the `persistedWindowData` default, as `"tabLayoutStyle":{"sidebar":{}}` or `{"tabStrip":{}}`. Edit it while Dia is quit.
- **Catching a one-frame glitch.** Screenshots in a loop are too slow. Record the window alone with ScreenCaptureKit at 120 fps, compare frames to the resting one, and always record stock Dia (tweak off) as well. Several glitches turned out to be Dia's own.
- **Installing a build.** Copy the dylib to a new file, then `mv` it over the installed one. Copying over it in place makes Dia die with "Code Signature Invalid".

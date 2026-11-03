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

## The new tab page

- **Its bar works on its own.** The bar on the new tab page is `AssistantPanelUIBase.AssistantPanelRootView`. Moved into another view, even with its tab in the background, its suggestions, chats, `@` and `/` keep working, and what it opens loads in its own tab. Its "Add tabs or files" button only opens its menu while the new tab page shows, but typing `@` opens the same menu.
- **Only a backdrop layer blurs the page.** Snapshots and `CIFilter` backgrounds can't see web content, which Chromium's GPU process draws. A private `CABackdropLayer` with a `gaussianBlur` `CAFilter` can.
- **Going back before the first draw.** Focusing the previous tab from the new tab page's `-viewDidMoveToWindow` keeps the new tab page from ever showing. But Dia, still switching tabs, then takes the page's `WebContentsHostView` out of the window. The page keeps showing through Chromium's compositor layer but takes no clicks. Adding the view back before the window draws (a run loop observer on `kCFRunLoopBeforeWaiting`), pinned to its parent with constraints, fixes it.
- **Overlays should live in the page's card.** Dia animates the card's layer when the sidebar slides, so a view placed from outside jumps to the end straight away. A subview of the card moves and clips with it.
- **Closing a window's last tab** opens the new tab that replaces it before the old one is gone, so for a moment both are in `appleScriptTabs`. The Close Tab shortcut in `NSApp.currentEvent` is the only sign of a close at that moment.
- **Shortcuts before Dia.** A local `NSEvent` monitor sees a menu's shortcut before the menu does, and returning `nil` stops it. The sidebar's New Tab button is `TabList.NewTabCellView`, which acts on `-mouseDown:`.
- **⌘L's bar is the same panel.** Open Command Bar puts an `AssistantPanelRootView` in a `DynamicPopover` root view on the window's frame view, set up to edit the current tab. It can be moved out like the new tab page's, and closes with the popover; `cancelOperation:` sent to its text view closes it as Escape does. A new one is made each time.
- **⌘L's bar has its own style.** Its text is 13 points where the new tab page's is 16, kept in `BoostCommandBar.TextContainerView`'s `font` ivar, and the first `Double` of `BoostCommandBar.RootView`'s `layoutConfiguration` (the space above the text) is 19 where the new tab page's is 21. Dia writes the 19 back a few times while it opens, after sizing the bar by it. It builds the bar over about 90 ms, from a 30 point strip to full height, then fades the toolbar in over 0.16 s; the toolbar's `alphaValue` turning 1 marks it built.
- **The popover's root view tells when ⌘L opens and closes.** Its `-viewDidMoveToWindow` runs with a window as the bar opens and without one as it closes, so the bar can be lifted out and put back there. The popover hides the bar's own `ShadowView`, drawing its shadow itself, so a lifted bar needs it shown again.
- **Swift properties can be set from Objective-C.** `class_getInstanceVariable` finds a Swift class's stored properties by name. An object one, like the `font` above, can be assigned through a `__strong` pointer at its address, which ARC retains and releases as usual.
- **Skipping Dia's own animations.** Removing every animation from the bar's layer tree (`-removeAllAnimations`, recursively) drops the fades Dia already started, and the bar shows as it ends up.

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

Part of [Discoveries](Discoveries).

## The window

### Corners

Dia's windows have no toolbar, so macOS gives them 16 point corners rather than the 26 points of macOS 26 apps. The private `-_setCornerRadius:` followed by `-_updateWindowCornerMask` changes them. macOS 26.7 has no `-_updateWindowCornerMask`, and its older `-_cornerMaskChanged` redraws the mask there.

### The background is tiled

`WindowFrameBackgroundView` holds several `WindowBackgroundBaseView` tiles of `NSVisualEffectView` around the page, not one view behind it. Each tile blurs on its own, so the seams flash while the sidebar slides. Giving every tile the whole window's frame removes the seams, and the color doesn't change.

### The theme color is a separate layer

`WindowBackgroundOverlayTintView` sits above the tiles. To see through the window:

- hide it
- set `window.opaque = NO` and `backgroundColor = clearColor`
- set the tiles to `NSVisualEffectBlendingModeBehindWindow` and `NSVisualEffectStateActive`, or they go flat when Dia isn't in front

### Inside the tint

The tint holds a white or black wash, an `ARCUI.BackgroundColorView` at 70%, under a gradient of the profile's color at about 36%. A profile with no color still gets the gradient, as 3% grey. The wash is what covers the material, so hide only it to see through the window and keep the profile's color.

### Two copies of the tint

The selected tab draws its own small `WindowBackgroundOverlayTintView`. When looking for the window's tint, only take one whose grandparent is the theme frame.

### Glass

`NSGlassEffectView` has 24 private variants, set through `_variant`. Once drawn, a glass view keeps the variant it had, so make a new view to change variant.

### Dia's own toasts

Dia 1.56 shows its own toasts, such as "Copied Current URL" after ⇧⌘C, in a `_TtC11DiaToastsV210ToastPanel`. Older versions don't have the class. DiaTweaks adds no toast for the toolbar now, but `Patches/Peek`, deprecated and turned off by default in 1.2 for Dia's native Peek, still shows its own Copied message when you copy a Peek card's URL, with `DPShowCopyToast`.

### Prompts are popovers

Dia's downloads list (`DownloadsButton.DownloadsMenuViewController`) and the "not working correctly?" prompt after a few reloads (`NavigationBar.AdBlockReloadNudgeContentViewController`) are `NSPopover`s. To stop one, hook `-[NSPopover showRelativeToRect:ofView:preferredEdge:]` and skip it when `contentViewController` is that class.

### The Connect app prompt isn't a popover

The "Connect … to Dia?" prompt, and its "Reconnect" form, is a `Dialog.DialogPanelView`. Dia shows it three ways: as a sheet (`-beginSheet:completionHandler:`), in its own `DialogPanelWindowController` window, and as an overlay in a `DialogPanelViewController`'s view. Hiding it has to cover all three. A sheet or window is made see-through before it's ordered in (alpha 0, no mouse events, no animation), and an overlay's view is hidden. The panel is told by its title, which starts with "Connect " or "Reconnect " and ends with " to Dia?".

Hiding isn't answering. The tweak then sends `-handleButton:` to the panel with its own decline button, "Don't connect…" or "Not now", so Dia's Swift continuations and cooldown clean up without connecting.

### The Ask button became a capsule

Dia 1.58.1 replaced the Ask button's tooltip with an intro popover, which dropped the accessibility label "Chat with this tab" the button was found by. It's a `NavigationBar.NavigationBarCapsuleButton` now, with the action `didClickAskButton:`. The class alone isn't enough, as Split View's button and others are capsules too, so a match needs the label, the action or the tooltip as well.

### The new tab logo moved in 1.58

Dia 1.58 draws the new tab page's logo with a `NewTabPage.LogoView` holding a `PowerUp.LogoTexturedMaskView`. The `DiaIconButton` and `LogoParticleView` earlier versions used are no longer on the page, so a tweak matching only those hid nothing, and its own check passed because nothing it looked for was there. A class named `NewTabPage.LogoView` is registered under `_TtC10NewTabPage8LogoView`, so a lookup cache that checks a hit against the class's own name has to compare the two part by part.

### Edge-to-Edge in full screen only

One number drives Edge-to-Edge's frames, corners and popover shift: the patch's own ease, times one minus Only in Full Screen's ease while the window isn't in full screen. Both ease on and off, so entering or leaving full screen glides, and the sidebar corners and popovers follow the same amount. Each full screen notification re-lays out every container on the next turn, over a snapshot of the container set, as setting a frame calls the hook again and adds to it.

### Double-clicking the window's top edge

Dia keeps a 6 point border around the window's content, and the top of it is where a title bar would be. The first click of a double-click there starts Dia's border resize and sits in its tracking loop, which never reaches a title bar. A local mouse-down monitor still sees the second click, and acts before a resize can start. Zoom on Double-Click calls the frame view's `_handlePossibleDoubleClickWithModifiers:`, which follows System Settings for a title bar double-click (fill, zoom, minimise or nothing), where `_zoomWindowWithDoubleClick` always zooms. Controls, text and the page keep their clicks, along with a few of Dia's own views that aren't controls. The toolbar, sidebar header and tab strip give theirs up, as the border sits over them.

### App Icon and the sealed bundle

Dia's icons are in `Contents/Resources/Assets.car`. To switch them, `diapatch` builds catalogs in a folder for each build under its own home, makes `Assets.car` a symlink to the current one and sets `CFBundleIconName` to `DiaChosenIcon`. A symlink out of the bundle fails `codesign --strict` (error -67003), so the link exists only while App Icon is on. With it off, paused or in safe mode, `diapatch` copies the real catalog back as `Assets.car.new`, renames it into place and puts the icon name back. It finds the real catalog in the untouched copy of the same build, then in its saved `base.car`, since the one in the bundle may be the link itself.

## The page

### The rounded page

It's an `ARCUI.FlippedView` inside `ContentContainerView`. Its layer's `cornerRadius` does the clipping.

### Different corners need `cornerRadii`, not a mask

Dia crossfades a page that has a mask whenever it resizes. CALayer's private `cornerRadii` takes four sizes, in on-screen order from the top left, and animates like any property. Setting `cornerRadius` afterwards doesn't reset them.

If all four are 0, Core Animation stops using them and clips to `cornerRadius` again, so a page that should be square goes round. Use 0.01 for a square corner.

Going back to round takes more than `cornerRadius`. Once `cornerRadii` has been set, even to 0.01, the layer keeps using them, so a later `cornerRadius` alone doesn't show. Set them to 0 to clear them. Some releases keep `_usesCornerRadii` on for all-zero radii, or won't store zero at all, so look at the layer again afterwards: if it still uses them, set all four corners to `cornerRadius`, which draws the same plain rounded rect. Reading a layer back works the same way, and all-zero radii count as unset, so read `cornerRadius` then.

### Shadow and border are paths

An `ARCUI.ShadowView` draws a `shadowPath`, masked by a `CAShapeLayer` so the shadow only shows outside the page, plus a `CAShapeLayer` stroke for the border. All three have Dia's corner shape baked in, and need reshaping with the page.

### Dia animates those paths itself

It uses the keys `pathAnimation` and `shadowPathAnimation`. A separate animation of your own drifts out of step. Instead:

- reshape the animation's `fromValue` and `toValue` as Dia adds it (`-addAnimation:forKey:`)
- reshape paths as Dia sets them (`-setPath:`, `-setShadowPath:`)

Changing them later in layout shows Dia's shape for one frame.

### Mask layers have no superlayer

Walking up from a layer won't find the page it belongs to. Keep a weak map from each layer you change to its page.

### Animation starts from the screen

Dia often starts an animation from a path you set earlier. Remember the paths you set, and map them back to Dia's own before reshaping again.

### Sidebar show and hide

Dia sets the page's frame inside an `NSAnimationContext` lasting 0.25 seconds. Read `duration` and `timingFunction` in the frame setter to match it.

### The white strip

The strip at the page's edge while it resizes is Chromium redrawing the page a few frames late. It happens in stock Dia.

### The link address bubble

The address that shows when you point at a link is `StatusText.StatusTextView`, in a `StatusTextContainerView` along the bottom of the page's container.

### Taking turns with Dia on a frame

A tweak that sets a view's frame during layout, after Dia has set it, can start a fight: Dia sets its own back, the tweak sets it again, and once the passes outnumber the views in the window, AppKit throws its layout loop exception and Dia quits. It happened entering and leaving full screen with Edge-to-Edge, and while the menu bar slides in with Compact Sidebar Header, 8 to 100 seconds after launch. `DPMayAdjust` lets a tweak change a view's frame 8 times in one run loop turn, then leaves Dia's frame and lays the window out again once the run loop has waited, or after 0.1 seconds if it never gets to wait.

### Colors with alpha keep one appearance

`[NSColor.labelColor colorWithAlphaComponent:]` is fixed to the appearance it was made in, so it stays white on a light background. For one that follows the view, use `+colorWithName:dynamicProvider:` and resolve `labelColor` inside `-performAsCurrentDrawingAppearance:` on the appearance it's given.

### Concentric corners

A button tucked into a window's corner looks right with that corner's radius set to the window's minus the gap, 16 − 6 = 10 points for a 6-point gap. Little Dia's buttons get one corner like that with a mask path. They never change size, so the crossfade under [Different corners need `cornerRadii`](#different-corners-need-cornerradii-not-a-mask) doesn't come up.

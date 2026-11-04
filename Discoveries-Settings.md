Part of [Discoveries](Discoveries).

### SF Symbols differ between macOS versions

A symbol name that's new in macOS 27, such as `circle.on.app.liquid.glass.fill`, gives `nil` on macOS 26, and `+[NSImageView imageViewWithImage:nil]` throws, which took down the whole Settings pane. Give each icon older fallbacks and use the first that exists.

`/System/Library/CoreServices/CoreGlyphs.bundle/Contents/Resources/name_availability.plist` lists the year each symbol arrived, and its `year_to_release` maps each year to a macOS version (2025 is macOS 26, 2026 is macOS 27), so you can check a name without an older Mac.

### Glass hints instead of tooltips

macOS 26's hints, the glass bubbles with an arrow that System Settings shows, are an `NSPopover` with a label in it. A few things it needs:

- Give the content view its `fittingSize` as its frame, and the view controller its `preferredContentSize`, before showing it. Otherwise a wrapping label lays out at zero width and the popover opens as a tall sliver.
- `NSPopoverBehaviorTransient` closes it on any click, and the click still reaches what it was aimed at, such as a Settings row.
- An `NSTrackingArea` doesn't retain its owner. Keep the owner alive with the view, and remove the area before letting the owner go.

`DPSetHint` in StdPatch does all of this.

### Resizable turns on the green button

The Patches pane makes the Settings window resizable so it can grow taller, and that turns on the green button, which then zooms or goes full screen. Disable `NSWindowZoomButton` and set `NSWindowCollectionBehaviorFullScreenNone` while the pane shows, and put both back when it goes.

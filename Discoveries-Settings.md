Part of [Discoveries](Discoveries).

### SF Symbols differ between macOS versions

A symbol name that's new in macOS 27, such as `circle.on.app.liquid.glass.fill`, gives `nil` on macOS 26, and `+[NSImageView imageViewWithImage:nil]` throws, which took down the whole Settings pane. Give each icon older fallbacks and use the first that exists.

`/System/Library/CoreServices/CoreGlyphs.bundle/Contents/Resources/name_availability.plist` lists the year each symbol arrived, and its `year_to_release` maps each year to a macOS version (2025 is macOS 26, 2026 is macOS 27), so you can check a name without an older Mac.

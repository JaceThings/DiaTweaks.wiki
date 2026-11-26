Part of [Discoveries](Discoveries).

### Dev notifications

With `devTools` on, `com.diapatches.dev.set` flips a tweak, and `com.diapatches.dev.dump` writes every window's view tree to `views.txt` beside the dylib.

### Tab layout without clicking

It's saved per window in the `persistedWindowData` default, as `"tabLayoutStyle":{"sidebar":{}}` or `{"tabStrip":{}}`. Up to Dia 1.55 you could edit it while Dia was quit; Dia 1.56 ignores the edit.

**View → Show Tabs in Sidebar** switches the front window while Dia runs, and its checkmark (`AXMenuItemMarkChar`) says which layout that window has. Clicked while a new window's command bar is still open, it does nothing. New windows, and windows restored after a relaunch, take the layout last chosen, so switch a throwaway window back to the sidebar when you're done.

Clicked through System Events while Dia is in the background, it does nothing, even after `AXRaise` on the window: activate Dia first. `make test` (it runs `test.sh`) reports tabs in the sidebar if any visible window has them, so switch each one.

### Driving Dia from a script

- Test in a new window of your own, and check it's in front before every keystroke. A window that's open at the start is someone's real tabs.
- System Events' ⌘T doesn't open a new tab in a second window. Clicking **File → New Tab** does.
- With several windows open, read state from the key window only. The first window in `NSApp.windows` is often another one.
- Tooltips and hover hints only come up for real mouse-moved events. Warping the pointer moves it without one, so post `kCGEventMouseMoved` events along a path instead.
- A window closed just before Dia quits can come back at the next launch. Check the window list after a relaunch.
- A window's position doesn't tell yours from a test window. A new window opens at the same spot as a full-size one. Count windows before and after, and remember the new window's ID.
- The Settings window has no title. Pick a pane with System Events' `set selected of row N of table 1 of scroll area 1 of splitter group 1`. Its scroll bar isn't exposed, so scroll with pixel scroll-wheel events.
- A page waiting on an image the server answers after a few seconds keeps loading that long, which is enough to see loading progress.

### Crashes that need an extension

Some crashes only happen with a certain extension installed. Install it in a separate test profile, so nobody's own profile runs it, and remove it from `chrome://extensions` when done. macOS's crash dialog belongs to the `UserNotificationCenter` process; its Ignore button dismisses it.

### Putting settings back

`defaults import` merges into the domain rather than replacing it, so keys a test added stay behind. Note each key's old value before a test and write it back after.

### A scratch settings domain for each test

Every tweak reads its saved switches through `DPSettingsDefaults()`, which follows `DIATWEAKS_DOMAIN` as it changes, so a test can send them all to a domain of its own instead of `com.diapatches`. The tests name it after themselves and their process ID, such as `com.diapatches.view-reuse-layout.<pid>`. The `Makefile` wraps them in `CLEAN_PLIST`, which runs the test, then on exit, even after a failure, runs `defaults delete` on the domain and removes `~/Library/Preferences/<domain>.plist`. A test that writes files also gets its own `DIAPATCH_HOME`, as `check-settings-sidebar-fallback` does with a folder from `mktemp -d` that it removes on exit. Compare `defaults export com.diapatches -` before and after to check a test left yours alone. `CONTRIBUTING.md` lists the variables that keep the scripts away from your own Dia.

### Posting the change notification between scenarios

Settings posts `DPPatchesDidChangeNotification` after every switch it flips, and tweaks that follow another tweak's switch, such as the ones Turn Off AI covers, only re-apply on it. The live test scenarios post it after each flip too, or those tweaks are checked against the last scenario's state.

### Waiting in tests

A fixed sleep fails on a slow runner, which can stall past it. `tests/runloop.h` has two helpers. `DPPumpUntil(done)` runs the main run loop in 10 ms steps until the block says yes, for up to 30 seconds. It returns `NO` if time runs out, so a test can fail once instead of failing everything after it.

`DPDrainMainQueue(seconds)` queues a block on the main queue. The queue is first in, first out, so once that block runs, everything queued before it has run too. Running the run loop until a date `seconds` away wasn't enough for a timer. That clock keeps going while a slow runner stalls, so the loop could end before GCD had fired a `dispatch_after` that was due inside it. With `seconds` above zero, the drain now also sets a `dispatch_after` of that length on the main queue, whose block `dispatch_async`es a flag back onto it, and waits for the flag and for the date. A timer of up to `seconds` set before the call is due no later than that one, so it has run by the time the flag does. The clock starts after the first drain, so a stall can't use it up.

When there's something to look at, such as a fade-out ending, wait for that with `DPPumpUntil` instead. The drag zone's check does now.

### A test that hangs

A test that blocks, in a button's tracking loop or a modal wait, would hold CI up for hours. `tests/watchdog.h` arms an alarm with `DPArmTestWatchdog(seconds)`, and `DPRunTest` and `DPStage` record the name of each stage. When the alarm fires, the test prints `FAIL: timed out during` and the stage, runs the cleanups registered with `DPOnTestCleanup`, and exits. `_exit` skips `atexit`, so scratch state is cleaned there. A second alarm ends it 5 seconds later if a cleanup waits on a lock the interrupted code holds.

A real `NSButton` tracks a click until a mouse-up that a synthetic event never delivers, and whether it returns first depends on the macOS build. Tests use a button that only counts `-mouseDown:`, and overlays that return nil from `-hitTest:` so a click reaches the buttons under them.

### Keeping the real pointer out of hover tests

Hover checks read the host's own mouse: `+[NSEvent mouseLocation]`, `+[NSEvent pressedMouseButtons]` and `+[NSEvent modifierFlags]`. They're class methods, so a test hooks the metaclass, `object_getClass(NSEvent.class)`, to answer a pointer well past any screen layout, (-100000, -100000), no buttons and no modifiers. A held button or Option on the machine running the tests changes what the code does, as the spare tab maker and Little Dia's link routing both look at them. Panels get the same care: swap `isVisible`, `makeKeyAndOrderFront:` and `orderOut:` for a flag, so no window is put on the desktop of whoever runs the test.

### Shared objects

The `Makefile` compiles each source file once per flavour, not once per test binary: `build/obj` for the plain build and `build/objsan` for AddressSanitizer and UBSan (`-fsanitize=address,undefined -fno-sanitize-recover=all`, so the first problem stops the test). The optional tweaks under `tweaks/` get `build/obj-tweaks` and `build/objsan-tweaks`. A test links the objects it needs through `$(call OBJ, …)` or `$(call OBJSAN, …)`, and the `.d` files rebuild only what a changed header touches.

### Catching a one-frame glitch

Screenshots in a loop are too slow. Record the window alone with ScreenCaptureKit at 120 fps, compare frames to the resting one, and always record stock Dia (tweak off) as well. Several glitches turned out to be Dia's own.

### Installing a build

Copy the dylib to a new file, then `mv` it over the installed one. `test.sh` copies it to a hidden `.DiaPatches.dylib.<pid>` beside the installed one and moves that into place. A rename leaves the old file's pages as they were for a Dia that still has it mapped. Copying over it in place changes them under that Dia, and macOS checks a mapped page against the signature when it's used, so on Apple Silicon it kills the process with SIGKILL, shown as "Code Signature Invalid".

The script stops Dia with SIGTERM first, which skips its quit notification, so it also sets safe mode's `launching` flag back to NO, or the next launch would count as a crash.

### The number of scenarios moves

`make test`'s pairwise scenarios are picked greedily in Settings order, so moving a tweak to another section changes how many there are. Every pair is still covered.

### Crashes after launch and safe mode

Safe mode turns tweaks off when Dia crashes soon after launch. Layout loop crashes came up to 100 seconds in, so it now counts a crash for 3 minutes after launch, not 15 seconds. Four such crashes in a row turn DiaTweaks off completely. After one launch that stays open or quits normally, the next launch brings Settings back with tweaks paused; that happens once per build.

### Packaging on a Mac

`ditto -c -k` keeps extended attributes, and macOS gives every file a build makes a `com.apple.provenance` attribute, so a zip packed on a Mac gets a `._` file beside each one. CI's runner doesn't add them. To pack a release by hand, copy the files somewhere, run `xattr -cr` on them and zip with `ditto -c -k --norsrc`.

### CI builds with an older SDK

CI's Xcode is older than the Mac we test on, so an API that's new in macOS 27 builds here and fails there. Check the `make` job on a PR before merging, and reach new properties by name until CI's SDK catches up.

### Modifier keys get stuck

A synthetic click posted with Shift or ⌘ can leave the key down for every later click, which turns them into Shift- or ⌘-clicks: Peek opens and links go to background tabs. Post key-up events for every modifier after any test that holds one.

### Timing and drawing inside Dia

A dev notification can time Dia's own code where it runs, such as selecting a Settings pane, and render a view offscreen with `-cacheDisplayInRect:toBitmapImageRep:` to compare before and after pixel by pixel. An `NSWindow` made in code is released when closed unless `releasedWhenClosed` is NO, and with ARC that crashes Dia.

### Window order

`CGWindowListCopyWindowInfo` with on-screen windows lists them front to back with their app and number, no screen recording permission needed. It's how to check which windows came forward.

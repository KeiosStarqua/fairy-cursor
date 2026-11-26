# Architecture

This document describes how **fairy cursor** is put together: its modules, the
runtime objects that own state, the flow of a capture from the screen to another
app, and the platform mechanics that make it work. For user-facing behaviour and
build commands, see [README.md](README.md).

## 1. At a glance

Fairy cursor is a **menu-bar-only macOS app** (`LSUIElement`, `.accessory`
activation policy, no storyboard and no `@main`; entry point is
`sources/app/main.swift`). It follows the cursor carrying a stack of
screenshots/screen recordings, lets the user drop that stack with a
double-click or discard it by shaking, and offers three opt-in *capabilities*:
screenshots, notes, and screen recording.

Three constraints shape almost every design decision:

1. **It observes rather than captures.** It does not implement screenshot
   shortcuts; it notices macOS screenshots (via ausm's `ScreenshotMonitorKit`)
   and recaptures them. Users can change the shortcuts in System Settings.
2. **Everything is local.** No network calls; captures, notes and settings stay
   on the Mac. Permissions are requested only for what enabled capabilities need.
3. **It must not appear in what it carries.** Its panels are click-through,
   non-activating, excluded from screen capture (`sharingType = .none`) and from
   accessibility hit-testing (`setAccessibilityElement(false)`).

The app targets **macOS 26** and is built as a Swift package (`Package.swift`,
swift-tools-version 5.9). There is no Xcode project.

## 2. Module map

`Package.swift` defines six build targets plus one test target:

| Target | Path | Role | May depend on |
|---|---|---|---|
| `FairyCore` | `sources/core` | Pure decision logic. Foundation/CoreGraphics only — no AppKit, no live event taps, no accessibility. Fully unit-tested. | nothing |
| `FairyKit` | `sources/kit` | The contract capabilities are written against: `Capability`, `FairyHost`, `HeldScreenshot`, shared UI/theme/folder/permission helpers. | AppKit, SwiftUI (not `FairyCore`) |
| `FairyScreenshots` | `sources/capabilities/screenshots` | Screen-capture takeover and screenshot delivery. | `FairyKit`, `FairyCore`, `ScreenshotMonitorKit` |
| `FairyNotes` | `sources/capabilities/notes` | Sticky notes as Markdown files. | `FairyKit`, `FairyCore`, `CursorMonitorKit` |
| `FairyRecording` | `sources/capabilities/recording` | Screen recording, zoom, on-screen ink. | `FairyKit`, `FairyCore` |
| `FairyCursor` | `sources/app` | Executable host: app delegate, menu, settings, guide, cursor monitoring, drop routing. | all of the above + `CursorMonitorKit` |
| `FairyCoreTests` | `tests/core` | Unit tests for the pure core. | `FairyCore` |

```mermaid
graph TD
    Core[FairyCore<br/>pure logic] --> App
    Kit[FairyKit<br/>contract + shared UI] --> App
    Kit --> Screenshots[FairyScreenshots]
    Core --> Screenshots
    Kit --> Notes[FairyNotes]
    Core --> Notes
    Kit --> Recording[FairyRecording]
    Core --> Recording
    Screenshots --> App[FairyCursor<br/>executable host]
    Notes --> App
    Recording --> App
    AUSM[ausm: CursorMonitorKit<br/>ScreenshotMonitorKit] --> App
    AUSM --> Screenshots
    AUSM --> Notes
```

The **central dependency rule**: a capability imports `FairyKit` (and optionally
`FairyCore`) but **never another capability**. Everything two capabilities need
to share goes through `FairyHost`. This is why turning one capability off cannot
break the others, and it is the main thing to preserve when adding features.

`ausm` ([foundation-interface/ausm](https://github.com/foundation-interface/ausm))
supplies the low-level activity monitoring: `CursorMonitor` (cursor moves,
clicks, double-clicks, and what is under the cursor) and `ScreenshotMonitor`
(screenshot sessions and captures). It is a SwiftPM dependency pinned from
`0.1.2`; `AUSM_ROOT=/path/to/ausm` builds against a local checkout instead. Its
kits are compiled into the app — nothing is needed at runtime.

### Source tree

```
sources/
  core/                  HeldPile, ShakeDetector, DropPolicy, PastePolicy,
                         EditableResolver, CanvasPolicy, FinderDropPolicy,
                         CaptureWatchdog, RecordingViewport, Ink, Freehand
  kit/                   Capability + FairyHost protocol, HeldScreenshot,
                         Permissions, WebAccessibility, Finder,
                         SystemScreenshotLocation, Theme, SettingsRows, KeyChip
  capabilities/
    screenshots/         ScreenshotsCapability, SystemScreenshotTakeover,
                         ScreenshotSaver, ScreenshotOverlay/watchdog
    notes/               NotesCapability, NoteSummoner, NotesController,
                         NoteStore/NoteFile, NoteView, MarkdownEditor, NoteContext
    recording/           RecordingCapability, RecordingInput, ScreenRecorder,
                         RecordingFrame, InkOverlay, CursorScale
  app/                   main, AppDelegate (= FairyHost), FairyState,
                         FairyPanel/FairyView/Follower, CapabilityRegistry,
                         DropRouter, AXNode/DropSpotInfo, PasteTarget, Keys,
                         FinderTarget, SettingsWindow, GuideWindow/GuideScenes,
                         AppSettings, Relocation, LogoMark
tests/core/              one test file per core concern (165 tests)
resources/               Info.plist, entitlements, app icon, bundled Barlow fonts
scripts/                 bundle.sh, publish-site.sh, make-icon.*
site/                    website published to gh-pages
assets/                  README/app icons
```

## 3. Startup and the host

### Boot sequence (`AppDelegate.applicationDidFinishLaunching`)

1. Register bundled fonts; if the app was opened from a download outside
   `/Applications`, `Relocation` offers to move it there and relaunch — macOS
   grants stick only for a non-translocated, non-quarantined app.
2. Create the visual host objects: `FairyPanel` (the window), `Follower` (moves
   it), `DropRouter` (acts on double-clicks), all backed by one `FairyState`.
3. Install the menu-bar status item and a `CapabilityRegistry`.
4. Waiting for Accessibility: no monitor is started until permission is granted.
   A one-second timer polls for it; the welcome guide owns the permission
   buttons so macOS raises its dialogs one at a time.
5. `startWatching()`: start `CursorMonitor`, activate every enabled capability,
   and flip on web accessibility for Chromium/Electron apps already running
   (plus a launch observer for new ones).
6. Show the welcome guide if permissions are missing or it has not been seen.

`applicationWillTerminate` mirrors this: stop all capabilities, then the cursor
monitor and follower.

### `AppDelegate` is the host

`AppDelegate` conforms to `FairyHost` in an extension at the bottom of
`AppDelegate.swift`. It is the single owner of shared state:

- **The pile** — `carry`, `carry(recording:)`, `keepForRestore`, `carried`,
  `delivered` all forward to `FairyState`.
- **The screen** — capabilities declare *owners* (their manifest id, plus
  `id + ".ink"` for recording ink):
  - `setCaptureUIVisible(_:owner:)`: a set of owners; when non-empty the fairy
    fades out and the shake detector is reset (aiming a ⌘⇧4 crosshair must not
    throw screenshots away).
  - `setExclusive(_:owner:)`: a set of owners; while held, gestures belonging to
    other capabilities stand down (recording keeps `⌥` for zoom, so notes must
    not summon).
  - `setDropZone(_:owner:)`: per-owner hit tests; a note window takes
    double-clicks over itself.
  - `isScreenBusy` is true when either set is non-empty; `NoteSummoner` reads it.
- **Files** — `capturesFolder`, from `AppSettings`.

When the registry deactivates a capability it calls `release(owner:)`, which
clears all three owner-scoped states for that id. That is what makes switching a
capability off leave the system as it was found.

### Capability lifecycle (`CapabilityRegistry.swift`)

`Capability` (`@MainActor`) requires a stable `manifest` (`id`, `name`,
`summary`, `version`, `permissions`, `shortcuts`), a zero-argument `init`,
`activate(host:)`, `deactivate()`, and optionally `menuItems()` /
`settingsView()`.

The registry creates every built-in capability once at startup. Capabilities are
**on unless explicitly disabled**: disabled ids live in UserDefaults under
`capabilities.disabled`, so a newly compiled capability arrives enabled.

- `start(host:)` activates enabled capabilities once Accessibility is granted.
- `setEnabled(_:_:)` persists the switch, asks for any newly needed permission,
  and activates/deactivates immediately.
- `stopAll()` deactivates on quit.
- `neededPermissions` is the union of enabled manifests' permissions plus
  **Accessibility for the host itself**. Both the menu and Settings show only
  permissions that are needed and not yet granted.
- `onDeactivated` is the hook back to the host's `release(owner:)`.

## 4. The carried pile (the fairy itself)

Three layers implement one idea:

| Layer | Type | Responsibility |
|---|---|---|
| Pure value | `HeldPile<Card>` (`sources/core`) | Which cards are held, which are animating out, and a bounded memory of what recently left. All operations name cards by id, so a capture arriving during an animation can never be swept away with the departing card. |
| Domain card | `HeldScreenshot` (`sources/kit`) | Image + display scale + capture time + tilt + `kept` flag; for recordings, a movie URL and duration with the image as poster frame. Produces DPI-correct PNG/TIFF data. |
| Observable host state | `FairyState` (`sources/app`) | `@Published` pile, hint text, rejection wobble tick, `hiddenForCapture`; drives leave animations and schedules pruning of released cards (3 batches / 8 cards / 15 minute TTL). |

`FairyState.hold` pushes a card; `dissolve` (shake) and `discardAll` remember the
released batch for "Restore Last Screenshot"; `deliver(ids:)` lets go only of the
ids that were actually used, top first, with a staggered drop animation; `stash`
keeps an untrusted capture only in restore memory.

The visible layer is `FairyPanel` → `FairyView`:

- `FairyPanel` is a transparent, click-through, always-on-top `NSPanel` at
  `.statusBar` level, present on all spaces, excluded from captures and from AX
  hit-testing.
- `Follower` springs the panel toward the cursor at 120 Hz, flipping to the
  other side near screen edges, and re-asserts visibility after "Hide Others",
  display changes or Space switches.
- `FairyView` draws up to four tilted glass cards, the transient hint, a movie
  badge for recordings, dissolve/drop animations and a "no" wobble on rejection.
  Nothing is drawn when the pile is empty.

## 5. Input and gesture pipeline

All user input arrives through `CursorMonitor` (ausm), whose tap runs on the main
run loop. `AppDelegate.startCursorMonitor()` sets `moveThrottle = 0` (every move
feeds the shake detector) and enriches events with `DOUBLE_CLICK`.

```
CursorMonitor event
  │
  ├─ MOVE ─────► ShakeGate.move ──► .discardTop / .discardAll / .none
  │                                   └─► FairyState.dissolve / discardAll
  │              └─► scheduleHoverHint (after 0.22 s at rest)
  │                     └─► DropSpotInfo.resolve on fairy.hover.ax queue
  │                            └─► hover hint in FairyView
  ├─ CLICK ─────► PasteTarget.rememberClipboard()  (before terminal copy-on-select)
  └─ DOUBLE_CLICK ─► own drop zone? ─► yes: leave it to the note
                          └─ no ─► DropRouter.handleDoubleClick
```

**Shake detection** is layered in `ShakeDetector.swift`:

- `ShakeDetector` requires fast, long reversals along one line (≥ 4 reversals
  in 1 s, ≥ 30 pt swing, ≥ 220 pt/s, ~145° turn), rejects pauses, warps and
  circling, and has a cooldown.
- `ShakeGesture` adds two stages: one shake discards the top card; shaking on
  within 1.6 s discards the rest.
- `ShakeGate` only feeds the gesture while something is held **and** the system
  screenshot UI is not up, resetting on capture and on UI show/hide.

**Hover resolution** is deliberately serialized: one AX lookup at a time on a
background queue, a generation counter discards stale answers, a new resting
point supersedes an in-flight one, and no lookups happen while a paste is in
flight (`DropRouter.busy`) because AX calls to a busy target can stall its ⌘V.

**Double-click routing** starts in `DropRouter`: it gathers facts from the
cursor event (bundle id, role, editable flag, Finder spot) and asks the pure
`DropPolicy.decide` for an action:

| Action | When | Handler |
|---|---|---|
| `.ignore` | nothing held, capture UI up, busy, triple-click, own window | — |
| `.saveToFinder` | double-click on Finder/desktop background | `FinderTarget.folder(for:)` + `save` (PNG or movie copy) |
| `.paste` | editable element under cursor, or a silent terminal | `PasteTarget.paste` |
| `.checkFocusAfterMouseUp` | nothing recognisable yet | poll for mouse-up, then re-resolve focus/canvas |

## 6. Delivery: getting a capture into another app

This is the most intricate subsystem because a "paste" is a negotiation with an
uncooperative target. Pure rules live in `FairyCore.PastePolicy`; the live state
machine is `PasteTarget.PasteJob` in `sources/app`.

### Classifying the target (`AXNode.swift`)

`AXNode` wraps a live `AXUIElement`, conforming to `FairyCore.AccessibilityNode`
with lazily cached attributes and a 250 ms messaging timeout. `DropSpotInfo.resolve`
hit-tests a point off the main thread and classifies it as:

- **Finder** background vs. item vs. chrome (`FinderDropPolicy`),
- **web terminal** (xterm.js DOM classes inside a web area),
- **editable field** (native roles, Chromium's `AXEditableAncestor`, or a
  settable text value; `EditableResolver` also finds an input hidden under a
  placeholder label, bounded by a node budget),
- **canvas** (slide/whiteboard/design surface per `CanvasPolicy` bundle ids,
  hosts and AX roles),
- **document** (Google Docs draws its page, so paste like a field but first
  collapse the word the double-click selected).

`WebAccessibility` in `FairyKit` flips `AXManualAccessibility` /
`AXEnhancedUserInterface` for Chromium-like apps once per process, so their web
inputs become visible to AX well before the first double-click.

### The paste state machine (`PasteTarget.swift`)

`PasteJob` runs on the main thread through these stages:

1. Build a payload: PNG+TIFF for images, a file URL for recordings; terminals
   instead get a shell-quoted path to a file saved in `~/Pictures/Fairy Cursor`.
2. Snapshot the user's clipboard, remembered from the *first mouse-down* so a
   terminal's copy-on-select is not mistaken for the user's copy.
3. Wait for mouse-up (terminals additionally wait for the clipboard to go quiet),
   bring the target forward if needed, collapse the selection (`→`), optionally
   dismiss a whiteboard's freshly opened text box (`esc`).
4. Write the pasteboard as a **`PromisedPasteboardItem`**: data is supplied lazily
   so the number and timing of reads reveals whether ⌘V actually reached a
   handler. Transient clipboard-manager markers discourage managers from
   recording the screenshot as the user's clipboard.
5. Press ⌘V via `Keys.press`, preferring the session event stream so the
   frontmost app receives it exactly like real typing; `.process(pid)` is only a
   fallback.
6. Decide the outcome with `PastePolicy.OutcomeRules` from pasteboard reads and,
   for single-line fields, an `AcceptanceProbe` AX fingerprint before/after.
7. Restore the user's clipboard only once reads go quiet (with min/max delays and
   a much longer hold when nobody read anything — a busy Chromium app may serve
   ⌘V late). If a late read arrives, `lateAccepted` still credits the delivery.

`DropRouter.deliverPaste` then marks the delivered ids in `FairyState` and pastes
the rest of the pile after a short delay, skipping cards that were shaken away
meanwhile. A rejected paste keeps the screenshot held and wobbles with an
explanation.

The clipboard is guarded throughout: a foreign write before the ⌘V is served is
undone (up to three times); a write just after a terminal paste is treated as the
click's selection noise; a genuine later user copy is left alone.

## 7. Capabilities

### Screenshots (`fairy.screenshots`)

- Starts `ScreenshotMonitor` with `hotkeyOnly = true` and `writeTempFile = false`;
  callbacks are hopped to the main queue with `DispatchQueue.main.async` (not a
  Task) so `started → capture → ended` can never be reordered.
- On session start: `setCaptureUIVisible(true, owner: id)` hides the fairy.
  On capture: either `keepForRestore` (stale session) or `carry` to the pile,
  saving first if "keep every screenshot" is on. On session end: unhide and
  purge macOS's own copy a moment later.
- `SystemScreenshotTakeover` redirects `com.apple.screencapture`'s `location`
  to a private folder and disables `show-thumbnail`, remembering the originals
  so `deactivate()` restores them exactly. `ScreenshotOverlay` watches for the
  large screenshot UI overlay so `CaptureWatchdog` can mark a session stale when
  the overlay vanished but the monitor never saw the end — otherwise the fairy
  would stay hidden for minutes and a later drag would become a phantom capture.
- `--demo [n]` (debug only) puts crops of the main display on the pile at launch.

### Notes (`fairy.notes`)

- `NoteSummoner` listens for a lone `⌥` held for 0.3 s over an empty spot
  (`NoteContext` reads AX roles; Chromium apps get web AX enabled on demand),
  shows a glass summon pill, and installs a `CGEvent` tap that swallows the
  creating click so the app underneath never sees an ⌥-click. It stands down
  whenever `FairyHost.isScreenBusy`.
- `NotesCapability` registers a drop zone over open notes. Double-clicking a
  note text view calls `attachCarriedScreenshots()`: images/videos are saved to
  `attachments/` and Markdown links inserted at the click, then
  `host.delivered(ids:)` lets go only of those cards.
- `NotesController` owns panels and the menu's "Recent Notes" section;
  `NoteStore` persists each note as a `.md` file with JSON-string front matter
  (id, created, origin) named after its first line, debounces writes by 0.4 s,
  picks up external edits when the menu opens, and migrates old JSON notes.
  Window frames/open state are separate in
  `~/Library/Application Support/Fairy Cursor/note-windows.json` so the Markdown
  files stay clean and portable.
- `MarkdownEditor` is an `NSTextView` with live dimmed-marker Markdown styling,
  list continuation, and its own key equivalents (the app has no Edit menu).

### Screen recording (`fairy.screen-recording`)

- `RecordingInput` installs a session-level `CGEvent` tap for keyDown,
  flagsChanged and scrollWheel: ⌘⇧6 toggles recording, ⌘⇧7/8 select pen or
  highlighter, ⌘Z/⌫/esc edit ink, ⌥+scroll zooms (trackpad and mouse deltas
  normalised, natural scrolling undone), and a double-tap of ⌥ resets zoom.
- `RecordingCapability` is a four-state machine (`idle → starting → recording
  → stopping`), holds `setExclusive(true, owner: id)` while recording, creates
  the output `.mov` in the captures folder, and on finish generates a poster
  frame and hands the file to `host.carry(recording:)` so it behaves like any
  other card. Switching the capability off mid-recording saves the file rather
  than losing it.
- `ScreenRecorder` (its own serial queue) uses ScreenCaptureKit + AVAssetWriter
  at 60 fps. Because SCK delivers frames only on screen changes, it keeps the
  latest frame and drives a steady 60 Hz clock that steps the pure
  `RecordingViewport` geometry each tick and crops with Core Image. The
  recorded area is exposed under an `NSLock` for the on-screen indicator.
- `RecordingFrame` shows the blue outline and status pill in a window that is
  **excluded from the capture by window ID** and by `sharingType = .none`.
  `InkOverlay` is the opposite: a click-through panel that *is* in the video;
  once a tool is picked up it takes the mouse and draws shapes produced by
  `FairyCore.Ink` / `Freehand` (a Swift port of perfect-freehand).
- `CursorScale` and `BackgroundCursor` load SkyLight functions at runtime
  (`dlopen`/`dlsym`) to enlarge the pointer during recording and let the app set
  the cursor while another app is active. The original cursor scale is saved
  before changing it and restored on launch if the app died mid-recording.

## 8. Cross-cutting mechanics

### Permissions

`FairyKit.Permissions` wraps Accessibility (`AXIsProcessTrusted`) and Screen
Recording (`CGPreflightScreenCaptureAccess`). The first "Allow…" invokes the
system dialog that registers the app in System Settings; afterwards it opens
the relevant pane directly. Hardened-runtime signing includes the Apple Events
entitlement (`resources/entitlements.plist`) needed to ask Finder for the
double-clicked folder and browsers for a note's page URL.

### Concurrency model

- `@MainActor` by default: the app delegate/host, capabilities, `FairyState`,
  `DropRouter`, `PasteJob`, event-tap callbacks and all UI.
- Background work: `fairy.hover.ax` and `fairy.drop-router.ax` queues for AX
  walks, `fairy.paste-probe` for accessibility fingerprints, `fairy.screenshot-saver`
  for PNG encoding, and `fairy.recorder` for capture/writing. Results hop back
  to the main actor with `DispatchQueue.main.async { MainActor.assumeIsolated … }`.
- Screenshot session callbacks use strictly FIFO main-queue dispatch to preserve
  ordering; other main-thread delays use `asyncAfter`.
- `AXNode` is safe to construct anywhere but each instance must be used from one
  thread. `ScreenRecorder` is `@unchecked Sendable` with all mutable state
  confined to its serial queue.

### Persistence

| Data | Location |
|---|---|
| Enabled/disabled capabilities | UserDefaults `capabilities.disabled` |
| "Keep every screenshot", notes folder, note summon switch, captures folder | UserDefaults (`screenshots.keep`, `notes.folder`, `noteSummonEnabled`, `screenshots.folder`) |
| Permission prompts already shown | UserDefaults `permissions.asked.*` |
| Original screenshot settings, original cursor scale | UserDefaults (takeover keys, `recording.originalCursorScale`) |
| Notes | Markdown files in the chosen folder (`~/Documents/Fairy Notes` by default) |
| Note window frames / open state | `~/Library/Application Support/Fairy Cursor/note-windows.json` |
| Kept screenshots and recordings | Captures folder (macOS's original screenshot folder by default) |
| Terminal-pasted screenshots | `~/Pictures/Fairy Cursor` |
| Welcome guide seen | UserDefaults `guide.seen` |

### UI layer

- **Menu:** rebuilt every time it opens (`menuNeedsUpdate`) — pile actions,
  restore, each enabled capability's items, only the permissions still needed,
  guide/settings/quit.
- **Settings:** `SettingsWindowController` hosts `SettingsView` in a borderless,
  resizable "paper card" window; capabilities contribute rows through
  `settingsView()` using shared `ToggleRow` / `FolderRow` components.
- **Guide:** `GuideWindowController` shows the welcome card until all needed
  permissions are granted and it has been seen. Its gesture illustrations are
  pure functions of time (`GuideScenes.swift`), with a static frame for Reduce
  Motion; pages are built from the enabled capability ids, so switched-off
  capabilities have no page.
- `Theme` and `KeyChip` define the shared "quiet paper" look; `LogoMark` is the
  single source for the menu-bar glyph and the app icon (`make-icon.swift`).

## 9. Testing

`swift test` runs the `FairyCoreTests` target: 165 tests in 11 files, one per
pure concern — shake detection (including false positives like circling,
staircases and pointer warps), the held pile (id-based overlap, restore order,
memory bounds), drop/canvas/finder policies, editable-text heuristics,
paste timing/clipboard/outcome rules and terminal quirks, capture watchdog,
recording viewport, and ink geometry.

The split is deliberate: the timing- and state-heavy logic is pure and testable
without AppKit, event taps or a running target app. Live system integration
(AX, pasteboard, ScreenCaptureKit, event taps) is exercised by running the app,
including `--demo` and `FAIRY_DEBUG=1` for console traces.

## 10. Build and release

- `swift build -c release` then `scripts/bundle.sh` assembles
  `build/Fairy Cursor.app` (Info.plist, icon, fonts, `PkgInfo`) and signs it.
  Local builds use a stable "Fairy Cursor Local Signing" certificate so macOS
  keeps Accessibility/Screen Recording grants across rebuilds; an ad-hoc
  signature is the fallback.
- `scripts/bundle.sh --run` rebuilds and relaunches; `--zip` makes an ad-hoc
  signed universal zip; `--release` signs with Developer ID, notarizes and
  staples. Universal builds pass `--arch arm64 --arch x86_64`.
- `scripts/publish-site.sh` publishes `site/` plus the latest release zip to
  the `gh-pages` branch, which GitHub Pages serves and `rrrima.me/fairy-cursor/`
  proxies.
- `scripts/make-icon.sh` regenerates the app icon from `LogoMark.swift`.

## 11. Adding a capability

1. Create `sources/capabilities/<name>/` with a `Capability` type (see the
   example in README.md) and give it a permanent manifest id.
2. Add its target to `Package.swift` with `FairyKit` (and optionally
   `FairyCore`) as dependencies, and add it to the `FairyCursor` target's
   dependencies. Do **not** depend on another capability.
3. List its type in `CapabilityRegistry.builtIn`.
4. In `activate(host:)` install monitors/windows and claim any shared state
   through `FairyHost` using the manifest id as owner; in `deactivate()` remove
   every monitor/tap/window and undo everything claimed through the host.
5. Expose optional UI through `menuItems()` and `settingsView()`; declare needed
   permissions and shortcuts in the manifest so Settings, the menu and the
   guide stay in sync automatically.

Capabilities are compiled into the app today; loading third-party capabilities
without a rebuild is future work.

## 12. Invariants worth preserving

- Capabilities never import each other; all sharing is through `FairyHost`, and
  every owner-scoped claim is undone on deactivation.
- Deactivation must leave the Mac as it found it: shortcuts released, system
  screenshot settings restored, cursor scale restored, in-progress recordings
  saved.
- Cursor movement associated with the system screenshot UI must never be
  treated as a shake.
- Nothing the app owns appears in a screenshot or recording (panels excluded by
  window ID / `sharingType`), and the fairy is never the AX element under the
  cursor.
- A delivery only removes the ids it actually delivered; new captures and
  animations must be unaffected.
- No accessibility query runs while a paste is in flight, and the user's
  clipboard is restored exactly once, never over a genuine later copy.
- Permission prompts, guide pages and menu items are derived from enabled
  capabilities, not hard-coded per build.

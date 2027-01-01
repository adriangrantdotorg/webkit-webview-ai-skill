---
name: webkit-webview-ai-skill
description: "Hard-won WebKit/WKWebView behaviors for Mac apps whose UI is a web page inside a WKWebView (Tauri apps, Swift wrappers around a web page, any Solid/React/TS UI shipped in a Mac bundle). Trigger whenever (1) something works in Chrome or the browser mock but not in the installed app — a click that 'does nothing' (including one that works only on the SECOND try, right after switching back to the app — Tauri swallows the first mouse by default), a shortcut that goes dead after using a text field, a popover that won't close, a pane that freezes while the rest of the app works, a right-click → Copy Link (or link drag) that pastes a custom-scheme/sink URL instead of the real one; (2) you need to VERIFY WebKit-only behavior without showing a window or triggering a TCC prompt (the offscreen WKWebView probe pattern); (3) you're designing a web UI that will run in WKWebView and want to avoid the traps up front (focus, native date inputs, iframes, drag-drop, resource errors); (4) the caret jumps to another line WHILE TYPING or appears and jumps around WHILE SCROLLING, or you are adding the macOS spelling panel / Check Document Now / grammar checking / right-click spelling suggestions to a WKWebView editor; or (5) a setting flipped in Settings \"does nothing\" in a window or surface that was ALREADY open, kept mounted, or pre-warmed (per-window stores, and SolidJS reads that are not tracked); or (6) a popup's own ↑/↓ / Enter handling \"does nothing\" while the list behind it moves instead. Also (7) an `evaluateJavaScript` / eval-hook probe returns nothing, a stale value or 'unsupported type', (8) a one-shot celebration or reveal replays after a redraw or when you come back to the screen, (9) an inline rename / contenteditable field commits immediately or 'presses Enter for me' due to synthetic WebKit blurs on menu dismissals or focus shifts, (10) a flex sidebar auto-fitting its width from child `.label` bounds grows by +7px on every autosave redraw while typing, (11) unhiding a modal list (Command Palette / Quick Switcher) under a stationary cursor fires synthetic `mouseenter` and steals selection from row 0, (13) text copied from a WKWebView app pastes elsewhere without its links, marks or a space, or (12) a key chord sent from native code into a page lands in the wrong tab or fires the app menu, or one web view must render dark while another renders light. A browser mock runs Chromium and lies about every item here."
---

# WebKit / WKWebView gotchas for web UIs inside Mac apps

Many Mac apps ship a web UI inside a WKWebView (Tauri apps, Swift wrappers).
It is easy to verify them in a Chromium browser pane or a browser mock, but the installed
app runs WebKit. Every item below is a place where those two disagree. Each carries its trigger, the near-miss to rule out, and the fix.

## 1. Buttons never take focus on click — a focused input keeps the keyboard

**Trigger:** a single-key shortcut (`#`, `e`, `j`) "does nothing" in the installed app
after the user touched a search/text field, then clicked a row, a pill, a toolbar
button. Chromium moves focus to the clicked button; WebKit does NOT — the input stays
`document.activeElement`, so the key types into it (or the keymap's "typing" guard
rightly swallows it). **Discrimination:** if the character APPEARS in the field, it's
this; if nothing appears anywhere and the menu bar is also dead, it's a hang (see section 5).
When you can't tell, assume this — it's free to fix and always correct.
**Action:** every list-side control the user clicks after using a text field must
release that field's focus explicitly (`if (activeElement is the search input) blur()`);
a "clear" ✕ on the field blurs after clearing, exactly like Esc. Use
`onMouseDown={e => e.preventDefault()}` on such buttons only when you WANT focus to
stay (a completion list that would close on blur) — and then blur on click yourself.

## 2. `<input type="datetime-local">`'s calendar popover stays open while the field has focus

**Trigger:** the user picks a day in the native calendar and the popover keeps
covering the UI while they edit the hour. WebKit exposes no API to dismiss it; only
losing focus closes it. **Action:** two inputs, `type=date` + `type=time`, never one
combined field. On the date field's `change`, if no keystroke landed in it in the last
~400 ms it was a calendar click → `timeInput.focus()` (closes the popover, hour ready
to type); typed segments keep focus put. The Chromium mock closes the popover itself,
so it cannot show the bug — verify in the installed app.

## 3. Hit-testing over an icon returns the `<path>`, and its `className` is an object

**Trigger:** `document.elementFromPoint(x, y)` at a button's center "returns nothing" /
prints `(none)`. The hit is the SVG `<path>` inside the button and `className` on SVG
elements is an `SVGAnimatedString`, so `h.className || ''` is an object or empty.
**Action:** walk `parentElement` (or `closest('button')`) and print `tagName#id.class`
per level; test `typeof className === 'string'` before using it. Don't conclude the
click can't reach the button from that one read.

## 4. Verifying WebKit behavior headlessly — the offscreen WKWebView probe

**Trigger:** you need proof under real WebKit and the browser mock can't give it.
**Action:** a Swift script, compiled and run under a memory limit (never a bare
`swift x.swift`, see "A probe that runs away" below), that copies the BUILT
frontend (`dist/`, root-relative asset paths rewritten to relative), loads it in a
`WKWebView` inside an `NSWindow` that is never ordered front, with
`NSApplication.shared.setActivationPolicy(.prohibited)` — no Dock icon, no focus, no
TCC. Drive it with `evaluateJavaScript`; poll for readiness (a global your app sets when ready, or a DOM
marker). Facts about that environment:
- **Native KEY events work** through `win.sendEvent(NSEvent.keyEvent(…))` — use
  it to prove keymap routing.
- **Cheapest real-key path in a LIVE app:** give the app a
  `<scheme>://key?code=<keycode>[&chars=<c>][&out=<path>]` URL command that builds
  `NSEvent.keyEvent(with: .keyDown/.keyUp, … windowNumber: win.windowNumber, keyCode:)`
  and calls `win.sendEvent` on the frontmost window — WebKit's own routing included, no
  probe script, no activation (53 = Escape, chars default `\u{1B}`). One call is enough to
  prove, for example, a find panel's Escape path. Caveat from section 20: a synthetic key never raises the
  autocorrect bubble, so it cannot reproduce that specific swallow — read the screenshot.
- **Native MOUSE clicks DO land — but only when handed to the web view itself.**
  `NSWindow.sendEvent(NSEvent.mouseEvent(…))` routes nothing in a never-shown window
  (measured), and a probe that silently falls back to dispatching the DOM
  sequence (`pointerdown → … → click` on `elementFromPoint`) can "verify" a button that
  stays dead for the user — a DOM dispatch cannot fail the way a real click can. Call the view's NSResponder methods directly instead:
  `web.mouseDown(with: down); web.mouseUp(with: up)` with `NSEvent.mouseEvent`s whose
  location is in the window's bottom-left frame (`y = H - pageY`) — WebKit then runs
  its own hit-testing and the full mousedown → mouseup → click sequence in the web
  process. **Every clicking probe carries a CONTROL click** on something whose state is
  visible (a list row's selected index) and prints whether it landed; a pass whose
  control says "native clicks DO NOT land" is not a pass — never let the probe fall
  back to DOM dispatch quietly.
- **A JavaScript evaluation that never returns is the hang detector**: schedule a
  timer after the action; if the callback hasn't fired in ~5 s, print `HANG` and exit 3.
- Four probe shapes cover most needs: focus (iframe focus + native keys + ⌘C to
  pasteboard); click (hit-test report, control click + native click via the view, hang
  check); scroll (SCROLL geometry sampled every 100 ms for 3 s while iframes grow — the
  shape for any scroll-position feature, see section 8); and NATIVE CONTEXT MENU
  (`rightMouseDown:` handed to the view, the menu observed through
  `NSMenuDidBeginTracking`, an item's action sent programmatically, the menu cancelled
  from a delayed block, the pasteboard polled — and the user's clipboard saved/restored
  around the run, see section 18). In all of them, keep the "no window shown" invariant.
- **The hidden Chromium browser pane runs NO rendering steps, so it cannot show scroll
  behavior at all:** a programmatic `scrollTop` write fires no `scroll`
  event, ResizeObserver never fires, and a transient layout (an iframe collapsed to
  0 px for a measure) never clamps the scroller — a scroll-position feature passed
  every pane check and failed in the installed app. Trigger: the change touches
  scrollTop, scroll events, sticky positioning, or iframe heights → prove it with the
  probe, never the pane.
- **DOM-only checks need no window at all:** a bare `WKWebView(frame:)` never put
  in a window, `loadFileURL`, then `callAsyncJavaScript("return await (async () => {…})()", arguments: [:], in: nil,
  in: .page)` runs the whole check script and returns one string; layout, `getBoundingClientRect`,
  `elementFromPoint` and `getComputedStyle` all work. JavaScript inside a Swift `"""` string loses one level of
  backslashes: a regex `\d` is a Swift compile error ("invalid escape sequence"), so write `\\d`, and `'\\n'` for
  a newline.
- **A probe that runs away takes the whole Mac.** *Trigger:* you run a Swift probe, above all a
  scratch copy changed by find-and-replace, or several at once. *Discrimination:* an `async` function that calls itself
  never overflows the stack, it fills the heap: 700 MB in 0.08 s, 63 GB in 40 s, and the script only looks like a
  "timed out" run. `taskpolicy -m <MB> swift x.swift` does NOT help (the interpreter starts a second process the limit
  never reaches); on a compiled program it does. *Action:* `swiftc -o bin x.swift && taskpolicy -m 1000 ./bin` (a normal
  probe peaks near 75 MB), two at a time; after a scripted edit look at the changed line; a run that timed out is read
  before it is run again.
- **Probes side by side need their own saved state:** pages loaded from `file://` share one localStorage, so one probe's
  leftovers fail another. `cfg.websiteDataStore = .nonPersistent()`; it still survives a reload in the same web view.
- **A snapshot that misses an open panel** caught its entrance animation at frame 0 (off-screen, it never advances):
  inject `*{animation:none!important;transition:none!important}` before `takeSnapshot`.
- **A real trackpad glide can be replayed:** a `CGEvent(scrollWheelEvent2Source:…units: .pixel…)` with
  `.scrollWheelEventIsContinuous`, a scroll phase (1, 2, 4), then a momentum phase (1, 2, 3), handed to
  `web.scrollWheel(with: NSEvent(cgEvent:)!)`. Wheel events over a scriptless email iframe DO reach the page (target =
  the `<iframe>`, not cancelable); key and pointer events don't.
**Discrimination:** a probe running on the browser MOCK proves the frontend's own
behavior under WebKit, not the Tauri IPC or real data. A symptom that survives the
probe is in the app shell or the backend.

## 5. A Solid resource in error state THROWS on read — one failed fetch can freeze a pane

**Trigger:** part of the UI stops updating for the rest of the session while the rest
keeps working (a reading pane stuck on the previous item while list clicks change the
highlight). **Discrimination:** not a selection/cursor bug if the LIST still reacts —
look for a thrown read in that pane's render. **Action:** resource fetchers catch and
report (for example with an error toast) and return a value, never
rethrow; wrap the pane's content in `<ErrorBoundary fallback={(err, reset) => …}>` that
shows the error TEXT and a Try Again; make formatters (Intl-based dates, etc.) fall
back instead of throwing. Silence is the failure — the boundary turns the next
occurrence into a one-line report from the user.

## 6. Other WebKit and Tauri traps to check

- HTML5 drag-and-drop is dead under Tauri's native drag layer; use pointer events.
- Parent-attached listeners never fire inside a scriptless sandboxed iframe; links
  must work via DEFAULT actions (a custom protocol), and the frame eats the keyboard —
  a focus guard reclaims it.
- Tauri's injected drag-region script `stopImmediatePropagation()`s document
  `mousedown` on `data-tauri-drag-region` elements — popover click-away must listen for
  capture-phase `pointerdown` on `window`, not document `mousedown`.
- `pointer-events: none` layers, `z-index` stacking, and `:hover` all behave the same
  as Chromium — when a click "does nothing", check section 1 (focus) and section 5 (a dead render)
  before stacking.

## 7. The click that REACTIVATES the app is swallowed by AppKit — Tauri's `acceptFirstMouse` is off

**Trigger:** "clicking X does nothing" where the screenshot shows the app FRONTMOST and
X is a control you click ONCE right after coming back from another app (a search ✕, a
toolbar verb, a menu chip); often reported repeatedly because a previous "fix" targeted
the page. Check in one grep: `acceptFirstMouse` in `tauri.conf.json` windows and
`.accept_first_mouse(` on every `WebviewWindowBuilder` — Tauri's default is `false`
(`tauri-utils` `WindowConfig`, verified on 2.11), so the first click on an
inactive window only activates it and the webview never sees it.
**Discrimination:** controls clicked repeatedly (list rows) never show it, because the
first press is absorbed and the second lands; a probe with real WebKit clicks (section 4)
passes, because the probe's window is the key window. The tell: the app being
frontmost in the report IS the swallowed click's effect, and a second click works. When
the probe passes and the user still fails, suspect this before the page. **Action:**
`"acceptFirstMouse": true` on every window in tauri.conf.json and
`.accept_first_mouse(true)` on every builder; state the tradeoff (a reactivating click
can fire a destructive control — make sure those verbs are undoable). Swift wrappers:
override `acceptsFirstMouse(for:)` → `true` on the WKWebView subclass if the same
symptom appears.

## 8. An iframe collapsed to 0 px for a measure CLAMPS the parent scroller — and the clamp's scroll event looks like the user

**Trigger:** a "keep this element in view while content grows" feature (a pin to the
newest message, a chat-style stick-to-bottom) that holds in the browser mock and lets go
in the installed app, leaving the view one frame's height too high. **Cause:** the
frame's own measure sets `iframe.style.height = "0px"` and reads the child document's
`scrollHeight`; WebKit's `Document::updateLayout` lays out the OWNER document first, so
the parent scroller's content shrinks for that layout, its offset is clamped, and a
`scroll` event nobody wrote is queued — a "not our write → the user scrolled" rule
then releases. **Discrimination:** the mock never shows it (section 4's last bullet); in the
app the drift equals the collapsed frame's height and lands right after a re-measure.
**Action:** hold the frame's wrapper at `min-height: <current>` across the collapsed
read so the parent only ever sees the final height (this also stops a reader below
the frame jumping on late re-measures); read user intent from INPUT (wheel, a press in
the pane, scroll keys on `window`, touch, the app's own navigation verbs), never from
geometry; if a scroll-event fallback stays, treat "scrollHeight changed AND scrollTop
is on the bottom clamp" as content, everything else as the user. Verify with the
sampling probe (section 4), keyed on account+item id so a refetch never re-pins.

**The same clamp, second door: a SHORTER item replaces a longer one.** *Trigger:* a "stay on the newest" view that lands right for one item and near the top for the
next, by turns. *Discrimination:* it depends on the item shown BEFORE, so opening one item alone always passes; replay
pairs, back and forth. *Cause:* the new page is already clamped to where the pin wants it, so
the pin writes nothing and notes nothing; the clamp's `scroll` event then arrives and reads as the reader. WebKit also
answers the OLD `scrollTop` until it next draws, so compare `min(scrollTop, scrollHeight - clientHeight)`. *Action:*
(1) note the expected position on every pass, written or not; (2) while `scrollHeight` changed in the last ~400 ms, a
scroll with no wheel, press or key is the layout's; put the item back; (3) when the reader does take over during
loading, catch up on pending growth first, then hold what they look at in place as content above it grows (count only
their own scrollTop change), or a brush of the trackpad loses the item. A press holds the pressed item, so
an unfolding part still opens downward.

## 9. Plain-`http://` images are MIXED CONTENT in the app's secure origin — the broken glyph is WebKit, not the setting

**Trigger:** "Load remote images is on but I still see broken images" where the broken
ones are `http://` (`t1.gstatic.com` logos in a Google alert) while `https://` siblings
in the same mail render; `curl -I` answers 200 for both. **Cause:** the webview's
custom scheme (`tauri://`, any registered-as-secure scheme) is a secure context, so
WebKit blocks `http:` subresources as mixed content regardless of `img-src` allowing
`http:` — the scheme is permitted, the load is refused. **Action:** upgrade
`http://` → `https://` on the src you activate (the hosts that matter serve https) and
add `upgrade-insecure-requests` to the CSP as the backstop (`srcdoc` frames inherit
it). Don't "fix" it by widening `img-src`. Verify the shipped CSP with `strings` on the
installed binary — Tauri injects it into the embedded HTML, not `dist/`.

## 10. TipTap 3 emits `update` for PROGRAMMATIC writes, and StarterKit's TrailingNode edits the document on focus

**Trigger:** a composer marks itself edited (prompts "save as draft", autosaves a
draft) for a message the user never typed into; or "dirty" flips true right after
open. **Cause:** in TipTap 3 `setContent(content, { emitUpdate = true })` — the
opposite of v2's default — so every store-side content write arrives through
`onUpdate` like typing; and StarterKit 3 ships TrailingNode, which appends an empty
paragraph to a loaded body the moment it gets focus, through the same event.
**Discrimination:** the debug log shows an update whose HTML differs from the stored
body only past its first N chars, with no keystroke; `npm ls @tiptap/core` says 3.x
(the worktree's `node_modules` may be empty — look in the main checkout's).
**Action:** every programmatic `setContent` passes `{ emitUpdate: false }` and mirrors
the body by hand; `onUpdate({ editor, transaction })` forwards
`transaction.docChanged` — the DISPATCHED transaction's own flag, which is false for
appended (extension) changes — and only that marks a user edit; gate any "did they
edit?" prompt on that flag, not on a `dirty` that the autosave clears. Probing the
store from the page via a dynamic `import('/src/…')` HANGS the pane — instrument with
a temporary `console.debug` instead.

## 11. Tauri's opener plugin shells out to `/usr/bin/open` — a browser router sees the CLI as the sender, never your app

**Trigger:** "the app isn't honoring the browser I picked in my browser router",
"my per-app browser rule doesn't fire for this app", or links from a Tauri app landing
in the router's DEFAULT browser while the same rule works for other apps. Check in one
grep: `plugin-opener` / `tauri_plugin_opener::open_url` / `app.opener().open_url` in
the tree — and confirm the router IS the https handler (`plutil -p
~/Library/Preferences/com.apple.LaunchServices/com.apple.launchservices.secure.plist |
grep -B3 'LSHandlerURLScheme" => "https"'`). The mechanism is in the crate source, not
a guess: `tauri-plugin-opener` → the Rust `open` crate → `Command::new("/usr/bin/open")`
(`open-5.x/src/macos.rs`), so the Apple Event the router receives names the short-lived
`open` process as its sender and a rule keyed on the app's bundle path can never match.
**Discrimination:** Swift wrappers calling `NSWorkspace.shared.open` and Electron's
`shell.openExternal` (NSWorkspace underneath) are attributed correctly — only the
`/usr/bin/open` path loses the sender. And the router's HISTORY table is only evidence
if it was recording: history is often turned off in the router's settings, and rows may be old or
synced from another Mac (check their host and dates before citing a count).
**Action:** open web links from the app's OWN process via `objc2-app-kit`
`NSWorkspace::sharedWorkspace().openURL(&NSURL)` (sender = the app; a router rule
matches by bundle PATH, so only the `/Applications` install matches, never a worktree
bundle), and give the user a Settings "Open Links With" select built from
`URLsForApplicationsToOpenURL(https://example.com/)` (every https handler; `NSBundle`
id + `NSFileManager.displayNameAtPath` name) that opens via
`openURLs_withApplicationAtURL_configuration_completionHandler` when set — `mailto:`
always to the system handler. Keep the opener plugin only for `open_path` (files) and
`reveal_item_in_dir`. Mirror the choice into app state at boot + on change so a
protocol handler (which must never take the DB mutex) can read it. Related: Tauri apps
are not AppleScriptable (no `NSAppleScriptEnabled`/sdef); the cheap scripting surface
is a URL scheme via `tauri-plugin-deep-link`, one-way.

## 12. `position: fixed` under a TRANSFORMED ancestor is positioned against the ancestor — an overlay born inside an animated card is never seen

**Trigger:** a fixed-position popover/bubble/toolbar "doesn't appear" although its state
says it's rendered (`document.querySelector` finds it, its inline `left/top` look right,
the control that raises it is lit), and it lives inside a container that animates in —
Settings cards, panels, dialogs with `animation: … both`. Check in one call:
`getComputedStyle(el.closest('[class*=card],[class*=panel]')).transform !== "none"`
(for example, a Settings card keeps `transform: translateY(0)` after
its entrance animation because of `animation-fill-mode: both` — an identity transform still
creates the containing block). A link bubble that computes viewport coordinates is then
placed relative to the card, and can sit clipped outside its scroll area.
**Discrimination:** a popover that appears but at the WRONG spot is the same class; one
that appears in the right spot but under something else is z-index, not this. And a
probe's DOM numbers are NOT proof of visibility — `document.elementFromPoint(x+10,
y+10)` at the overlay's rect must return the overlay, and a screenshot must show it.
**Action:** render every fixed overlay through a `Portal` at the document root
(Solid `solid-js/web` `Portal`; React `createPortal`) so window coordinates mean the
window; keep the overlay's z-index above the host panel's (for example, Settings at 600
and the bubble at 700). Do not "fix" it by removing the card animation's fill
mode — other cards depend on it.

## 13. A link inside a `contenteditable` NAVIGATES the WebView — and Tauri hands that navigation to the SYSTEM browser

**Trigger:** "links in the editor open in the wrong browser" / "…ignore the browser I
chose in Settings" for links clicked inside a TipTap/ProseMirror/contenteditable
surface, while links elsewhere in the app honor the setting. Mechanism: WebKit follows
an `<a href>` click inside editable content (TipTap's `link.openOnClick: false` only
stops TipTap's own handler), the WebView attempts a top-level navigation to an external
URL, and Tauri's navigation handler opens it via `/usr/bin/open` → the system default
browser — the same sender-less path as #11, bypassing any in-app "Open Links With"
choice and any router rule keyed on the app.
**Discrimination:** a link that opens NOTHING is CSP or the #11 opener plugin; a link
that opens the wrong browser from an editor is this.
**Action:** the editor host swallows link clicks — `onClick`: `closest("a[href]")` →
`preventDefault()`; ⌘-click opens through the app's own path (`openExternal` →
`links::open_url`, #11) — and gives the user a deliberate way to open/copy/edit/remove
the link (a bubble under the link the cursor sits in).

## 14. An entry animation with `fill-mode: both` HOLDS its end frame — and beats every later `opacity` rule

**Trigger:** a "dim the non-matches" / "fade the disabled ones" rule (`.filtering .tile:not(.hit)
{ opacity: .16 }`) that never takes effect on elements that also carry a load-in animation
(`animation: enter .45s ease-out both` with `from { opacity: 0 } to { opacity: 1 }`);
`getComputedStyle(el).opacity` reads `1` (or `0` mid-animation) while the class is present.
Mechanism: animated values sit above author styles in the cascade, and `both` / `forwards`
keeps applying the last keyframe forever — the `to { opacity: 1 }` wins over any later rule
that isn't `!important`. Same in Chromium; it is the spec, not a WebKit bug — listed here
because it is easy to inherit from a mockup that never
actually dimmed anything.
**Discrimination:** a dim that works after a reload but not right away is the animation still
running (read again after its duration); one that never works is the held fill. A probe that
reads styles right after a class flip also sees TRANSITION start values — see #15.
**Action:** `animation-fill-mode: backwards` (the `from` frame applies before the delay, nothing
is held after) and set the resting look with ordinary rules; animate only properties the
resting rules never touch (a breathing `box-shadow` on lit tiles is fine). Verify:
`getComputedStyle(nonHit).opacity === "0.16"` a second after the class lands.

## 15. `getComputedStyle` right after a class change returns the TRANSITION's start value

**Trigger:** a headless probe (#4, or an `eval` command into the app's page) adds a class /
injects a `.__hover` style to simulate hover, reads `backgroundColor` / `transform` /
`borderColor` in the same tick, and gets the RESTING values — the new rule looks ignored.
Mechanism: the element has `transition: background .22s, transform .22s …`; computed style
during a transition is the interpolated value, and at t=0 that is the old value.
**Discrimination:** if a property WITHOUT a transition (say `outline`) changes while the
transitioned ones don't, it is this; if none change, the selector or the custom property
(`rgba(var(--hue-rgb), .2)` with `--hue-rgb` unset → the whole declaration invalid) is wrong.
**Action:** the injected probe style carries `transition: none !important` for the element and
its children, or the probe waits past the longest transition before reading. For a screenshot
of the hover state, add the class, wait `max(transition, 250 ms)`, then snapshot; remove the
class and the style afterwards so the live page is untouched.

## 16. `Cross-Origin-Resource-Policy: same-origin` kills a cross-origin `<img>` — fetch remote images from the APP PROCESS, never the webview

**Trigger:** "remote images are enabled but not showing" where the image is `https://`, `curl -I <url>` answers 200 `image/png`, and the CSP `img-src` already allows `https:` — so section 9 (mixed content) is ruled out. Run
`curl -sI <url> | grep -i cross-origin-resource-policy`: `same-origin` (claude.ai sends it on every asset, so its sign-in mail draws a "?" box in an email client's webview) means WebKit refuses the no-cors `<img>` load from any other origin, silently, `complete=true` with `naturalWidth=0`. A Referer-keyed hotlink rule (403 only with a foreign Referer) is the sibling case with the same fix.
**Discrimination:** section 9 is `http://` only and shows as a broken glyph the same way — check the scheme first. A CORS error in the console is NOT this (CORP blocks silently, no console line in WebKit). A `curl` 200 proves the SERVER serves it, never that the webview may load it — prove the block with the offscreen probe (section 4): `loadHTMLString` a page with the suspect `<img>` and a known-good control (`https://www.google.com/s2/favicons?domain=apple.com&sz=64`) side by side, read both `naturalWidth`s after 6 s; suspect 0 + control 64 = CORP/hotlink, both 0 = network/machine.
**Action:** don't touch the sanitizer or widen the CSP — register a custom scheme (`app-img://localhost/?u=<encodeURIComponent(url)>`, Tauri `register_asynchronous_uri_scheme_protocol`) whose handler fetches the URL from the app process on a worker thread (reqwest: http/https only, ~20 s timeout, size cap, a mainstream browser UA — some CDNs challenge library UAs — no cookies, no Referer), answers 200 with the upstream `content-type` + `cache-control: max-age=3600` + `access-control-allow-origin: *`, and an UNCACHED 404 on any failure so a reopen retries; add the scheme to `img-src`; point every activated `<img>` at it in the app only (the browser mock has no handler — keep the direct URL there). Gmail web, Spark and Mail.app all proxy for exactly this reason, so any email client's "load remote images" must. Keep an `#[ignore]` network unit test that fetches the exact asset that broke, and run it with `-- --ignored` before shipping.

## 17. No EVENT crosses a scriptless sandboxed iframe — but `:hover` STATE does. Read it, don't listen

**Trigger:** a feature needs to know what the pointer is on INSIDE a `sandbox="allow-same-origin"` frame with no `allow-scripts` (a hovered link's URL, a hovered image, "is the pointer over the quote?"), and the obvious move is `frameDoc.addEventListener("mouseover", …)` from the parent. That listener fires in Chromium (the browser mock goes green) and NEVER in WKWebView (section 6's click trap) — the parent also gets no `mousemove` while the pointer is over the frame, so there is no event path at all.
**Discrimination:** rendering state is not an event. The engine maintains `:hover` on the frame's elements with or without scripts, and the hover chain climbs into the OWNER `<iframe>` element in the parent document — so `frame.matches(":hover")` and `frame.contentDocument.querySelectorAll("a[href]:hover")` are plain same-origin DOM reads that work in both engines. A `title` attribute is the other event-free option (a native tooltip via default UI) but arrives after ~1 s in system styling, and a `title` on the IFRAME itself surfaces as a stray tooltip over the whole body (such as "Email content") — use `aria-label` for the frame's accessible name.
**Action:** a module-level poll (≈80 ms, started when a frame mounts, stopped when none is left) checks `frame.matches(":hover")` per frame and queries the hovered anchor only inside a hovered one; publish the target AND its box (`anchor.getBoundingClientRect()` + the frame's rect — a body scaled with a CSS transform already reports transformed rects; the frame never scrolls internally) as a signal, and draw the preview in the PARENT (portaled, `position: fixed`, `pointer-events: none` so hovering the preview still hovers the link). Place it ABOVE the target, left-aligned: the arrow cursor covers down-right of its hotspot, so a pill under the link sits under the pointer. Verify with a real pointer hover in the browser pane (`computer hover` drives `:hover`; coordinates = CSS px × screenshot-frame/`innerWidth`) and in the installed app — the mock's event path proves nothing here. A hover card is a WINDOW-wide surface: mount it once at the app root, never inside the pane that first needed it (entry 80).

## 18. The native context menu's "Copy Link" copies the REWRITTEN href — fix it at the MENU, in the app process

**Trigger:** a link inside a webview carries a rewritten href — a custom-scheme sink (`app-open://open/?u=<encoded>` so a click can leave a scriptless sandboxed frame, section 6), a proxy URL, a tracking wrapper — and the user reports that right-click → Copy Link (or a drag of the link) pasted THAT string instead of the real URL. Concrete check: `grep -rn 'setAttribute("href"' <ui>` — any rewrite that changes what an anchor's href SAYS is what WebKit's menu will copy, verbatim.
**Discrimination:** the page cannot fix this. No event crosses the sandbox (section 6/section 17), the context menu is native, and — measured — the web process writes the pasteboard AFTER the menu has closed: right after the item's action fires, `NSPasteboard.general.changeCount` is still unchanged. So a one-shot read in `didCloseMenu`/`NSMenuDidEndTracking` reads the OLD clipboard and "proves" nothing happened; a `copy` listener never fires; un-rewriting the anchors breaks the click path (the sink IS how the click escapes). Also don't hand-roll a WKWebView subclass or swizzle `willOpenMenu:` — the global `NSMenuDidBeginTrackingNotification` / `NSMenuDidEndTrackingNotification` fire for WebKit's context menu with no view involvement, and WebKit stamps every context-menu item with an `identifier` (`WKMenuItemIdentifierCopyLink`, `…OpenLink`, `…OpenLinkInNewWindow`, `…DownloadLinkedFile`, `…ShareMenu`) — the menu bar's items never match, so the check is exact. Failure asymmetry: gate the rewrite on the STRING PREFIX of your own sink scheme, never on "the clipboard changed" — then a foreign copy in the poll window is untouched by construction.
**Action:** in the app process, observe both notifications (`addObserverForName:object:queue:usingBlock:`, main thread, once at setup). Begin: the menu (`notification.object`) has an item whose `identifier` is `WKMenuItemIdentifierCopyLink` → remember `changeCount`. End: a block-based `NSTimer` polls every 16 ms for ≤ 1.5 s; on the first change, read `public.utf8-plain-text`, and only if it starts with your sink prefix decode the real URL (same decoder + allowlist as the click path: http/https/mailto), `clearContents`, write it as `public.utf8-plain-text` AND `public.url`, invalidate the timer. Rust/objc2: `block2::RcBlock::new(|note: *mut AnyObject| …)` passed as `&*block`, forget it (the center copies it). Prove it with an offscreen probe (section 4): hand a `rightMouseDown:` NSEvent straight to the WKWebView over a sink link in a `sandbox="allow-same-origin"` srcdoc frame, `NSApp.sendAction(item.action, to: item.target, from: item)` inside the begin observer, `menu.cancelTracking()` from a 50 ms `asyncAfter` (the tracking loop runs common modes, so the main queue drains), then poll; the probe must save the general pasteboard's items before and restore them on every exit — it overwrites the user's clipboard otherwise. "Open Link in New Window" in that menu is a WebKit new-window request Tauri drops without a `new_window_req_handler` — a known no-op, note it rather than chase it.

## 19. A HIDDEN app window runs no layout — eval/snapshot show stale DOM, not the bug

**Trigger:** the app's state dump says the window is not visible (`windowVisible:
false` — app hidden with ⌘H, minimized, or a background relaunch the user never surfaced) and
your headless eval returns only `cm-gap` / zero-height rects, `scrollTop` writes don't
"take", or `takeSnapshot` gives a blank page with just the title.
**Discrimination:** the DOM is REAL but frozen at the last layout the window had while
visible — it is neither evidence for nor against the rendering bug you are chasing; and
activating the app to "make it render" steals focus (never). A visible-but-behind
window (`orderBack`) DOES lay out — that's the normal background-relaunch state and it
verifies fine.
**Action:** don't debug rendering there. Build a BROWSER HARNESS of the web layer: esbuild
the real UI modules with the native bridge stubbed (for example a `web/dev/harness.ts` +
`build-harness.sh`), serve it locally, drive it in a browser, spy on
bridge messages by replacing `window.webkit.messageHandlers.<name>.postMessage`. Reproduce
and fix there, rebuild the app, then confirm with ONE eval once the window is visible
(a `--relaunch` puts it on screen behind other windows).

## 20. Escape "does nothing" in a text field — macOS autocorrect's bubble ate it

**Trigger:** the user reports Escape not closing a find/filter/search field's panel, and
their screenshot shows the little suggestion pill (`The ×`) under the field; or an
in-process key event (`window.sendEvent(NSEvent.keyEvent(… keyCode: 53 …))`) DOES reach
the page's keydown and closes the panel while a real press doesn't.
**Discrimination:** it looks like a keymap/scope bug (CodeMirror's `search-panel`
binding, a global listener swallowing the key) — the code reads fine because it is
fine. WebKit shows macOS's autocorrect bubble under any `<input>` that has not opted
out, and the first Escape DISMISSES THE BUBBLE inside WebKit; the page never sees a
keydown. Synthetic events never raise the bubble, which is why every headless check
passes. A Chromium harness never shows it either.
**Action:** the standing rule, applied at the element factory: every `input`/`textarea`
the app creates gets `autocorrect="off" autocapitalize="off" autocomplete="off"
spellcheck="false"`, and a helper stamps the same on
fields a library builds (CodeMirror's find panel → `disableAutocorrect(panel)` the
first time the panel appears). Keep a shell-side fallback for Escape anyway
(`WKWebView.cancelOperation(_:)` → push an `escape` event) — it costs one override.

## 21. `requestAnimationFrame` NEVER fires in a window that is not on screen — draw synchronously

**Trigger:** a Settings / editor surface renders its content inside `requestAnimationFrame(...)` (or waits a frame "so
layout exists") and a headless check of a background-opened window finds the container EMPTY — no rows, no samples,
`offsetWidth` 0 — while the same code works when the user opens the window themselves. `grep -n "requestAnimationFrame" <ui js>`
on any first-paint path is the check.
**Discrimination:** this is not entry 19 (a hidden window's stale layout): here the DOM is simply never BUILT, because the
callback never runs. A node appended to a connected parent already has layout — reading `clientWidth` right after
`append` forces it; the frame wait buys nothing. Timers (`setTimeout`) still fire in the background; rAF does not.
**Action:** build and measure synchronously after the append (`pane.append(card); draw();`). Keep rAF only for things
that are purely visual and can wait for visibility (scroll resets, entrance classes). When polling a condition across
frames (a settle loop), accept that it only converges once the window is visible — and make the first synchronous pass
correct on its own.

## 22. 3D / extruded TEXT: the shadow goes on a COPY behind the face, per-letter 3D carries its own perspective

**Trigger:** you are building a logo-style title — extrusion via a `text-shadow` stack, a gradient face
(`background-clip: text`), a tilt, or letters bent around a curve.
**Discrimination / the three traps, each measured:**
1. **`text-shadow` paints THROUGH `background-clip: text`.** With a transparent fill the shadow shows inside the glyphs and
   muddies the gradient. Put the shadow on a second copy of the text BEHIND the face: `.ch::before { content:
   attr(data-text) / ""; position: absolute; inset: 0; z-index: -1; text-shadow: var(--stack); }` and keep the face
   shadow-free. The face must be a CHILD span (its background paints above a negative z-index sibling); a `::before` of
   the same element that carries the clipped background paints OVER that background. Build the stack in **em** so it
   survives any later font-size fit.
2. **Letters inside a `transform-style: preserve-3d` parent rendered turned but with NO perspective** (orthographic: edge
   letters narrower, never smaller) — and `isolation`, `opacity < 1`, `filter`, `overflow` on the parent flatten it
   silently. Sturdy form: no 3D parent at all — EVERY letter carries the whole projection itself,
   `perspective(7em) translate3d(…) … rotateY(…) rotateX(tilt)`, about ONE shared `transform-origin` (the title's bottom
   centre, expressed per letter as `calc`/em offset). Mathematically the same picture, no 3D context to lose. Depth-sort
   with `z-index` from the computed z.
3. **Those negative `z-index` values fall BEHIND any ancestor with a background** (a Settings card): the far letters
   vanish and the preview shows one letter. Give the title wrapper `isolation: isolate` (safe now — nothing depends on
   a 3D context).
**Action:** verify a curve from a `snapshot` at a LARGE size, in BOTH directions — two renders that look identical mean
the transform is not reaching the screen. Push depth along the SCREEN's z (translate before the tilt) so the baseline
stays level however far a letter recedes.

## 23. A glyph the UI font lacks draws an EMPTY control — use an icon, not a character

**Trigger:** a button whose label is a symbol character (`✕ ✓ ◀ ▶ ⋮ ↗`) set in a display or mono font, or a screenshot
showing a blank bordered box beside labelled buttons. `grep -nE '"(✕|✖|✓|◀|▶|⋮)"' <ui js>` lists the candidates.
**Discrimination:** the same character renders fine in another font stack a few lines away (system UI falls back to a
symbol font; a bundled mono such as JetBrains Mono has no fallback glyph for it in WKWebView) — so "it works elsewhere"
proves nothing. Hover/title text still works, which is why it survives review.
**Action:** draw it with the app's SVG icon (`svg("i-x", 14)`), give the button `aria-label`, and size the svg in CSS
(a 0×0 icon is the same bug from the other side).

## 24. A window that stays LOADED across close / open shows yesterday's UI — reload it when its source changed

**Trigger:** a Settings / editor / inspector WKWebView that is created once and only hidden on close (the usual Mac
pattern — fast to reopen), in an app whose web layer is served LIVE from the checkout; and a report shaped like "that
option isn't in Settings" right after you added it. Check: `grep -n "loaded" <SettingsWindowController>` — a
`if !loaded { load }` guard with nothing that ever invalidates it is the defect.
**Discrimination:** your own headless check passes, because you reloaded the window by hand while testing; the user's window
was loaded hours earlier and nothing told it to refresh. The content windows are a different case — they have an
explicit reload command and shortcut; secondary windows usually do not.
**Action:** record `loadedAt` when the page finishes loading; expose "newest mtime of the web sources" (html + js + css
directories) from the instance; on every show, if the window is HIDDEN and the sources are newer than `loadedAt`, drop
the loaded flag and load again (never while the window is visible — never reload under the user). Log one line when it
happens. And before telling the user a Settings feature exists, confirm it in a freshly loaded window, not the one you
have been reloading.

## 25. `evaluateJavaScript` cannot return a Promise — "JavaScript execution returned a result of an unsupported type"

**Trigger:** a headless check evaluates an `async` function or anything that returns a Promise through `WKWebView.evaluateJavaScript` (the app's `eval` / `settings js` command) and gets `unsupported type` back — while the side effect DID happen. **Discrimination:** the error reads like the script failed; it only means the completion value could not be serialized. Re-running "to make it work" repeats the side effect (a page reorder can run twice that way before the message is understood). **Action:** make the evaluated expression synchronous — start the async work, stash its outcome on `window.__r`, end the script with a plain value (`1`), then read `window.__r` in a second call after a short wait; or use `callAsyncJavaScript` in the shell when the app's command surface can be changed. Read the result from the app's state / the file on disk before assuming failure.

## 26. `@property`-driven conic gradients animate in WKWebView — the one-element travelling border

Verified on macOS 26: `@property --angle { syntax: "<angle>"; inherits: false; initial-value: 0deg; }` plus `background: conic-gradient(from var(--angle), …) border-box`, a transparent border, and the double mask (`-webkit-mask: linear-gradient(#000 0 0) padding-box, linear-gradient(#000 0 0); -webkit-mask-composite: xor; mask-composite: exclude`) gives a bright arc that travels an element's perimeter from ONE pseudo-element and one keyframe (`to { --angle: 360deg }`). **Trigger:** a "moving line around the window / card" effect. **Discrimination:** animating `background-position` on a linear gradient only slides along one axis and jumps at the corners; rotating an oversized child needs `overflow: hidden`, which clips glows. **Action:** the recipe above on a `position: fixed; inset: 0; pointer-events: none` layer; drive its duration from a CSS variable so the speed can be a setting.

## 27. Every webview window has its OWN JavaScript store — a setting saved in one never reaches the others

**Trigger:** the app opens more than one webview window (Tauri `WebviewWindowBuilder`, a
second `WKWebView`, pre-warmed hidden "spare" windows) and the user reports that a
Settings change "did nothing" in a compose / reply / editor window — check with
`grep -rnE 'readPref|localStorage|hydrate' <stores>`: a store that reads its prefs ONCE at
boot and has no listener for other windows' writes has this bug. Pre-warmed windows are the
worst case: they booted at launch, so EVERY later change is invisible to them.
**Discrimination:** the same symptom inside ONE window is not this — that is a read that
is not reactive (section 28); test by flipping the setting and looking at the SAME window
first. When both could apply, fix both: they stack (fixing only
this one ships a "fix" that changes nothing).
**Action:** (1) the backend's pref-write command broadcasts `prefs:changed <key>` to every
window after the write; (2) each store registers ONE listener (inside its hydrate
function, guarded by a module flag) that re-runs hydrate for its own key; (3) the ECHO
GUARD is the point — the store remembers the JSON text it last wrote OR read, skips a
re-hydrate for identical text, and its autosave effect never rewrites an unchanged
snapshot. Without the guard every window's re-hydrate writes again and pings every other
window forever.

**Second shape, same root:** each window kept a copy of ONE settings blob
(settings + combos + per-folder last note) and wrote the WHOLE blob back on any change — so a
window that hadn't heard a sibling's edit silently reverted it on its next save. Fix: the native
`setSettings` stores the blob and pushes `settingsChanged` to every page EXCEPT the sender; each
page replaces its copy (`parseSettings`) and re-applies. The sender exclusion is the echo guard.

## 28. SolidJS: a `<For>` callback runs ONCE per item and tracks NOTHING — an `if (signal())` inside it freezes the item in the state it was built in

**Trigger:** a toggle "does nothing" to a list / toolbar / strip that is already on screen
(or kept mounted, or pre-warmed) but works after a full reload — grep the component for a
helper called from `<For each=…>{(m) => helper(m)}</For>` or `.map(…)` that branches with a
plain `if` / ternary on a signal: `grep -nE 'if \(!?(ui|settings\(\)|store)\.' <component>`.
**Discrimination:** the SAME read inside JSX — `<Show when={sig()}>`, an attribute,
`classList={{…}}` — IS tracked (the compiler wraps it in an effect); only statements in the
callback body are not. A helper called inside `createMemo` / `createEffect` is tracked too.
**Action:** keep the item's node constant and move the condition INTO the JSX:
`<span>{renderItem(m)}<Show when={ui.showKeys() && keyOf(m.id)}><kbd>…</kbd></Show></span>`.
Then verify in the FAILING ORDER: build the surface first, flip the setting after, and
flip it back — a probe that flips the setting before the surface is ever built passes on
the broken code, so a fix can ship twice before the real cause is found.

## 29. Third-party HTML on a THEMED paper: text that declares its color but no background disappears — measure contrast per element, never force white or invert

**Trigger:** the app renders someone else's HTML (an email, a feed item, a pasted page) inside a
frame whose background follows the app's theme, and a report says "this one is hard to read" /
"it fades into the background". Check one failing element: `getComputedStyle(el).color` is a
declared dark (or light) color and NO ancestor inside the document paints a `background-color`
or `background-image` — the author assumed white paper.
**Discrimination:** text over a background the document paints ITSELF (a white card, a colored
button, a hero image) is the author's design — leave it alone, whatever its contrast; only text
whose effective background is the app's paper is yours to fix. Forcing white paper for the whole
document throws away the themed look for every mail; a global `filter: invert()` or a blanket
`* { color: … !important }` wrecks logos, buttons and cards. When a background IMAGE is behind the
text its color is unknowable — treat it as painted and skip.
**Action:** from the PARENT (a scriptless `sandbox="allow-same-origin"` frame still gives computed
styles): walk the text nodes; per parent element, climb ancestors for a painted background; if none,
compute the WCAG contrast of its color against the paper; below 4.5 set an attribute
(`data-…-contrast="text|muted|link"`) and let ONE injected rule re-point marked elements to the
theme's text / muted / accent with `!important`. Keep the author's hierarchy: a color that was
low-emphasis on the paper it was designed for (contrast under 7 against white for dark text, against
black for light text) maps to muted; links map to the accent; fall back to the text color when the
theme's muted / accent would itself fail. Clear the marks BEFORE each pass (so the colors read are
the author's), write marks AFTER all reads, re-run on every theme / setting change, and retry when
the frame was not rendered (a `display: none` frame has no computed styles — no parsable `color`
anywhere means "not measured", not "all fine"). Resolve theme variables through a probe element's
computed `color` so hex / rgb / custom notations all arrive as `rgb(…)`. Run it with a white paper
too — light text whose dark background was stripped is the same class. Not fixable by nature: dark
artwork on a transparent PNG.

## 30. "Settings opens ready to search" in a web UI: focus on every show, and hand a stray keystroke to the field WITHOUT swallowing it

**Trigger:** you are implementing the pattern (Settings search is focused on open; typing
anywhere reaches it) in an in-window web overlay or a web-rendered Settings window — open it, click
a section, press a letter: nothing in the field = not done.
**Discrimination:** `autofocus` runs once per element creation — enough only when the panel is
re-created per open; a panel kept mounted needs the focus call on every show. Do NOT re-dispatch or
synthesize the character: moving focus inside the `keydown` handler and NOT calling
`preventDefault` makes the engine deliver the character to the newly focused input on its own.
**Action:** (1) on open: `el.focus({ preventScroll: true })` + caret to the end, from a microtask
after the markup exists; (2) a `window` `keydown` listener alive only while Settings is open: bail
when `e.defaultPrevented`, any of ⌘ / ⌃ / ⌥, `e.isComposing`, `e.key.length !== 1`, Space, a
shortcut recorder is listening, another overlay (picker, palette) stands over Settings, or
`document.activeElement` is an input / textarea / select / contenteditable — else focus the field
and return; (3) Esc in the field: a non-empty query is cleared and the key stopped (focus stays),
an EMPTY field lets Esc through so it closes Settings — with autofocus the old "Esc blurs the
field" rule costs an extra keypress on every close; (4) the ✕ `preventDefault`s its `mousedown` and
refocuses; (5) reset the query when Settings closes or it reopens on a stale result list. Verify in
both orders: open → type, and click a section → type; read `document.activeElement.id` and the
event's `defaultPrevented` (must be false).

## 31. A ⌘-chord the page does NOT `preventDefault` falls through to the menu bar — a "dead" app shortcut is usually the native menu item firing instead

**Trigger:** a ⌘-chord the web UI registers "does nothing", or does something the page never
asked for — ⌘A selects all the page's TEXT, ⌘W closes the window, ⌘Z undoes typing — while the
same chord works in some other state of the UI (e.g. in a mail app, ⌘A selects the list's rows only until
an email is clicked; then it selects page text).
**Discrimination:** WKWebView's `performKeyEquivalent:` hands the key to the web content FIRST;
only when the page's `keydown` did not call `preventDefault` does WebKit re-send it to
`[NSApp mainMenu]`, where a predefined item (Edit → Select All, Undo, Close) or any item with that
accelerator fires. So the chord DID reach JavaScript — the app's own dispatcher declined it. The
usual reason is a CONTEXT gate: the action is registered for one pane ("list") and a click in
another pane (opening an email → focus moves to the reading pane) silently removes it. A wrong
accelerator or a missing ACL grant looks different: those fail in EVERY state.
**Action:** (1) prove which side handled it — `window.addEventListener("keydown", e => console.log(e.key, e.metaKey, e.defaultPrevented), true)`,
press the chord in the failing state: the event arrives with `defaultPrevented === false`; (2) find
the gate in the dispatcher (its active-contexts function; the action's `contexts`),
and register the action for every pane where its verb makes sense — a list act like select-all
belongs to the list AND the reading pane, like every mail verb; (3) keep `skipWhenTyping` (or the
equivalent) so the chord still stands down inside inputs, where the native menu action IS what the
user wants; (4) verify in the FAILING ORDER in the browser mock — click into the other pane first,
then dispatch the chord on `window` and read the app's own state, not the DOM selection.

## 32. `spellcheck="true"` draws no red squiggles — WebKit's continuous spell checking is OFF by default

**Trigger:** a WKWebView editor (contenteditable, CodeMirror, textarea) carries
`spellcheck="true"`, the app's "Spell check" setting is on, and misspelled words show no
squiggle. **Discrimination:** the attribute only gates checking PER ELEMENT; the process-wide
switch lives in the UI process's `TextChecker`, which reads `WebContinuousSpellCheckingEnabled`
from the APP's own defaults and treats a missing key as off. A programmatic insert
(`view.dispatch`, `execCommand`) is never checked either — so an eval-driven test shows nothing
even when the fix is in; only real typing (or a real NSEvent key through the window) is.
**Action:** (1) in `applicationWillFinishLaunching` — before the first web view, which a Finder
open creates before didFinishLaunching — set `WebContinuousSpellCheckingEnabled = true`, and
`WebAutomaticSpellingCorrectionEnabled`, `WebAutomaticTextReplacementEnabled`,
`WebAutomaticQuoteSubstitutionEnabled`, `WebAutomaticDashSubstitutionEnabled` = false (no
autocorrect); (2) **the setting must switch WebKit itself, not only the attribute** —
turning `spellcheck` off on the element leaves every squiggle already drawn. WKWebView answers only `toggleContinuousSpellChecking:` (no
`isContinuousSpellCheckingEnabled` / setter — probed); read the live state by validating a menu
item with that action — `let item = NSMenuItem(title: "", action: sel, keyEquivalent: "");
_ = (webView as NSUserInterfaceValidations).validateUserInterfaceItem(item); item.state == .on`
— and `perform(sel)` when it differs from the setting. Off unmarks every word in every web view;
the toggle persists the defaults key itself. (3) verify with real key events into a SCRATCH note,
snapshot with the setting on, flip it off, snapshot again — `takeSnapshot` renders the squiggles.

**Existing text needs a re-check pass.** WebKit marks
words only while typing or when the selection LEAVES them, so a note that opens, text that was there
when checking turned on, and lines CodeMirror redraws (scroll, syntax reveal) show no squiggles.
Rebuilding the DOM does not help, and a bounce in ONE task checks nothing (WebKit keeps the
pre-batch selection). What works (measured): per visible line, `sel.collapse(lineNode, off)` in one
task, restore the saved anchor/focus in the NEXT task (`setTimeout 0` each) — WebKit checks the whole
line it left, and CodeMirror never adopts the parked selection (head read back unchanged mid-walk).
Guard it: a capture `keydown` / `mousedown` listener restores the selection first, abort when the doc
changes, skip when there is no selection to restore. **Unfocused tests LIE here:** CodeMirror ignores selectionchange while it lacks focus,
so every headless run showed the caret steady — focused, it adopted each parked line (caret 7 → 2 → 543
→ 331, syntax revealed line by line). Fix: `EditorState.transactionFilter` returning `[]` for
`!tr.docChanged && tr.isUserEvent("select")` while a `parking` flag is set; any key/click ends the walk and
clears the flag BEFORE CodeMirror handles it; reset the flag at the start of every run so a cancelled walk
can't leave clicks blocked; never schedule the walk on caret moves. Verify in a browser harness after a
REAL click — assert `view.hasFocus === true` first, then sample the head every frame during the walk.
And the native toggle reaches only the ONE web
view it is sent to — toggle every OTHER view twice so its content process gets the state.

**A walk must never START while the user types.** *Trigger:* any code that moves the DOM selection on a timer in a WKWebView editor.
*Discrimination:* a `keydown` guard looks sufficient and passes every Chromium test — but in
WKWebView a key press is TWO messages from the UI process, `keydown` and then the text insertion,
so a timer can fire BETWEEN them: the guard has already run, the walk parks the caret, and the
letter lands on the parked line. *Action:* (1) gate the timer on input silence — permanent capture
listeners stamp `lastInputAt` on `keydown` / `beforeinput` / `compositionstart` / `mousedown`, and a
due walk re-schedules itself until 1.2 s have passed (and while `view.composing`); (2) add
`beforeinput` and `compositionstart` to the events that END a running walk — `beforeinput` fires
right before insertion, so the selection is home in time. Verify: harness, real click, then real
typing while a recheck is requested every 60 ms → 0 walks and every letter contiguous; plus a walk
interrupted mid-park by a dispatched `beforeinput` (wrap `Selection.prototype.collapse` to catch the
parked moment) → selection restored immediately.

**The parked caret is DRAWN, and the wheel is input too.** *Trigger:* a walk like the one above runs after a scroll
(e.g. 400 ms after each `viewportChanged`), or the report is a caret flickering line to line with no key
pressed. *Discrimination:* the `transactionFilter` keeps the EDITOR's caret home, so every check of
`state.selection` passes; but the browser draws its own caret wherever the DOM selection sits, and with no
`drawSelection()` that native caret IS the visible one. A pause between two wheel flicks was enough (the wheel was
not in the input-silence list), and 8 flicks drew a caret on 35 lines. The same clock had a second gap: its capture
listeners were added lazily on the first schedule call, which a first scroll made AFTER its own wheel event, so the
first flicks never counted. *Action:* (1) `wheel` and `scroll` (capture, passive: a scrollbar drag sends only
`scroll`) stamp `lastInputAt`, and `wheel` also ends a running walk, which re-schedules itself for the rest; (2) add
the listeners when the editor is CONSTRUCTED, never on first use; (3) hide the parked caret: a class on a parent
CodeMirror doesn't manage (`#editor-host.mdx-spell-walk .cm-content { caret-color: transparent !important }`,
never a class or style on `contentDOM` / `view.dom`, whose attributes CodeMirror rewrites), added before the first
park and removed after the last restore's task and in the guard. Measured: the caret stays hidden under half a
second, 1.2 s after the wheel stops. Guard: an end-to-end test (real wheel flicks with 550 ms
pauses, fails when a caret is drawn off the editor's head or a walk starts within 1.2 s of a wheel) plus
a unit test (no `sel.collapse(` outside the walk).

## 33. The standard macOS spelling tools in a WKWebView editor — panel, Check Document Now, grammar

**Trigger:** the user asks for "the default Mac spell checker" / ⌘: / ⌘; / grammar checking in a
web-UI editor. **Discrimination:** nothing needs building — WKWebView responds to
`showGuessPanel:` (the system Spelling and Grammar panel), `checkSpelling:` (select the next
misspelled word), `changeSpelling:` (the panel's Change) and `toggleGrammarChecking:` (probed with
`responds(to:)`). The trap is the TEST: in a background window a CodeMirror editor shows nothing
selected after `checkSpelling:` — WebKit DID select the word, but CM only adopts a DOM selection
while `view.hasFocus`, and otherwise writes its own selection back (`onSelectionChange → flush →
docView.updateSelection`, caught by wrapping `updateSelection`). Not a bug in the focused app.
**Action:** (1) an Edit ▸ "Spelling and Grammar" submenu: Show Spelling and Grammar ⌘: , Check
Document Now ⌘; , Check Spelling While Typing, Check Grammar With Spelling — the first two as
rebindable registry actions (⌘: stored as ⇧⌘; , LABELLED ⌘: everywhere) whose handler focuses the
editor and asks native to `makeFirstResponder(webView)` then `NSApp.sendAction(sel, to: webView)`;
(2) grammar is its own persisted setting (default off, like TextEdit), applied with the same
validate-then-toggle probe as #32 (`toggleGrammarChecking:`, seed `WebGrammarCheckingEnabled` in
willFinishLaunching), and DISABLED (Settings row grayed with a "Turn on Spell check" note, menu
item `validateMenuItem → false`, bound key a no-op) while spell check is off; (3) verify with the
offscreen probe over the browser harness with `document.hasFocus = () => true` in the page:
`checkSpelling:` → `String(getSelection())` is the word and CM's selection matches; then
`sendAction("changeSpelling:", to: v, from: NSTextField(string: "fix"))` → the doc text changed (so
autosave follows). Add an `app://spelling[?action=panel]` URL command for the in-app path.

## 34. The editor's right-click menu: WebKit's own is TextEdit-grade — trim it, and own its Spelling submenu

**Trigger:** "add a right-click menu with spelling suggestions" in a WKWebView editor.
**Discrimination:** don't build one — WebKit's default menu on a misspelled word already has the
guesses, Ignore / Learn Spelling, Look Up, Translate, Cut / Copy / Paste, Writing Tools,
Substitutions, Transformations, Speech, Share, and picking a guess replaces the word through
WebKit (a CodeMirror doc sees a normal edit). Unless the page `preventDefault`s `contextmenu`
there, it is already live. Two real defects in it: its **Spelling and Grammar submenu toggles the
checkers directly**, bypassing the app's persisted setting, and **Font / Paragraph Direction /
Selection Direction** inject rich formatting into plain text (Reload also appears on
non-editable areas). **Action:** override `willOpenMenu(_:with:)` on the WKWebView subclass:
remove `WKMenuItemIdentifierReload` and the submenus titled Font / Paragraph Direction / Selection
Direction (they carry no identifier), replace `WKMenuItemIdentifierSpellingMenu`'s submenu with
the app's own builder (the SAME function the menu bar uses, targets on the app delegate so
validation draws the check marks), then collapse doubled / trailing separators. **Verify without
popping a menu on screen:** offscreen probe WKWebView subclass over the harness, synthetic
`rightMouseDown`/`Up` via `window.sendEvent` at `coordsAtPos` of the word, dump `menu.items` in
`willOpenMenu`, then `menu.cancelTracking()`; `menu.performActionForItem(at: 0)` then reading the doc
proves a guess edits the note.

## 35. A popup's ↑/↓ move the LIST behind it — the app keymap listens on window CAPTURE

**Trigger:** a menu or picker adds its own arrow-key walk (`onKeyDown` on the menu, with
`stopPropagation`) and the arrows do nothing in it, or the list cursor underneath moves
instead. Check: `grep -n 'addEventListener("keydown"' src` — a keymap registered with
`{ capture: true }` on `window` runs BEFORE any element's handler, so the popup's
`stopPropagation` comes too late. **Discrimination:** a text field inside the popup is
protected by the keymap's "typing" rule; a focused BUTTON row is not, so a plain arrow
reaches the global bindings. The probe tell: the event comes back `defaultPrevented` while
focus did not move (the keymap consumed it). **Action:** the popup publishes an "open" signal
(`ui.setScopeMenuOpen(open())` in an effect, cleared on cleanup) and the keymap's context
resolver returns its MODAL context while it is set, the same list the other pickers and dialogs
are on. Then the popup's own handler gets the arrows. Every new keyboard-driven popup joins that
list. Verify in the mock with a dispatched `keydown` on `document.activeElement` and read the new
`activeElement`.

## 36. A native event pushed while the page boots arrives BEFORE the page's `ready` reply — hold it, or it is silently dropped

*Trigger:* a bridge where native queues `push(event:)` calls until the page says `ready`, and
the page builds the object that handles the event (a Settings panel, an editor) inside the
`ready` reply's `.then`. The report: "the FIRST time it opens it ignores what I asked for" —
Settings opening on its first section instead of the one a ⌃-letter chord or a "Customize…"
row asked for; every later open works. *Discrimination:* a repeat open works because the
page is already booted, so testing on an open window proves nothing — test on a FRESH
window (kill + relaunch, then the command). A handler written `on("x", d => panel?.show(d))`
reads as "safe" and is exactly the bug: `markPageReady()` flushes the queue before the reply
is sent, so `panel` is still null when the event lands. *Action:* the handler stores the
latest payload while its target is null (`pendingShown = data`), and the boot code applies it
right after creating the target (`panel.shown(pending?.section, pending?.filter); pending =
null`). Verify on a fresh window with the app's URL command (`settings?section=shortcuts`)
and read the active section back.

## 37. A WKWebView inside a plain container view shows a BLANK window while its page is fine

- **Trigger:** you move a WKWebView off `window.contentView` into a container `NSView` (to add a native strip, sidebar or toolbar beside it), and the window paints only its background color. `evaluateJavaScript` shows the DOM rendered, `document.visibilityState` is `visible`, `takeSnapshot` returns the full page, and the frame is correct.
- **Discrimination:** every headless check passes: snapshots render out of process, so they can't see it. Only the on-screen window is blank. That is what makes it slip through. A container whose sibling draws with `draw(_:)` (a title strip filling its rect) is the usual culprit.
- **Action:** `container.wantsLayer = true`, and give sibling chrome a layer color (`wantsLayer = true` in `init`, `layer?.backgroundColor = …`) instead of `draw(_:)`. Guard it: dump `window.contentView?.layer != nil` in the app's state hook and fail the build's UI check when it is false.

## 38. `node --check file.js` does not prove an ES module loads in WebKit

- **Trigger:** you syntax-check the page's `type="module"` scripts from the shell before a build.
- **Discrimination:** plain `node --check` passed a file with an extra `}` while WebKit reported "SyntaxError: Parser error" and the whole page (every module importing it) stayed blank; the guard only said "guard missing".
- **Action:** check modules as modules: `node --input-type=module --check < file.js` for every file under the web folder; when a page is blank, `import('./js/<m>.js').catch(String)` each module from an eval to find the one that fails.
- **Make it a test, not a habit:** a second `let editTimer` added to a function that already had one can blank EVERY window of an app (the build's guard reported "guard missing" on every view). Run the module check from the unit tests (a test using `Process` to run node on each `js/*.js`, looking in `/opt/homebrew/bin`, `/usr/local/bin` and `~/.local/bin`, skipped if none), so `swift test` fails before a build can ship it. Before adding a timer or helper name to a big view function, `grep -nw '<name>'` the file.

## 39. `null` printed on the page: EVERY DOM insert method writes the word, not just `append`

- **Trigger:** a view builds children with `cond ? el : null` and passes them to `append`, `prepend`, `replaceChildren`, `before`, `after` or `replaceWith`; the page shows a stray "null" (or "nullnull").
- **Discrimination:** A fix that patched only `append` after the third report met a fourth from `replaceChildren(…, flagsCard(…) /* null when clean */)`. Patching the one method in the screenshot is the failure mode.
- **Action:** one patch at the top of the shared UI module, for `Element.prototype` AND `DocumentFragment.prototype`, over all six methods: `proto[m] = function (...kids) { return native.apply(this, kids.flat(Infinity).filter((k) => k != null && k !== false)); }`. Guard it twice: a source test that lists the six names, and the layout guard failing on any text node equal to "null"/"undefined" in every view — which only works when every screen has a sample in the guard.

## 40. What a person typed must live in page STATE, not in the field — a redraw rebuilds the field from the saved record

- **Trigger:** a screen with editable fields also has actions that redraw it (approve a finding, clean an image, refresh a list).
- **Discrimination:** the edited repo name went back to the original after "Approve": the redraw rebuilt the field from the saved project. Saving on every keystroke is not the fix (it can commit half-typed values).
- **Action:** a per-screen form object in the view's state (`st.approveForm = { owner, repo, vis }`, keyed by the record so another record starts fresh), fields built FROM it with `oninput` writing back; reset clears it. A source test pins the pattern.
- **State is not storage:** the same fields were typed, "Save Progress" showed ✅, and after a restart they were gone: they lived only in `st`, and the save stored WHERE the user was, not WHAT they typed. So the form object must also reach disk while the user types; see item 42. Half-typed values are fine to store as long as the record is a draft (nothing is published until the final action).

## 41. Nothing blinks: a redraw keeps what is on screen, a late answer updates only its own card

- **Trigger:** a view's `draw()` rebuilds its window (`clear(root).append(…)`, `root.innerHTML = …`), a card loads something slow (an AI suggestion, a scan, a network call) and then calls the page's `draw()`, or an action replaces the page with `working("…")` until it is done. Symptom: the page flashes, pictures reload, a glow or spinner jumps, a scrolled list snaps to the top, a README goes back to "Loading…".
- **Discrimination:** In one app's Approve screen, an About card's suggestion arrived and called `draw()`; Approve started over with its "Checking everything once more…" spinner and a second scan, so the whole page blinked. Fixing that one card was not enough: the same blink was in every window, because every redraw rebuilt the DOM from scratch. A skeleton the first time data arrives is fine; a spinner in place of content already seen is the defect. A DOM-morphing library is the wrong fix when listeners are closures added by `h()`: morphing keeps the OLD nodes with the OLD closures.
- **Action:** in the shared UI module:
  1. `steady(root, ...tree)` replaces `clear(root).append(...)` in EVERY top-level draw (and any sub-pane that redraws, such as the Settings pane and nav). Before the swap it records: `img[src]` / `video[src]` by tag + src, `root.getAnimations({ subtree: true })` currentTime keyed by `animationName | pseudoElement | tag.className`, every element with `scrollTop || scrollLeft` by child-index path, and the focused input/textarea with its selection. After the swap it moves the OLD media nodes into the new tree (copying the new attributes, so nothing reloads, not even `loading="lazy"`), sets each matching new animation's `currentTime` (glows carry on, and a finished one-shot fade-in stays finished instead of replaying), and restores scroll and focus when the node at that path has the same tag + className.
  2. `busyOver(holder, textOrWorkingEl)`: the page stays, `.busy-over > :not(.busy-pill) { opacity: .45; pointer-events: none }`, with a sticky working pill prepended. Keep it in state (`st.busy`, marked `.over`) and re-apply it after every `draw()` while the action runs, so a redraw mid-action keeps the pill; views that used to `return st.busy` skip it when `.over`.
  3. A card that loads late swaps ITSELF: `root.querySelector(".about-card")?.replaceWith(aboutCard(...))`, never `draw()`. While loading it shows skeleton rows the size of the real ones (a shimmer), then the content with a one-shot `.fade-in`.
  4. Every async answer a view shows (a scan, the README text, the next release) is kept in state keyed by its record (`st.approveLast = { name, result }`) and painted at once on the next draw, with the re-check running behind it; repaint only if the JSON differs. Clear the cache when the user leaves that screen, so a stale "Clean" is never shown after work elsewhere; an action's own answer updates the cache at once.
  5. Guard test: no `clear(root).append(` in any view file, no `replaceChildren(busy)` / `append(st.busy)`, and `steady` / `busyOver` present.

## 42. Save as you type, and finish every pending save before a window closes or the app quits

- **Trigger:** a page has fields or editors a person types into (a wizard page, Settings, a small "new item" window), you are about to write a debounced save (`setTimeout(save, 350)`), an **Apply** button, a save that runs only on `change` / blur, or a Save toast. Symptom: "I saved and it was gone after a restart", or the last few characters typed before closing Settings are lost.
- **Discrimination:** three separate holes: (1) typed values lived only in page state and the "✅ Progress Saved" toast covered only the step the user was on; (2) Settings fields saved on blur or on an Apply button, and Browse… filled a field without saving it; (3) a debounced save still waiting is lost when the window closes, because `windowWillClose` removes the script message handler, and when the app quits. A toast is only honest when it follows the write it names. Explicit editors with Save / Cancel keep those buttons: store their UNSAVED text as a draft (restored with the editor open), and let Save / Cancel decide.
- **Action:**
  1. One helper in the shared UI module: `autosaver(fn, ms)` returns `save()` (debounced) with `save.now()`, and registers each pending run in a set; `onFlush(fn)` registers one-off work (text typed into an "add a chip" box, not added yet); `flushPending()` runs them all. The page exposes `window.__app.flush = () => flushPending()`. Every debounced save uses `autosaver`, never a bare `setTimeout`.
  2. Native, before the page can no longer answer: `windowShouldClose` returns false once, awaits `webView.callAsyncJavaScript("if (window.__app && window.__app.flush) await window.__app.flush();", arguments: [:], in: nil, in: .page)` with a 1.5 s cap, then `performClose` again (a flag lets the second call through). `applicationShouldTerminate` flushes every window through a `DispatchGroup` and returns `.terminateLater`, replying `true` when the group finishes. A page's own "close window" bridge call must use `performClose`, not `close()`, so it goes through the same path.
  3. Settings: every text field is a `liveField` (saves on input through `autosaver`, and at once on `change`); remove Apply buttons; a Browse… that fills a field also saves it.
  4. Wizard-style pages: one `edited()` every field and open editor calls. It records the page state for the native close handler, and when the app's auto-save setting is on it writes the draft record and the saved run (`SavedProgress.edits`). With the setting off, nothing is written until ⌘S, and ⌘S always writes everything first, then shows ✅. Reopening restores it (`restoreEdits`).
  5. A "new item" window (e.g. a new rule) under auto-save adds the item as you type it and updates it in place; Cancel / Esc takes it back out; removing its text removes it. Blank rows are dropped by the store's load and save (`Rules.withoutBlanks`), so a never-filled "＋ Add" row doesn't pile up.
  6. Guard tests: a source test listing every editable field and editor with its `edited()` / `liveField` call and failing on a new one without it; a test that the saved record round-trips the edits; a test that windows flush before closing and quitting.

## 43. `evaluateJavaScript` probes share ONE global scope, and a Promise result is an error

- **Trigger:** you verify a WKWebView page from outside with repeated `evaluateJavaScript` calls (an app's `eval` URL hook, a test harness), and a later probe returns a stale value, nothing, or an "unsupported type" error.
- **Discrimination:** WebKit runs each call as a classic script in the page's global lexical scope. A top-level `const f = …` in probe 2 throws `SyntaxError: Can't create duplicate variable: 'f'` when probe 1 declared it too, and the whole probe does nothing. That can make a field look stuck for several inputs in a row while the app is fine, or leave a long-standing probe step that NEVER ran, its "pass" being the previous step's state; so a step that plants state must assert the state is there before it acts. A probe whose last expression is a Promise (`import(...).then(...)`) fails with `WKErrorDomain Code=5 "JavaScript execution returned a result of an unsupported type"`. Before you call either one a bug, check the raw error text your harness wrote.
- **Action:** wrap every probe in an IIFE (`(() => { const f = …; return …; })()`) or use `var`. For async answers, start the work and stash the result (`….then(r => { window.__r = JSON.stringify(r) }); 1`), then read `window.__r` in a second call. Or use `callAsyncJavaScript` in native code, which awaits a Promise. Every probe returns the preconditions it relied on next to its result.

## 44. A celebration that plays ONCE through redraws: pin Web Animations to one start time

- **Trigger:** a one-shot animated moment (a finish screen, a success finale, a staged reveal) inside a view that redraws by rebuilding its DOM (`steady()`, item 41), or that the user can leave and come back to.
- **Discrimination:** CSS animations restart whenever an element is rebuilt or removed and re-inserted. `steady()`'s carry-over only matches running animations by key, so coming BACK to the screen replays the whole thing. Also, `element.className` on an SVG element is an `SVGAnimatedString` object, not a string: any key built from it (`${tag}.${el.className}`) collapses every SVG element into one bucket. Use `getAttribute("class")`.
- **Action:** store one start time in view state the first time the moment shows (`st.finale = { key, t0: document.timeline.currentTime }`). Build every entry animation with `el.animate(keyframes, { delay, duration, fill: "both" })` and set `anim.startTime = t0`, so a rebuilt node lands on the same frame and a return after the end shows the final state. Infinite ambient loops (a breathing glow) are pinned the same way with `fill: "none"`. A whole-window layer (a fixed canvas for particles, a wash) is appended to `document.body` OUTSIDE the redrawn root, keyed so it plays once, and removes itself when done. Persistent pieces (a tower built step by step) are kept as nodes in state and moved by the redraw, never rebuilt; a CSS drop-in flips from `.falling` to `.settled` on `animationend` so re-insertion can't replay it. Theme colors reach a canvas through `getComputedStyle(document.documentElement).getPropertyValue("--token")`.

## 45. A view that throws while drawing freezes the LAST screen: a finished run looks stuck forever

- **Trigger:** a progress screen (a spinner, stages, a running clock) stays up after the work behind it is done, and its Stop / Cancel button "does nothing". Or you write a view function that shows a remembered value at once and calls helpers to finish it.
- **Discrimination:** it looks like a hung backend, but read the signals first. The native side is idle (`sample <pid> 2` shows no app frames), the output is on disk, and the page still answers an eval, so JS is not hung either. The page's clock froze at the moment the work ended, so the reply DID arrive and the code after the `await` ran (it cleared the ticker). What failed is the redraw after it. The usual cause is a `const helper = () => …` called above its definition inside the same view function. That is a temporal-dead-zone ReferenceError that fires only on the branch that calls it early. For example, "a README seen before" after a "No README yet" check. So every quick test passed, and the error was an unhandled rejection nobody saw. Stop looked dead because it only stopped the worker, which had already finished.
- **Action:**
  - (1) Reproduce, don't reason: collect errors in the page with an eval that installs `error` / `unhandledrejection` listeners, then replay the flow. The stack names the line.
  - (2) Fix at the call site: call helpers only below their definitions.
  - (3) Fix the class: the view's `draw()` wraps building the step in try/catch and renders a `.page-error` banner (the message plus Reload), never leaving the old screen up. The layout guard fails on any `.page-error`.
  - (4) Stop ends the run on the page FIRST (clear the ticker, drop the run state, redraw), then asks native to kill the worker.
  - (5) Add a guard demo that ENDS the run from the state that broke it (every path: new and linked), and assert the progress card is gone.
  - (6) Test end to end with a stand-in worker. Put a fake CLI on `PATH` for a second app instance started with `open -n --env PATH=… --env <APP>_HOME=<scratch store>`.

## 46. A module the entry module imports must not READ the entry's exports while it loads: every window goes blank

- **Trigger:** every window of the app is blank at once, or the layout guard reports "guard missing" on every view, right after you added a top-level line like `const DEMO = query.demo === "x"` to a module that `main.js` imports (and that imports `{ query }` from `main.js`).
- **Discrimination:** it parses fine (`node --input-type=module --check` passes, and so does the module parse test), so it is not item 38. ES module cycles evaluate the imported module FIRST, so `main.js`'s `export const query = …` is still in its temporal dead zone: the top-level read throws a ReferenceError and the whole graph fails to load. The same import used INSIDE a function is fine (it runs after `main.js` finished).
- **Action:** at a module's top level, read only what it owns: `new URLSearchParams(location.search)` instead of the entry's `query`, or move the read into the function that needs it. Note the rule in the project's docs. The layout guard catches it (every view fails), so always run the full guard after touching module tops.

## 47. A field's caret is drawn ONCE, then never again: a positioned field above a scroll container with no stacking context

- **Trigger:** "the cursor blinks once then disappears", "I can't click into X", "Tab doesn't reach X", while focus checks say X IS focused (`document.activeElement`, the AX focused element) and typing still lands in it. Above all on a screen whose content below the field is long (for example, an email composer where a forward carries the whole original email, so the body always scrolls; a new message's short body never shows it).
- **Discrimination:** not a focus bug, so no focus fix helps (explicit Tab handling, an inert preview frame and an activation repair all fail). A headless or OFFSCREEN WKWebView is never the active window and draws NO caret at all, so every probe "passes"; a DOM / focus log records focus, never paint. The cause is WebKit's repaint: a field inside a POSITIONED box (`position: relative`, here the anchor of an autocomplete dropdown) above a sibling scroll container (`overflow: auto`) that has NO stacking context of its own gets its caret painted once and never repainted. A sibling field that is not inside a positioned box (the Subject) blinks normally in the same window.
- **Action:** give the SCROLLER its own stacking context: `isolation: isolate` (no layout change; `will-change: transform` or `position: relative; z-index: 0` measured the same). A stacking context on the FIELD's box (`z-index`, `will-change` there) did NOT fix it. Don't add isolation to every scroller blindly: a `position: fixed` popup rendered inside an isolated scroller can no longer stack above later siblings. Guard it with a CSS-scanning test on that rule. **Measure in the installed, ACTIVE app:** drive it with an automation tool and diff 4 screenshots 0.2 s apart (a 3-4 px column at the field's edge is the caret). To find which CSS property matters, ship ONE temporary build whose suspects are switches read from a prefs row (`<html data-dbg>` + CSS), then flip them between runs instead of rebuilding per guess.

## 48. Contenteditable / inline-edit fields must NEVER commit on `blur` — WebKit fires synthetic blurs on menu dismissal, window focus shifts, and first-responder handoffs

- **Trigger:** an inline rename or contenteditable field (sidebar file/folder rename, note title rename, table cell edit, tag editor) commits immediately / "presses Enter for me" / vanishes right after opening, especially when invoked from a native `NSMenu` (right-click context menu, menu bar item) or during window activation changes.
- **Discrimination:** it looks like a phantom `Enter` keypress or an immediate submit. In reality, the field committed because of a `blur` listener (`field.addEventListener("blur", () => finish(true))`). In WKWebView, AppKit native menu tracking dismissals, window focus shifts, first-responder handoffs, and system spellcheck cycles asynchronously fire synthetic `blur` events on editable elements. Even adding a grace period (`Date.now() - startTime < 250ms`) fails because native event draining and menu animations can easily exceed that window.
- **Action:**
  1. **Zero `blur` reliance:** NEVER commit or finish an inline edit or rename in a `blur` listener. Do not attach `blur` listeners to inline editing inputs or contenteditable elements.
  2. **Commit ONLY on explicit user actions:**
     - `keydown` with `Enter`: commit (`finish(true)`).
     - `keydown` with `Escape`: cancel (`finish(false)`).
     - Window-level outside click: register capture-phase `pointerdown` and `mousedown` listeners on `window` after a 100ms arming delay (`setTimeout(..., 100)`). If `field.contains(e.target)` is false, commit (`finish(true)`).
  3. **Idempotent cleanup:** Ensure `finish()` removes the window listeners immediately so subsequent clicks are unaffected.
  4. **Guard test:** Add an automated source scan (e.g. `web/test/rename.test.ts`) that inspects rename/inline-edit code and fails if any `addEventListener("blur"` or `.onblur` is attached to an editable field.

## 49. Clipboard: a page writes only inside a gesture, and its custom HTML is re-serialized

- **Trigger:** the app copies something WITHOUT a click or key press (a code copied the moment its mail arrives, a value
  copied when a sync lands), or copies rich text (links) out of a sandboxed / rewritten view.
- **Discrimination:** `navigator.clipboard.writeText` and `execCommand("copy")` need a user gesture in WebKit; from an
  event handler with no gesture (a native event, a timer, the app in the background) they fail or do nothing, and the
  headless test pane rejects them too, so a "works on click" check proves nothing about the automatic path. Inside a
  gesture, a one-shot `copy` listener calling `clipboardData.setData("text/html", …)` works, but WebKit re-serializes
  that HTML (computed inline styles, a `<meta charset>` head) before it reaches the pasteboard: links survive, your exact
  markup does not. A view that rewrote its links (for example an email app that points every link at a private-scheme sink) copies the
  rewritten href unless the copy rebuilds the HTML with the real targets.
  **A copy the PAGE's own code writes is changed the same way:** HTML comments are stripped
  (including a source mark such as `<!-- my-app -->`, which paste tools may look for), a space standing alone between two styled words is
  dropped, other spaces become `<span class="Apple-converted-space">`, and the page's custom types
  (`text/_my-app-…`) are packed into ONE entry, `com.apple.WebKit.custom-pasteboard-data`. A synthetic
  `ClipboardEvent('copy')` hands back the page's untouched HTML, so a check that reads it passes while the real paste fails.
- **Action:** automatic copies go through native code: a command that writes `NSPasteboard.general` on the main thread.
  A copy the app owns (⌘C over a sandboxed frame) writes text/plain AND
  text/html with every anchor pointed at its real target, and the receiving editor decodes any private href that still
  arrives (`transformPastedHTML`). Prove it with a real-WebKit probe that reads `NSPasteboard.general.string(forType: .html)`.
  Code that RECEIVES such a copy recognizes its source by the custom-data entry (it holds the type names as plain
  text), never by an HTML comment, and takes a dropped space back from the plain text. The probe: select in an
  off-screen page, `evaluateJavaScript("document.execCommand('copy')")`, poll `changeCount`, read every type, then
  write the saved clipboard items back at once.

## 50. Probing a real page: overlays win `elementFromPoint`, framework nodes must not be removed, and `takeSnapshot` sees a hidden window

- **Trigger:** a WKWebView probe checks that a control is on top, clears old state between steps, or needs a picture of
  an interactive state that a simple load, wait and shoot screenshot tool cannot reach.
- **Discrimination:** (1) a launch animation or splash covering the window for its first seconds makes
  `elementFromPoint` return the overlay (such as `DIV.boot-overlay`), which reads as "the button is covered"; (2) deleting toast
  or list nodes the framework rendered (`el.remove()` on a Solid `<Show>` child) leaves the framework writing into the
  detached node, so the NEXT state looks missing; (3) `WKWebView.takeSnapshot(with:)` works on a titled window that was
  never ordered on screen, so no window has to appear for a picture.
- **Action:** wait for the overlay to leave (`!document.querySelector('.boot-overlay')`) before any on-top check; never remove
  framework nodes, assert on content unique to each step instead; for a picture, call `takeSnapshot` with a
  `WKSnapshotConfiguration.rect` around the control, write the PNG to a temporary folder behind an env var
  (`PROBE_SNAPSHOT=<png>`), and Read it. **Two traps in that picture:** a never-shown window runs no
  CSS animations, so anything that enters with an animation (`opacity: 0` → 1, a slide) stays at frame 0 and the snapshot
  shows what is BEHIND it (a settings overlay can be invisible in the picture while every DOM check passes). Inject
  `*,*::before,*::after{animation:none!important;transition:none!important}` right before the snapshot. And a rect
  taller than the web view is cut at its bottom: make the view tall enough (2000px) and `scrollIntoView({block:'start'})`
  the element first.

## 51. An auto-growing textarea is cut by its own border under `box-sizing: border-box`

- **Trigger:** a textarea that grows with its text (`height = scrollHeight`) so a long value wraps instead of scrolling.
- **Discrimination:** `scrollHeight` excludes the borders; with the global `border-box`, the box is 2px shorter than its
  text and the last line loses its bottom pixels (measured: `scrollHeight` 67, `clientHeight` 65).
- **Action:** `el.style.height = "0px"; el.style.height = el.scrollHeight + el.offsetHeight - el.clientHeight + "px"`,
  and verify with `scrollHeight <= clientHeight + 1` after a long value.

## 52. Auto-fitting a flex sidebar from child `.label` bounds creates a `+7px` growth feedback loop on every autosave redraw unless `.label` is `flex: none` during measurement

- **Trigger:** when the sidebar is open and the user types in the editor, the sidebar grows wider by a few pixels on every pause/autosave and the editor screen jumps horizontally.
- **Discrimination:** autosave triggers the FSEvents watcher (`fsChanged`), which re-renders the sidebar tree and runs `fitSidebarWidth()`. Inside `.tree-item` (`display: flex; padding-right: 10px`), `.label` has `flex: 0 1 auto; min-width: 0; overflow: hidden`. Even when `#tree.measuring` sets `width: max-content` on `.tree-item`, any row already at the current `sidebarWidth` clamps `.label.getBoundingClientRect().right - treeLeft` to `sidebarWidth - 17px`. Adding `+ 24` (`Math.ceil(need + 24)`) computes `sidebarWidth + 7`, growing the sidebar by `+7px` on every `fsChanged` tick until it hits the 520px cap.
- **Action:**
  1. In CSS, force `#tree.measuring .tree-item .label { flex: none; min-width: max-content; overflow: visible }` so `.label.getBoundingClientRect().right` always measures the intrinsic text width, never the current container width.
  2. In the `fsChanged` handler, compare the incoming file tree JSON (`JSON.stringify(data.tree)`) against the last rendered tree and skip `sidebar.render()` / `fitSidebarWidth()` when only a file's contents changed on disk.

## 53. Unhiding a modal list (`CommandPalette` / `QuickSwitcher`) under a stationary cursor fires synthetic `mouseenter` in WebKit and steals selection from row 0

- **Trigger:** opening a modal list (`⌘P` Command Palette or `⌘O` Quick Switcher) highlights whichever row happens to sit under the stationary mouse pointer instead of the first row (`selected = 0`), or pressing `Enter` runs the hovered row instead of the top match.
- **Discrimination:** when an overlay flips from `hidden` to visible underneath the pointer, WebKit immediately dispatches `mouseenter` / `mouseover` on the element now under the cursor even though the mouse never moved. If rows wire `row.addEventListener("mouseenter", () => { this.selected = idx; })`, that synthetic entry overwrites `this.selected = 0` on open.
- **Action:** never use `mouseenter` to change modal list selection. Record `lastMouseX = -1, lastMouseY = -1` on `open()`, and listen for `mousemove` on each row, updating `this.selected` only when `e.clientX !== this.lastMouseX || e.clientY !== this.lastMouseY`.

## 54. Moving the DOM selection into a contenteditable steals focus from the field the user is typing in

**Trigger:** a background job sets the document selection on a timer or after a scroll (a spell-check walk that parks the caret on each line, a restore-selection step, a "reveal" helper), and keys typed in a find box, filter, rename field or table cell land in the document instead ("⌘F then ⌫ deletes content in the note").
**Discrimination:** headless tests pass because nothing else has focus. In WebKit, `getSelection().collapse(node)` inside a contenteditable moves FOCUS there; restoring the saved anchor (the input's container node) does not give focus back to the `<input>`. With a search match selected, the next ⌫ deletes the match.
**Action:** gate the job on `document.activeElement`: run only when it is `null`, `<body>` / `<html>`, or the editor's own content element (not a field inside a `contenteditable="false"` widget); otherwise reschedule. Check it both when scheduling and when the job starts.

## 55. A stub for the native bridge must parse the message, and never forward what it stubs

**Trigger:** a test replaces `window.webkit.messageHandlers.<name>.postMessage` to catch a side-effecting call (clipboard, Finder, a native menu) before it reaches native.
**Discrimination:** many bridges post `JSON.stringify({ id, type, ...params })`, a STRING. A stub that tests `m.type` sees `undefined`, matches nothing, forwards everything, and the real side effect happens: a Copy-button test can overwrite the user's clipboard that way.
**Action:** `const m = JSON.parse(raw)` first; for the stubbed type, record it and RETURN (never call the original). To fake a native reply to a `call()`, answer through your app's own receive hook, for example `window.__appRecv({ id: m.id, ok: true, data: { … } })` (e.g. the item a native context menu would return).

## 56. Spelling squiggles live on the TEXT NODE, and `spellcheck="false"` is read per line

**Trigger:** you want WebKit's continuous spell check to skip part of a contenteditable (inline code, a token) and the
squiggles stay. **Discrimination:** `spellcheck="false"` on a block element (a whole line) works; on an inline span inside
a checked line it does not, because WebKit checks the paragraph the selection left and marks every misspelling in it
(measured with a selection-parking recheck walk). Swapping the attribute later never clears marks already drawn.
**Action:** marks are attached to the text node, so give that text a NEW element: a framework that re-parents the same
text node into a different element (CodeMirror after a mark's `tagName` changes) clears them; a text node replaced
behind the framework's back also clears them but breaks the framework's view (never do that). Verify with
a picture of the page, not the DOM: markers are not in the DOM.

## 57. Escape key dismissal for WKWebView modals / lightboxes requires both a capture-phase `window` listener and an AppKit `keyCode == 53` bridge, plus `.blur()` on the trigger when closing

- **Trigger:** a modal or lightbox (`#art-lightbox`) opened by clicking an element inside a `WKWebView` fails to close on `Escape` when the web view is not the window's `firstResponder` (or when a focused child swallows bubble-phase key events), or closing the modal leaves the trigger element looking slightly washed out / altered (`:focus-visible`).
- **Discrimination:** a bubble-phase `document.addEventListener("keydown")` only fires when `WKWebView` is `firstResponder` and no inner handler stops propagation. Furthermore, calling `trigger.focus()` on close activates `.linked:focus-visible { filter: brightness(1.06) }` in WebKit even after a mouse click, leaving a CSS filter raster buffer stuck on the trigger element.
- **Action:**
  1. **Capture-phase `window` listener in JS:** attach `window.addEventListener("keydown", (e) => { if (isOpen() && (e.key === "Escape" || e.key === "Esc" || e.keyCode === 27)) { e.preventDefault(); e.stopPropagation(); close(); } }, true)` and focus the dialog container (`tabindex="-1"`) on open.
  2. **AppKit `NSEvent` local monitor fallback:** in `NSEvent.addLocalMonitorForEvents(matching: .keyDown)`, when `e.keyCode == 53` (`Escape`) in the app's window and `win.firstResponder !== webView`, restore `win.makeFirstResponder(webView)` and invoke the page's own Escape handler directly (for example `webView.evaluateJavaScript("closeTopModal()")`).
  3. **Blur the trigger on close:** call `trigger.blur()` instead of `trigger.focus()` when closing a click-triggered lightbox so `:focus-visible` filters never stick to the artwork.

## 58. A HIDDEN window holds every CSS animation at 0, and synthetic pointer events can't be captured

- **Trigger:** a headless check reads an animated value (`getComputedStyle(el).boxShadow`, a custom property driven by
  `@keyframes`) twice and gets the same 0% value, or a drag test with `dispatchEvent(new PointerEvent(...))` does nothing.
- **Discrimination:** the window was behind other apps: `document.visibilityState === "hidden"` and the animation
  reports `playState: "running"` with `currentTime: 0`, so it is frozen, not broken (WebKit throttles occluded pages;
  the same window animated normally once in front). For drags, `setPointerCapture(e.pointerId)` throws
  `InvalidPointerId` for a synthetic event, which aborts a handler that called it first.
- **Action:**
  1. Read `document.visibilityState` before trusting an animated value. To check keyframes in a hidden window, seek:
     `const a = el.getAnimations()[0]; a.currentTime = <ms>; getComputedStyle(el)...`, then `a.play()` to restore.
     Snapshot the peak by pausing at that time (`a.pause()`) before `takeSnapshot`.
  2. Wrap capture in `try { el.setPointerCapture(e.pointerId); } catch (_) {}` so the real drag still captures and a
     dispatched test drag still runs; dispatch pointerdown / pointermove / pointerup on the element itself.
  3. Evals sent to an app's local debug server through `curl -d "{...}"` break on JS regex escapes like `\(` (invalid JSON); send them from a
     Python script with `json.dumps` instead.

## 44. An off-screen probe page has its timers held to ~1 s: test waits are a message-channel yield

*Trigger:* a headless click test (an off-screen WKWebView probe) suddenly
times out or prints nothing, after the test grew by a few steps. *Discrimination:* the page is not slow: an off-screen
window's page gets its `setTimeout`s throttled, so after a couple of seconds every `await sleep(30)` takes about a
second (measured: 13 sections at 0.2 s, 2 s, 10 s, 22 s, 31 s). `WKPreferences.inactiveSchedulingPolicy = .none` did
NOT help. *Action:* when the page renders synchronously, shadow the probe's `sleep` in the test with
`const sleep = () => new Promise((r) => { const c = new MessageChannel(); c.port1.onmessage = () => r(); c.port2.postMessage(0); });`
(31 s → 1.2 s), and let the probe take its time limit from an env var (`WEBPROBE_TIMEOUT`).

## 45. A tooltip helper that sets `position: relative` moves absolutely placed controls

*Trigger:* a `[data-tip] { position: relative }` (or any attribute-selector helper) on a page where some tooltip owner
is ALSO absolutely positioned (the ✕ inside a search field). *Discrimination:* equal specificity, so the later rule wins
and the ✕ joins the flex row: it sat on the field's border, and a hit test still passed. *Action:*
`:where([data-tip]) { position: relative; }` (zero specificity), and a guard that the ✕'s box sits INSIDE the field's.

## 59. An effect that edits a frame document and then calls `measure()` re-runs on every measure

*Trigger:* a Solid `createEffect` marks or rewrites nodes inside an email / preview frame and then re-fits the frame
(`measure()`, any height or scale write); the marks keep being rebuilt, or state set on them (a "current" attribute)
disappears a moment later. *Discrimination:* the effect only meant to depend on its input (the search terms), but
`measure` READS signals (height, scale), and an effect tracks every signal read inside it, so each measure re-runs the
effect, which re-marks, which measures again. *Action:* call the measure untracked, `untrack(measure)`, so the effect
depends only on what it should.

## 60. Anything you hang on nodes INSIDE an iframe dies when the frame reloads

*Trigger:* a "current item" / selection / flag stored as an attribute on elements inside a frame's document (the
current search match) is lost after the conversation finishes loading. *Discrimination:* the frame re-loads when its
full body arrives (hydration), every node in it is new, and the marks are re-made; the attribute was the only record.
*Action:* keep the state in the PARENT as a position or id (`hitIndex`), and re-apply the attribute after every
re-mark (`recountHits`). Never read the state back from the DOM attribute.

## 61. Two async "do X once the page settles" jobs race; the late one undoes the user

*Trigger:* an effect starts a polling job on open ("scroll to the first match once the frames load") and the user's
first keypress is undone a second later. *Discrimination:* opening a search result fires the effect twice (the query
changed AND the selection changed); both jobs poll, and the slower one scrolls back after the user stepped. Seen only
in a log of every scroll with timestamps. *Action:* a serial number per job (only the newest may act) plus a counter
the user's own action bumps (a job started before the user acted gives up).

## 62. Headless probe hygiene for a browser-mock build under real WebKit

*Trigger:* writing or extending a Swift probe that drives the mock app in an off-screen WKWebView. *Discrimination:*
each item below can fail a run on its own; most such failures are the probe, not the app, so read these before
blaming the code. *Action:*
- Steps as `web.callAsyncJavaScript(body, in: .page)` so a step can `await`; wrap each body in
  `try { … } catch (e) { return 'threw: ' + e.message }` so an exception names itself instead of "A JavaScript
  exception occurred".
- `cfg.websiteDataStore = .nonPersistent()`: the mock saves its prefs in localStorage, and a template made by the last
  run changed the next run's results.
- Stub `navigator.clipboard.writeText` before any copy: a mock that "writes the clipboard" writes the Mac's REAL
  pasteboard (so the probe overwrites the user's clipboard; `CFPasteboardSetExpirationDate` in the output is the tell).
- In a Swift `"""` string a JS regex escape needs two backslashes (`/\\s+/`, `/\\?/`); one is a Swift compile error
  that also shows as "cannot convert String to (String, String)" on the step array.
- A bare key in a Gmail-style keymap waits the sequence beat (~350 ms) before it runs: sleep past it.
- Record which binding a key ran (for example `window.__lastAction`, set in the dispatcher) before suspecting the handler.
- Close what earlier steps opened (Settings ate a probe's `n` as typing in its search box), and check the fixture's
  facts (a template WITH a fill-in rightly took the cursor the step expected on another line).
- Write the composer's state through its editor (`.ProseMirror`'s `.editor`), not synthetic `beforeinput` events,
  which WebKit doesn't route for synthetic input.
- A selector for a LIVE popup can also match an inert example of it on a Settings page that shares its class
  (`.suggest-list` matches the Settings example, so a "list is open" step passes with no
  list open). Exclude the example (`.suggest-list:not(.example)`) in every probe selector for a popup.

## 63. Key handlers key off STATE, never `e.target`; element handlers skip keys the app already handled

- **Trigger:** a key works "only sometimes" (Esc leaves a filter on some presses and not others), or one key press does
  two things (in a media app, Space played / paused AND toggled the list item that had focus).
- **Discrimination:** two separate causes, both measured. (1) The Escape branch tested `e.target.id === "pagefilter-input"`:
  after a click focused something else, or when the native shell's key monitor forwarded Esc through a page hook that
  calls the handler with `new KeyboardEvent("keydown", { key: "Escape" })` WITHOUT dispatching it (`e.target` is null),
  the branch never ran. (2) A document-level capture handler ran the app shortcut and `preventDefault()`ed it, and the
  focused element's own `keydown` (`Enter || " "` → activate) still fired, because preventDefault does not stop
  propagation.
- **Action:**
  1. Decide from app state: "is the filter engaged" = has text, OR its field has focus, OR it was opened by its
     shortcut. Clear it, blur it, close it from any focus and from the synthetic forward path.
  2. Element handlers return early on `e.defaultPrevented`, and a list item answers Enter only, never Space when Space
     is a global shortcut.
  3. Test both from a running instance with stubbed writes: focus an item, dispatch the key on IT, and call the page hook
     the native shell uses to forward Esc, then read the state.

## 64. What makes the WebKit graphics process ("<App> Graphics and Media") busy, and how to measure it

- **Trigger:** Activity Monitor shows "<App> Graphics and Media" (`com.apple.WebKit.GPU`) high while the app sits idle,
  the Mac runs hot or freezes, or you add any looping effect to a WKWebView page.
- **Discrimination:** measured on a large window (3840 x 2560 at 50 Hz) with the app idle:
  - Anything that REPAINTS every frame costs about the whole window, whatever the element's size: six small cards
    breathing via `box-shadow` 54%, a conic border turned through `@property --angle` 26%.
  - Moving HUGE layers is just as costly even with `transform` only: four 60vw blurred aurora blobs drifting by
    `transform` cost 58%; removing their `filter: blur` changed nothing (59%); ONE blob alone cost 60%. Small
    opacity / transform loops (a 220px art halo, a pulsing dot, a comet sliding along a 2.5px strip) cost about 0.
  - A tiny canvas (1/8 to 1/32 of the window) redrawn at 10-12 fps and stretched by CSS costs 3-4%; at 30 fps 7%.
  - `ctx.filter = "blur(…)"` on a 2D canvas is IGNORED by this WebKit (the property sticks, nothing blurs): shrink an
    image to a small swatch and stretch it instead.
  - A covered window reports `document.visibilityState === "hidden"` and WebKit stops drawing, but
    `inactiveSchedulingPolicy = .none` keeps every JS timer and canvas loop running: a hidden page still burns CPU.
  - Canvas 2D draws are rasterized in the GPU process, so a `display: none` canvas whose loop keeps drawing still costs.
- **Action:**
  1. Find the app's own helpers by RESPONSIBLE pid (what Activity Monitor uses), never by "newest WebKit process":
     `ctypes.CDLL("/usr/lib/libSystem.B.dylib").responsibility_get_pid_responsible_for_pid(pid)` == the app's pid;
     sample with `top -l 4 -s 3 -pid … -stats pid,cpu` and drop the first sample.
  2. Find the culprit by switching ONE effect off at a time through an injected `<style>` (`display: none`, then
     `animation: none`), 10 s per state, then put it back. Alternate A/B samples: media playback, a content change or the user's own
     clicks swing the baseline by 5-10 points between runs.
  3. Replace the culprit with one of the cheap forms above (a small opacity / transform loop, or a tiny canvas at
     10-12 fps stretched by CSS), and pause everything while unseen (the shell reports
     `NSWindow.didChangeOcclusionStateNotification` to the page).

## 65. A bar pinned with `position: sticky; bottom` inside a PADDED scroller

*Trigger:* you dock a bar (actions, a footer) to the bottom of a scrolling pane with `position: sticky; bottom: …`, and
the scroller has bottom padding (`.pane-body { padding: 4px 34px 34px }`). *Discrimination:* negative offsets
and margins (`bottom: -34px; margin-bottom: -34px`) to cancel the padding left the bar 8–9 px above the pane's edge in
real WebKit, and the gap looks like a layout bug. *Action:* while the bar is there the scroller drops its bottom padding
(`.pane-body:has(.dock-bar) { padding-bottom: 0 }`, WebKit supports `:has`), the bar sticks at `bottom: 0`,
bleeds sideways with `margin: 0 -<side padding>`, and gets a `z-index` over cards that animate (`transform` makes them
stacking contexts). Prove it with the pane made short (`max-height: 420px` on the scroller) so the form really scrolls:
the bar's bottom equals the scroller's bottom at `scrollTop = 0` AND at the end. A pane that happens to fit proves
nothing.

## 66. An off-screen probe's ENTRANCE animation never ends: freeze animations before measuring geometry

*Trigger:* a probe compares two boxes (`getBoundingClientRect`) inside a panel that opens with a transform animation
(`translateY(14px) scale(0.99)` → none). *Discrimination:* the same family as item 58: an off-screen page holds the
animation at its first frame, so the panel stays scaled; `clientHeight` (885) disagreed with the rect's height (876)
and every comparison was off by about 1%. It read as a real 9 px gap. *Action:* before measuring, inject
`*,*::before,*::after{animation:none!important;transition:none!important}` (the same style the snapshot helpers use),
wait a beat, then measure. When `clientHeight` and the rect height differ, a transform is in play: freeze first.

**The probe's own frame must be bigger than what it measures.** *Trigger:*
an `elementFromPoint` hit test near the content's far edge returns `null` or the wrong element in a probe, while the
same control works in the app. *Discrimination:* the app's window sizes itself to the content; the probe's
`WKWebView(frame:)` does not, and a point outside that frame hits nothing (a 996 px card in a 900 px probe read as
"right edge missing"). The rise-in animation left the same card 6 px low, so top-edge hits missed too. *Action:* make
the probe frame wider and taller than the largest content it loads, and set `style.animation = 'none'` on the
animated element before any hit test.

## 67. A native TEXT drag inside the page reaches Tauri's drag-drop layer as a file drag with NO paths

*Trigger:* a "drop files here" zone driven by `getCurrentWebview().onDragDropEvent`, on a page with selectable text or
chips. *Discrimination:* pressing on selected text (an address chip) and moving started WebKit's own text drag; Tauri
reported it as `enter` / `over` with `paths: []`, and a zone lit on any `enter` said "Drop to Attach" for a chip
being moved between fields. *Action:* (1) the zone wakes only when `enter` carried `paths.length > 0` (remember it for
the `over` events that follow); (2) in-page drags are pointer events end to end (`preventDefault` on the element's
`mousedown`, window `mousemove` / `mouseup`, a ghost with `pointer-events: none`, `elementFromPoint` for the target),
plus `-webkit-user-drag: none` and `onDragStart = preventDefault` on the element.

## 68. Two capture listeners on `window`: the one ADDED FIRST runs first, and only `stopImmediatePropagation` stops the other

*Trigger:* a small surface that must own Esc / Enter / ↑↓ while it is open (a type-ahead list, an emoji picker)
in an app whose keymap already listens on `window` in the capture phase. *Discrimination:* `stopPropagation()` in a
window capture listener does NOT stop another listener on the same window target; the keymap still ran and Esc
closed the composer under the list. Adding the surface's listener AFTER the keymap's makes it run second, too late.
*Action:* install the surface's listener BEFORE the keymap installs its own, and call `preventDefault()` +
`stopImmediatePropagation()` for the keys it handles. A listener that can only be added later (a drag that starts
mid-session) cannot win this way: route its Esc through the app's own escape hook instead.

## 69. ⌘Z inside a `contenteditable` island does nothing, and two quick selection writes scroll the page

- **Trigger:** an app keeps its own document history (CodeMirror, ProseMirror, an app undo stack) and also has
  `contenteditable` islands inside the page (table cells, inline fields in a widget); or the page sets the DOM
  selection from script while focus is inside an editable.
- **Discrimination:** (1) WebKit gives each editing host its own undo stack. Content set by script (`textContent`,
  `innerHTML`) records nothing, so ⌘Z inside the island is WebKit's no-op, and the app's history never hears the key
  unless the island forwards it. Edit ▸ Undo through the responder chain hits the same no-op. (2) Setting the selection
  inside a FOCUSED editable makes WebKit scroll it into view synchronously. Write a stale position and then the right
  one in two steps, and the page has already jumped to the first (a jump of 1,076px was measured in a document editor); Chrome often hides
  this.
- **Action:** (1) the island's keydown takes ⌘Z / ⇧⌘Z (and ⌘Y), commits its own pending text, then runs the
  document's undo / redo; never rely on the native undo inside a script-filled editable. (2) Compute the final
  selection first and apply it in ONE update (CodeMirror: `view.dispatch([tr, fixTr])`).

## 70. A synthetic key sent through `window.sendEvent` can land in the WRONG web view or in the app's MENU; `webView.appearance` is the per-view `prefers-color-scheme` switch

- **Trigger:** native code sends a key chord into a web page to drive the site (a mode toggle, a shortcut) with
  `NSEvent.keyEvent` + `window.sendEvent`, or you need one web view dark and another light.
- **Discrimination:** two silent failures, both measured in the logs of a tabbed web-wrapper app. (1) A HIDDEN `WKWebView` (a background
  tab) refuses first responder, so the event goes to whatever view already has focus: the visible tab got two toggles
  and the background tab none. (2) When the page does not consume the key (still loading, a modal's input focused),
  WebKit hands the unhandled event back up the responder chain to the main menu's key equivalents: an app menu item on
  the same chord fired 14 ms later. A guard in the local key monitor does not cover the menu path.
- **Action:** prefer a state the view owns: `webView.appearance = NSAppearance(named: .darkAqua)` makes THAT view's
  `prefers-color-scheme` dark (live, hidden views included), so a site on its "follow system" setting follows per view.
  When a key really must reach the page, dispatch a `KeyboardEvent` inside it with `evaluateJavaScript` (it cannot
  leave the page), and send a native event only to the visible web view of the key window. Any app menu item that
  shares the chord checks the same "my own keystroke, last 1 s" flag as the key monitor.

## 71. An off-screen probe page is never "being looked at": `document.hasFocus()` is false and `visibilityState` is "hidden"

- **Trigger:** a feature waits until the user can SEE it (a toast held while the app is behind, a "came back" notice
  shown on focus, a poll paused while hidden) and you test it in a headless `WKWebView` that is never ordered in.
- **Discrimination:** the feature is right and the probe is not: an unshown window never has focus and its document
  reports `visibilityState === "hidden"`, so the feature waits forever and the step times out ("no toast"). Faking only
  `hasFocus` is not enough when the gate also reads visibility (measured: a held toast stayed held until
  both were faked).
- **Action:** in the probe, before triggering the feature: `document.hasFocus = () => true;
  Object.defineProperty(document, "visibilityState", { get: () => "visible" });`. Keep the real gate in the app (both
  checks, plus a `focus` / `visibilitychange` listener that runs what was held), and say in the probe's comment that the
  look is faked.

## 72. `NSApp.terminate` called inside a `DispatchQueue.main` block hangs an app whose quit waits for its pages

- **Trigger:** code quits the app itself (a "switch to another copy" action, an updater, a "Restart" item) with
  `DispatchQueue.main.async { NSApp.terminate(nil) }` or `asyncAfter`, in an app whose `applicationShouldTerminate`
  answers `.terminateLater` and replies after each `WKWebView` flushes (a `callAsyncJavaScript` save, a
  `DispatchGroup.notify(queue: .main)`, an `asyncAfter` fallback timer).
- **Discrimination:** the app never quits and never beachballs: it keeps answering Apple events (URL hooks) while every
  main-queue block, the flush fallback timer included, stays stuck. `sample <pid> 1` shows `-[NSApplication terminate:]`
  under `_dispatch_main_queue_drain`: the modal wait for the terminate reply runs INSIDE the main-queue block, and a
  serial main queue cannot start the blocks that would send the reply. A later normal quit (Dock, menu, a quit tool)
  also fails, because the first terminate is still pending. `terminate` from a menu action or a run-loop timer is fine.
- **Action:** quit through the run loop, not GCD: `NSApp.perform(#selector(NSApplication.terminate(_:)), with: nil,
  afterDelay: 0.4)` (or straight from the menu action). Never wrap it in `DispatchQueue.main.async`/`asyncAfter`.

## 73. A WKWebView app that runs tools (git, CLIs) from page messages freezes under a burst

- **Trigger:** a `WKScriptMessageHandler` (or anything a page message reaches) runs `Process` work: a `Shell.run`-style
  helper, git status / branch reads, a CLI. Above all when the helper reads stdout with
  `DispatchQueue.global().async { readDataToEndOfFile() }` and then waits (`group.wait()`, a semaphore), or calls
  `waitUntilExit()`.
- **Discrimination:** the app beachballs or ignores URL hooks (`open -g "<scheme>://…"` fails with -1712) after many
  windows ask at once (a store change reloading every window, a test guard opening windows). Two mechanisms, both seen:
  (1) on the MAIN thread, `waitUntilExit` spins the run loop, so WebKit delivers the next page message INSIDE the wait,
  which starts another tool inside the first; (2) even off main, the waits starve the SHARED pool: 80 page calls each
  hold a pool thread waiting for an output read queued on that same pool, every thread is taken, no read ever starts
  (`sample <pid>`: 100+ threads in your shell helper under `__ulock_wait`, main thread idle). Moving calls off main
  fixes (1) only; the app still freezes through (2). Process exit itself is fine
  (`terminationHandler` is delivered on its own queue even with the pool full, measured).
- **Action:**
  - Read a tool's pipes on a `Thread` of its own (`Thread { data = h.readDataToEndOfFile(); done.signal() }.start()`),
    never `DispatchQueue.global()`.
  - Wait for exit with a semaphore set in `terminationHandler` BEFORE `run()`; never `waitUntilExit`.
  - Run page-message work on a bounded `OperationQueue` (e.g. 8), so a burst queues instead of taking every thread.
  - A parallel runner that waits on its items uses its own worker threads, never blocks queued on the pool.
  - Guards: a test that fills the pool (300 blocks on a semaphore) and then runs the helper from a `Thread` (must
    finish within seconds; it hangs on the old code); a test that schedules a main-run-loop `Timer` and checks it did
    NOT fire during a tool run on main; and a live probe that posts 80 page messages during a store change and needs a
    URL-hook answer within 2 s.

## 74. A headless KEY hook must refuse any window that isn't a test window, inside the APP

- **Trigger:** an app test hook that sends a real key press to "the frontmost window" (a `<scheme>://key` URL command, a `sendEvent`
  helper), used by a test that first checks which document is in front.
- **Discrimination:** the check and the key are two separate URL commands; the user (or another window) can come to
  the front in between. The check passes, the user brings their own document forward, and a shortcut meant for a
  scratch document types into the user's real one. An eval can guard itself in the same JS
  run; a key press can't, so the guard has to live where the key is sent.
- **Action:** the native key hook refuses unless the target window is the test's own window, or its document
  AND folder are scratch paths (`/tmp`, `/private/tmp`, `/var/folders`, or none), and writes `refused: …` to its
  `out=` file so the test re-cycles. Guard it with a source test that the check runs before any `NSEvent` is built.
  If the front window keeps changing during a run, the user is in the app: stop driving it.

## 75. An SVG with `<foreignObject>` taints the canvas it is drawn on

- **Trigger:** turning an on-page SVG (a diagram, a chart) into a PNG via `Image` + `<canvas>` + `toDataURL`.
- **Discrimination:** WebKit treats an SVG image containing `<foreignObject>` (HTML labels) as cross-origin content,
  so `toDataURL` throws a SecurityError even though the SVG came from the same page. Page CSS also doesn't travel
  with a serialized SVG, and page web fonts aren't available inside an `<img>`; system fonts are.
- **Action:** make the SVG pure SVG before export (for Mermaid: `htmlLabels: false`), put any style it needs inside the SVG itself, then serialize → `data:image/svg+xml` → `img.decode()` →
  canvas at 2x → PNG. Send the base64 to native for the pasteboard or a save panel (`navigator.clipboard` image
  writes need a secure context and a user gesture).

## 76. `overflow: hidden` on text containers clips `text-shadow` into a rectangular box artifact

- **Trigger:** applying `text-shadow` (for glowing letterforms, laser phosphor, or neon text) to text inside a WebKit view, where the text element or its container has `overflow: hidden` with tight line-height.
- **Discrimination:** WebKit clips the soft feathered blur of `text-shadow` at the element's layout bounding box. Instead of an organic phosphor halo around the glyphs, a visible rectangular glow / highlighter box artifact appears around the line of text.
- **Action:** set `overflow: visible;` on the text element and provide adequate vertical padding (e.g. `padding: 4px 0`) and line-height so the text shadow radiates naturally without hitting bounding box boundaries. If ellipsis truncation is needed, clip on an outer wrapping container that pads beyond the shadow blur radius, never on the immediate text-shadow element.

## 77. `clip-path` clips standard `box-shadow`; use `filter: drop-shadow()` for 3D elevation over dark backdrops

- **Trigger:** creating floating, elevated, or 3D cards with angled chamfers or non-rectangular polygon silhouettes via `clip-path`.
- **Discrimination:** standard CSS `box-shadow` is sliced away by `clip-path` (it is computed on the layout box before the clip, rendering either cut-off or invisible outside the polygon).
- **Action:** apply `filter: drop-shadow(dx dy blur color)` to the clipped element. WebKit computes `filter: drop-shadow()` on the post-clip alpha mask, correctly casting depth and ambient colored glow around the chamfered geometric edges into space.

## 78. A themed right-click menu over a scriptless sandboxed frame: catch the click in AppKit, behind a zone the page reports

- **Trigger:** you want the app's own context menu (themed, app-specific items) when the user right-clicks inside an email or other untrusted HTML that is rendered in a `sandbox` iframe WITHOUT `allow-scripts`.
- **Discrimination:** WebKit delivers no events from such a frame to listeners in the parent page, so a parent `contextmenu` listener never fires there and WebKit's own grey menu opens (Chromium does deliver them, so a browser test passes). Emptying WebKit's menu in `willOpenMenu:withEvent:` is not a safe substitute: whether AppKit still flashes an empty menu is not guaranteed. A parent-DOM right-click (a header, a plain-text body) is the easy case: `contextmenu` + `preventDefault`.
- **Action:**
  1. The page reports a **zone**: the parent can read `iframe.matches(":hover")` even when it gets no events (see the `:hover` polling entries); push `set_context_zone(true/false)` to the native side on CHANGE only.
  2. Swizzle `rightMouseDown:` (and `mouseDown:` with the Control flag) on the web view's own class (`object_getClass(webview)`, `class_replaceMethod`, keep the previous or inherited IMP as the fallback). Inside a zone, do NOT call the original: the event never reaches WebKit, so its menu never opens. Emit the point to that window instead: `locationInWindow` → `convertPoint:fromView:nil`, flip with `isFlipped`, and send the view's width so the page can undo its page zoom (`viewWidth / innerWidth`).
  3. The page turns the point into a target: `document.elementFromPoint` → the frame → `frame.contentDocument.elementFromPoint(x - rect.left, y - rect.top)` (same-origin, `allow-same-origin`), then `closest("a")`, `closest("img")` and the frame's `getSelection()`.
  4. Outside a zone everything goes to WebKit untouched, so editable fields keep the native menu (spelling suggestions, Paste).
  5. A native "Look Up" survives as `showDefinitionForAttributedString:atPoint:` on the web view.
- **Verify:** a headless probe can't produce a real right-click; open the menu through a test hook at a page point, and say that the native catch itself needs one real right-click in the installed app.

## 79. Probing a popup menu off-screen: four traps that look like app bugs

- **Trigger:** an off-screen WKWebView probe opens a context menu or popover and checks its items or what sits on top of it.
- **Discrimination / Action:**
  1. **Saved preferences survive between probe runs** (the page's storage belongs to the file origin, not the staging folder). A step that removes a menu item makes the NEXT run start without it. Restore the state the probe needs first (re-add every hidden item), then change it.
  2. **A menu that closes on scroll closes on the probe's own `scrollIntoView`**: the scroll event arrives a frame later. Scroll, wait about 0.4 s, then open.
  3. **`elementFromPoint` returns null for a point outside the viewport**, so a right-click handler that re-finds its target from the point misses anything below the fold. Use the event's own `target` for page-DOM clicks; keep the point lookup only for the native path, whose point is always on screen.
  4. **A launch overlay that never finishes off-screen** (an entrance animation, see entry 66) sits on top of everything, and `elementFromPoint` returns it. Remove it in the probe before any "is it on top" check; it is not app UI.

## 80. A hover card mounted inside ONE pane is missing everywhere else, and an `inert` frame hands the pointer to its parent

- **Trigger:** "link previews don't work while composing" (or in a second window, a dialog, a popup editor): the hover card works in the reading pane and nowhere else.
- **Discrimination:** two separate gaps, both silent. (1) The card component was rendered INSIDE the reading pane, so a window without that pane (a compose window) has no card at all, and its z-index sat below the composer's backdrop. (2) Its only source was the email frames' `:hover` poll (entry 17), so links in page DOM (a rich editor's anchors: what the user writes, a reply's quote, a signature) were never read. A third surface hides inside: a preview frame marked `inert` (so it can never take focus) never matches `:hover`, but WebKit hit-tests the pointer onto the element BEHIND it: `elementFromPoint` over the frame returns its parent wrapper, so the PAGE receives `pointermove` there.
- **Action:** mount the card once at the app root (every window), above every modal layer, `pointer-events: none`. Feed one signal from several sources, each clearing only its own half: the frame poll, plus page `pointermove` (capture) for `.ProseMirror a[href]`, plus a GEOMETRY lookup for the inert frame (the pointer's point against `a.getClientRects()` in the frame's document; calibrate a `zoom`-shrunk preview with `frame.clientWidth / doc.documentElement.getBoundingClientRect().width`). Clear on a held button (drag-select), `keydown` AND `beforeinput` (an earlier capture listener may stop the keydown), window blur and leaving the page; re-ask on scroll from the last point. Guard: a test that fails if the card is rendered inside the pane again.

## 81. Probing HOVER offscreen: WebKit drops native mouseMoved, and the page is hidden and unfocused

- **Trigger:** an offscreen WKWebView probe (entry 4) must prove a hover feature, and `web.mouseMoved(with:)` produces no `pointermove` at all, even with `acceptsMouseMovedEvents = true` and a `mouseEntered` first (measured). Clicks handed to `mouseDown:` / `mouseUp:` still work (entry 7).
- **Discrimination:** an app gate such as "only while the app is active" also fails offscreen: `document.visibilityState` is `"hidden"` and `document.hasFocus()` is false in a never-shown window, so the feature correctly does nothing and the probe looks like a broken feature.
- **Action:** in the probe page, `document.hasFocus = () => true; Object.defineProperty(document, "visibilityState", {get: () => "visible"})`; then move by `const el = document.elementFromPoint(x, y); el.dispatchEvent(new PointerEvent("pointermove", {clientX: x, clientY: y, bubbles: true}))`. WebKit's own hit-testing still picks the element a real pointer would land on (it is how the inert-frame case of entry 80 was proven), and recording `el` in the output shows it. Expose the published signal (e.g. `window.__hoveredLink()`) so a failure says whether detection or drawing broke.

## 82. A popover placed by its measured size covers its target when its content arrives late

- **Trigger:** a fixed popover placed ABOVE its target by `top = target.top - gap - el.offsetHeight` overlaps the target when its content is already cached (it shows at once, then grows), or after an image loads.
- **Discrimination:** the placement ran while the box held only its first line; in SolidJS the "remeasure" handler was `setFlag(v => v)`, which notifies NOTHING (same value, the signal's `equals` swallows it), so the late growth never re-placed the box. A fresh, uncached hover hides it because the content lands before the dwell timer.
- **Action:** a `createSignal(0, { equals: false })` tick read by the placement effect, bumped by a `ResizeObserver` on the popover itself (and by image `onLoad`); disconnect it on cleanup. Any size change re-places it.

## 83. A WKWebView snapshot's pixels are NOT the page's CSS colors; verify colors from the DOM

- **Trigger:** you verify a theme (or any color) by sampling pixels from `WKWebView.takeSnapshot` (an app's `snapshot`
  URL command) and compare them to the theme file's hex values.
- **Discrimination:** every theme read a shade off its file: Rosé Pine's `#191724` page sampled `#211f30`, Catppuccin
  Mocha `#1e1e2e` sampled `#28293c`, and OLD, known-good themes were off by the same amount, so it is the capture's color
  handling, not the theme. `getComputedStyle` on the same spot returned the file's exact hex. A pixel sample still
  proves the theme APPLIED (the dominant color changes per theme, 63% of the page) — just not the exact value.
- **Action:** prove exact colors with `evaluateJavaScript`: `document.elementFromPoint(x, y)`, walk up to the first
  element whose `backgroundColor` isn't `rgba(0, 0, 0, 0)`, convert to hex, compare to the file (plus
  `getComputedStyle(document.documentElement).colorScheme`). Use pixels only to show the look changed, and always run
  the same check on a theme known to be right first, so a capture shift reads as one.

## 84. A `position: fixed` box with only `left` sizes itself to the room LEFT of the window edge — it creeps, wraps, or hangs off

- **Trigger:** an overlay placed by script (`style.left = …`) that "grows as if typed out", "expands right to left",
  wraps at half the window, or a clamp that "should" keep it on screen and doesn't. Also any new fixed box: a menu, a
  toast, a drag ghost, a hover pill.
- **Discrimination:** a fixed box with `width: auto` and only `left` set shrinks to fit `viewport − left`. Near the
  right edge it is narrow; a clamp that moves it left by that narrow width gives it more room, it widens, re-measures,
  moves again: one step per frame, read as typing (measured: the same URL pill 261 px at the left, 60 px near the right
  edge). A box at `left: 50%; transform: translateX(-50%)` gets half the window and wraps a long toast early. A box
  with both edges set (`inset`, or `left` + `right`) is sized by them and is fine. Second trap: a clamp run ONCE in a
  `queueMicrotask` after the box is shown measures nothing when the box is hidden at that moment (a toolbar that waits
  for mouse-up): `offsetWidth` of a detached or not-yet-rendered node is 0, the clamp lets the stored position through,
  and the box appears half off screen (measured −153 px).
- **Action:** (1) every fixed box's CSS declares its own width: `width: max-content` plus a `max-width` (cap toasts at a
  reading width, e.g. `min(720px, calc(100vw - 32px))`); (2) clamp at RENDER time from the measured width
  (a ResizeObserver feeding a signal, `left = clamp(center, w/2 + 8, innerWidth − w/2 − 8)`), hidden until the width is
  known; (3) guard it with a test that SCANS every CSS rule holding `position: fixed` (never a hand list: the scan
  found 9 boxes a list had missed) and fails on one that sizes itself by neither a width nor both edges; a modifier
  rule counts as sized when its element's base rule is.

## 85. A Google Docs toolbar setting (zoom) has no script call: drive its Closure menu with the exact mouse sequence, unseen

**Trigger:** a webview wrapper must change a Google Docs (or any Closure-library page: Sheets, old Gmail) toolbar value
on load, e.g. "the doc always opens at 200%", and there is no URL parameter, setting or JS API for it (Docs' zoom resets
to 100% every load and has none). **Discrimination:** the obvious script routes fail in ways that LOOK like success:
(a) `input.value = "200%"` + an Enter `KeyboardEvent` on the combo box's `<input>` updates the text but opens the
dropdown and leaves it open on screen; (b) `mousedown, mouseup, click` on the item picks the value but the trailing
`click` re-opens the menu (`aria-expanded="true"`). A bare `.click()` does nothing (Closure listens to mousedown/up).
And a working pick that the user can SEE (the menu flashes, the page jumps 100% → 200%) is still a defect:
the automation should run unseen. **Action:**
1. Find the control by id and wait for it (`#zoomSelect`, its `input` holding a value, `aria-disabled` not `true`),
   polling every 100 ms from a `.atDocumentEnd` user script, main frame only, path-gated to the one doc.
2. Open: `mousedown` + `mouseup` (MouseEvent, `bubbles`, `cancelable`, `view: window`, `button: 0`, clientX/Y at the
   element's center) on `.goog-toolbar-combo-button-dropdown`. Pick: `mouseover` + `mousedown` + `mouseup` on the
   visible `.goog-menuitem` whose `textContent.trim()` is the value. No `click`. The menu closes and the typing focus
   returns to `.docs-texteventtarget-iframe` by itself.
3. Make it invisible: a `<style>` with `.goog-menu { opacity: 0 !important; pointer-events: none !important; }` added
   before step 2 and removed ~150 ms after the pick; a second `<style>` with `.kix-appview-editor { opacity: 0 !important; }`
   from the start until the value is set (+120 ms for the repaint), with a 15 s fail-safe that removes it anyway.
   Measured: the doc showed 1.3 s after launch, 0.8 s after a reload.
4. Expose a function such as `window.__setDocZoom(value)` so a Settings change applies to the open page at once, and re-add the user
   script whenever its baked value changes (`removeAllUserScripts` wipes every script: keep them in ONE installer).
5. Verify unseen: a MutationObserver counting menus that are visible AND `opacity != 0` during a live change must read 0;
   the input reads the value; `document.activeElement` is the text-event iframe.

## 86. `overflow: hidden` can still be scrolled by script: `scrollIntoView` slides a hidden panel SIDEWAYS

*Trigger:* a panel that slides in by `transform` lives in an `overflow: hidden` box, and something inside it calls
`scrollIntoView` (a "scroll to the playing row" on render), or a user says a sidebar "bleeds into the page" / "pushes
past" its own edge, often on one page only. *Discrimination:* `hidden` only hides scrollbars; the box is still a
scroll container, so `scrollIntoView({block: "nearest"})` (its `inline` defaults to `nearest` too) scrolls it
sideways to reach a row that is still off-screen. Measured: `#sidebar.scrollLeft` = 378 for the whole slide, the panel
drew 378 px left of its own box, then snapped back when the transform ended. Only pages whose panel holds
such a list show the problem. *Action:* (1) the clipping box gets `overflow: clip` (it cannot be
scrolled at all; `clip` on one axis with `auto` on the other turns into `hidden`, so use it on boxes that never
scroll); (2) never call `scrollIntoView` in the app: one helper scrolls ONE named scroller up / down only, converting
screen px to the scroller's own when it sits inside a scaled parent; (3) a check that greps the web layer for `.scrollIntoView(` and fails. Measure it in the app: sample
`scrollLeft` of every `overflow: hidden` ancestor and the panel's rect against its box on each frame of the slide.

## 87. A transform transition on a big container flickers when its layer exists only during the transition

*Trigger:* you animate `transform` (scale, translate) on a large container: a page column shrinking beside a sidebar,
a whole view sliding. The user says elements "flicker" while it opens and closes, and a MutationObserver shows the
DOM did not change. *Discrimination:* WebKit gives the container its own compositing layer only while the transition
runs, so every start builds a fresh full-window layer whose tiles paint a beat late (cards blink), and the end tears it
down again. Not a re-render, not a fit loop. *Action:* `will-change: transform` on the container ALWAYS, not only
while animating; measure the idle cost after (in one music app the measured cost did not rise: 8.4% → 8.1%). A check asserts the
computed `will-change` stays `transform` open and closed.

## 88. Inside a scaled container, `getBoundingClientRect` is scaled and `offsetWidth` is not: never mix them

*Trigger:* a layout function measures inside an element that can carry `transform: scale()` (a page column
scaled to fit beside a sidebar): title placement, "does it fit", a seek bar, a scroll-into-view. *Discrimination:* rects come back in
screen px (×0.79 while scaled), `offsetWidth` / `clientWidth` / `scrollTop` in the element's own px. Comparing one to
the other makes "fits" decisions that flip when the scale returns to 1. A ratio of two rects, or two rects compared,
is safe. *Action:* convert with `k = rect.height / el.offsetHeight` (works mid-transition), or compare rects with
rects only. Canvas sizing from the rect (`box.width * dpr`) is fine: it matches the screen pixels.

## 89. A wrapped `<button>` in a baseline-aligned grid draws rows OVER each other

*Trigger:* a label/value grid (`display: grid; align-items: baseline`, labels in one column, values in the other)
whose values are `<button>`s (a clickable name or address), and a report like "the text gets jumbled up" or "lines
overlap", often blamed on a monitor's resolution. *Discrimination:* it is WIDTH, not resolution: it appears only once a
button's text wraps. A `<button>` is always an inline-BLOCK in WebKit (`display: inline` is ignored), and an
inline-block's baseline is its LAST line, so the row's label drops to the wrapped value's second line and WebKit's
baseline track sizing then under-sizes the row: in a mail app's message header, the To row drew 25 px into the From row at a 280 px header.
A probe that only checks "label level with its text" passes, because the label IS level with the (last) line.
*Action:* make the button `display: inline-flex` with ONE child span holding the text (`<button><span>text</span></button>`,
the span `min-width: 0; overflow-wrap: anywhere`): a flex container's baseline is its first item's FIRST line, so the
label sits on line 1 and every row clears the one above. Never `inline-flex` with the text as direct children (each
text run and `<wbr>` becomes its own flex item and stops wrapping). Check it under real WebKit: collect each row's
ink with a `Range` over its contents (`getClientRects()`, min top / max bottom) and fail when a row's top is above the
previous row's bottom; run it at a width where the longest value wraps.

## 90. CSS `-webkit-app-region: drag` does NOTHING in `WKWebView` — frameless windows need a native `NSView` drag strip

*Trigger:* a macOS Swift/AppKit `WKWebView` app with `.fullSizeContentView` and `titlebarAppearsTransparent = true`
where the user cannot grab the top of the window to move it across monitors. Check: `grep -rn 'webkit-app-region' <ui>`
or `WKWebView` covering 100% of `contentView` with no native drag subview.
*Discrimination:* `-webkit-app-region: drag` is Chromium/Electron-only; WebKit ignores it silently. `WKWebView` also
returns `mouseDownCanMoveWindow == false`, so `window.isMovableByWindowBackground = true` is a no-op anywhere the
web view covers the window. Relying on a JS `WKScriptMessageHandler` alone to call `window.performDrag(with:)` can
also race `NSApp.currentEvent` across the XPC hop unless `WKWebView.mouseDown(with:)` caches the real `NSEvent`.
*Action:* (1) pin a transparent native `WindowDragStripView: NSView` (`height = 34pt` or `12pt` when floating controls sit at `top: 14px`, `mouseDownCanMoveWindow = true`,
`acceptsFirstMouse = true`, `mouseDown` calling `window?.performDrag(with: event)` and double-click `performZoom`)
above the `WKWebView` across the top edge; (2) leave trailing/leading clearances (`trailingAnchor ... constant: -108`) or keep `height` above `top: 14px` whenever persistent upper-left/upper-right buttons sit inside that `34pt` band so native drag capture never swallows web button clicks (if a hidden Home toolbar reveals on top-edge hover, attach an `NSTrackingArea` to
the drag strip to forward hover state); (3) cache `lastMouseDownEvent` in the `WKWebView` subclass so empty-canvas
drags from JS can also invoke `performDrag`; (4) add a static check to the project's tests that
`mouseDownCanMoveWindow` and `performDrag` are still there.

## 91. Update card state in place around embedded `<iframe id="...">` players — never re-render `innerHTML`

*Trigger:* toggling a button or badge inside a card that also hosts a playing YouTube or media `<iframe id="...">`
(such as saving/unsaving a title on a Results spotlight card). Check: `renderSpotlight()` / `innerHTML = ...` called from
inside an action handler like `toggleSaveItem`.
*Discrimination:* resetting the outer container's `innerHTML` tears down and recreates the `<iframe>` in WebKit, causing
active video playback to pause and restart from `0:00` every time a state pill or icon toggles.
*Action:* (1) give the button, perimeter card, and saved badge explicit IDs or classes (`.is-saved-spot`, `#spotSavedBadge`,
`#spotSaveBtn`) and toggle attributes/classes in place inside the action handler while updating any list rows separately;
(2) animate any perimeter highlight with compositor-only `opacity` on a `::before` pseudo-element (never looping `box-shadow`
repaints); (3) add a static check that fails if the toggle handler calls the full container renderer.

## 92. Embedded `<iframe>` media keeps playing behind hidden views or closed windows — unload on hide, stop on `windowWillClose`

*Trigger:* a web UI inside `WKWebView` hides a results/player view (`hidden = true` / `display: none`) on navigation back Home or into a loading state, or closes a window (`isReleasedWhenClosed = false`), and the user still hears embedded YouTube/media audio playing off-screen.
*Discrimination:* flipping a JS state flag (`trailerPlaying = false`) or hiding an ancestor element with `display: none` does NOT stop an embedded `<iframe id="ytIframe">` in WebKit — the player stays mounted and keeps streaming audio. Likewise, AppKit windows with `isReleasedWhenClosed = false` keep `WKWebView` alive after `⌘W` / red-close.
*Action:* (1) in `stopTrailer()`, send `pauseVideo`/`stopVideo`, set `frame.src = "about:blank"`, call `frame.remove()`, and clear the spotlight container when leaving Results or entering loading; (2) gate playback (`renderSpotlight()`, `syncMotionState()`, and `onReady`/`onStateChange` message listeners) on an explicit visibility predicate (`isTrailerVisibleOnScreen()` checking active view, `!hidden`, `!modalBlocking`, `windowVisible`, `!document.hidden`); (3) conform the window controller to `NSWindowDelegate` (`windowWillClose` → dispatch `stopTrailer`; `windowDidMiniaturize`/occlusion → dispatch `windowVisibility`); (4) add a static check that `frame.src = "about:blank"`, `frame.remove()`, the visibility predicate, and `windowWillClose` are all still in place.

## 93. Forcing `spellcheck="true"` activates `-webkit-text-stroke: 5px transparent` and makes misspelled letters disappear inside `::spelling-error`

*Trigger:* WebKit continuous spellcheck shows the red dotted underline, yet the misspelled word's text is completely invisible while properly spelled words beside it render normally.
*Discrimination:* not a foreground-equals-background CSS color bug (the letters vanish even over distinct callout backgrounds, and disappear only when underlined as misspelled). Sites that disable spellcheck by default (like Notion) sometimes pair `:where([data-content-editable-leaf][contenteditable=true][spellcheck=true]) { -webkit-text-stroke: 5px transparent; }` in their stylesheet; forcing `spellcheck="true"` via JS activates that rule, and on macOS 26 WebKit the `::spelling-error` paint pass drops the glyph fill when `-webkit-text-stroke` is non-zero.
*Action:* (1) inject a persistent `<style>` alongside the spellcheck script setting `[data-content-editable-leaf][contenteditable="true"][spellcheck="true"], [data-content-editable-leaf] { -webkit-text-stroke: 0 !important; }`; (2) guard computed `getComputedStyle(el).webkitTextStrokeWidth === "0px"` in an off-screen `WKWebView` test.

## 94. A standalone test binary must never instantiate a settings singleton (such as `ThemeManager.shared`) against live Application Support files

*Trigger:* a standalone test binary compiled by `swiftc` (without the host app's bundle ID) calls a singleton such as `ThemeManager.shared` to test CSS parsing or theme helpers.
*Discrimination:* without the host app's bundle ID, `UserDefaults.standard` misses custom folder overrides (such as a shared `Themes/` folder), so `ThemeManager.shared.init()` scans the empty fallback folder, prunes every override-only theme, and overwrites the live `~/Library/Application Support/<App>/themes.json` manifest — silently wiping the user's active theme and UUIDs on the next launch.
*Action:* keep pure CSS/parsing helpers (like a `cleanThemeCSS` function) `static` so guard tests call them without instantiating `.shared` or touching live Application Support state.

## 95. A tooltip inside a Settings card is cut off by a docked bar: draw it in the page's TOP layer

*Trigger:* an ⓘ help tooltip, popover or menu is a child of a card in a scrolling pane, and something else is pinned
over that pane (a `position: sticky` action bar, item 65; a sticky header). *Discrimination:* raising the tooltip's
`z-index` does nothing: a card with `transform` (a finished entrance animation keeps `translateY(0)`) is its own
stacking context, so its children can never paint above the bar. A CSS `:hover` tooltip clipped by its own card
has the same fix. *Action:* (1) render it through a `Portal` at the document root,
`position: fixed`, a z-index above every bar and panel; (2) place it from its MEASURED box after render (`offsetHeight`;
flip above when there is no room below; clamp sideways to the window); (3) open it by STATE (a signal set on
`mouseenter` / `focus`, cleared on `mouseleave` / `blur` / Esc), never CSS `:hover`, so an off-screen probe can open it
by dispatching `mouseenter`; (4) lines are blocks that wrap (`max-width: min(340px, 100vw - 16px)`), never flex. Guard:
a test that fails on a `role="tooltip"` outside a `<Portal>`; a probe that scrolls the row under the bar, opens the
tooltip and asks `elementFromPoint` at all four corners for the tooltip (set `pointer-events: auto` on it for the
check).

## 96. A list under the caret runs off the window when it is placed by a guessed height

*Trigger:* a suggestion list anchored to the text caret (emoji `:name`, template `;word`, mentions) decides "below or
above" from a constant like `const ROOM = 260`. *Discrimination:* the guess is wrong whenever rows wrap or the list is
long, and it shows only near the window's bottom edge at a small window.
*Action:* place it in an effect AFTER it renders, from its real `offsetHeight` (one shared helper:
`suggestTop(caretRect, height, viewH)`: below when it fits, else above, else the side
with more room, clamped); cap `max-height: calc(100vh - 16px)` with `overflow-y: auto`, and scroll the active row into
view on ↑/↓. Guard: a test that fails when a caret list has a `const ROOM` or skips the helper.

## 97. Native macOS image drag-and-drop into `WKWebView` (file promises & floating screenshot overlays)

*Trigger:* dragging an image straight from a floating screenshot overlay (the thumbnail some screenshot apps show after a capture) or Finder promise source into a `WKWebView` editor inserts raw filename text, drops nothing, or silently ignores the drop even though HTML5 `paste` works.
*Discrimination:* WebKit's built-in drag handler recognizes plain files and HTML payloads, not `NSFilePromiseReceiver` promises (used by floating macOS screenshot overlays that generate the file only on drop) or arbitrary raw image pasteboard representations. Replacing `registeredDraggedTypes` wholesale breaks WebKit's own text/link drops.
*Action:*
1. On the `WKWebView` subclass, **append** `NSFilePromiseReceiver.readableDraggedTypes` plus `[.fileURL, .png, .tiff]` and image `UTType`s (JPEG, WebP, HEIC) onto the existing `registeredDraggedTypes` — never overwrite WebKit's defaults.
2. In `draggingEntered` / `draggingUpdated`, return `.copy` when the pasteboard carries a file promise, image file URL, or raw image bytes; otherwise call `super`.
3. In `performDragOperation`:
   - Handle **file URLs** with image extensions directly.
   - Fulfill **`NSFilePromiseReceiver`** items asynchronously into a temporary directory before passing paths to the native save handler (note: some screenshot apps deliver the image only once `receivePromisedFiles(atDestination:)` runs).
   - Fall back to **raw image bytes** (PNG, JPEG, WebP, HEIC, GIF, TIFF) from the pasteboard.
   - Convert drop coordinates with `y = bounds.height - local.y` so the web layer places the embed at the real drop line.
4. Transcode TIFF/BMP payloads to PNG via `NSBitmapImageRep` (remember `import AppKit` in pure-Foundation service files) before saving attachments.
5. Pass saved `(name, path)` back to the web UI through the bridge so the editor registers the asset immediately and inserts the embed without waiting for FSEvents.

## 98. Spawning a window + `WKWebView` synchronously inside a local `.keyDown` monitor causes runaway window storms

*Trigger:* pressing a New Window shortcut (or an automation tool that simulates the keystroke) opens dozens of duplicate windows non-stop until the user switches apps or quits.
*Discrimination:* not recursion inside the app's window creator — logs show a new window created every ~70–300 ms, stopping the instant another app activates. Creating an `NSWindow` + `WKWebView` synchronously inside `NSEvent.addLocalMonitorForEvents(matching: .keyDown)` blocks the main thread for ~80–300 ms per event; without an `event.isARepeat` guard or cooldown, queued repeat events pile up faster than the main thread can drain them. Passing repeats through (`return event`) does NOT stop the storm if a menu item shares the same `keyEquivalent`, because AppKit's `performKeyEquivalent:` fires the menu action anyway.
*Action:*
1. Swallow repeats for window/tab-spawning shortcuts (`if event?.isARepeat != true { … }` while still returning `nil` from the local key monitor).
2. Defer window creation out of the key monitor onto the next runloop turn (`DispatchQueue.main.async`) so the key monitor returns immediately.
3. Enforce a short cooldown (~0.35 s) in the shared window-creation entry point (covering both shortcut and menu paths) and log the source.
4. Add a regression test that fails when the repeat check, the deferral or the cooldown is missing.

## 99. Swapping a `contentEditable` element's DOM on `focus` lets WebKit overwrite the caret on click release

*Trigger:* clicking rendered rich text inside a `contentEditable` cell (e.g. a Markdown table cell that swaps formatted HTML for raw Markdown on focus) lands accurately on short standalone tokens but jumps backwards into raw syntax/URLs when clicking plain text AFTER a link, wikilink, inline code, or bold span.
*Discrimination:* computing the mapped raw offset on `mousedown` and setting the DOM `Selection` inside `focus` (even with a `queueMicrotask` re-apply) is still beaten by WebKit's native mouse selection pass when the button releases, which hit-tests the click's X coordinate against the newly-swapped raw string.
*Action:* on single-click entry (`!isEditing && !e.shiftKey && e.detail <= 1`), call `e.preventDefault()` in the element's `mousedown` handler (omit `stopPropagation()` if ancestor drag-select listeners still need `mousedown`), swap `textContent` to the raw string, call `el.focus({ preventScroll: true })`, and set the mapped `Range` synchronously.
Guard: WebKit E2E click test on mixed text after a long Markdown link, wikilink alias, inline code, and bold/italic spans.

## 100. Synchronous DOM writes inside `ResizeObserver` trigger WebKit loop errors when hidden elements re-appear

*Trigger:* expanding a collapsed section (e.g. a collapsible heading in a preview or editor pane) that contains an observed `<table>` emits `ResizeObserver loop completed with undelivered notifications.` in WebKit.
*Discrimination:* the observer works cleanly on initial mount; the loop fires only when toggling `hidden` (0×0 → real dimensions) causes the callback to mutate sibling overlay/resizer heights synchronously in the same resize pass.
*Action:* debounce/defer layout mutations inside the `ResizeObserver` callback with `setTimeout(..., 0)` (not `requestAnimationFrame`, which pauses in occluded macOS windows) and check `el.isConnected` before writing styles.
Guard: WebKit E2E test toggling collapse/expand on a heading containing a table with zero page errors.

## 101. Serving enclosing-vault attachments via a separate `WKURLSchemeHandler` namespace when a subfolder is open

*Trigger:* opening a subfolder inside a note vault (e.g. a subfolder whose notes embed `![[screenshot.png]]` stored in a sibling `Attachments/` folder) renders broken embeds or text chips even though opening the vault root renders them.
*Discrimination:* the file tree and `WKURLSchemeHandler` namespace (`vault/<path>`) are both rooted at the open subfolder, so sibling vault folders are neither indexed nor servable, and saving a pasted image misses the attachment folder set in the vault root's config file.
*Action:*
1. Add a separate scheme namespace (e.g. `enclosing/<path>`) on `WKURLSchemeHandler` rooted at the enclosing vault root (found by walking up the path until a folder holds the vault's config folder or marker file), with a strict `file.path.hasPrefix(basePath + "/") || file.path == basePath` traversal check.
2. Index enclosing-vault assets separately from the sidebar `tree` so the sidebar stays focused on the open subfolder while embed resolution resolves bare names, vault-relative paths, and `../` paths (preferring local folder files on a tie).
3. Read the attachment folder setting from the enclosing vault root's config when saving pasted/dropped attachments, and return a path marked for that namespace (e.g. an `enclosing:` prefix) so newly saved images render immediately.
Guard: unit tests covering asset listing and attachment saving from a subfolder, `WKURLSchemeHandler` 200/404 traversal checks, and live/preview embed resolution.

## 102. Reading state INSIDE a cross-origin embedded player: a user script in every frame, and a message out

*Trigger:* the page embeds another site's player (`<iframe src="https://www.youtube.com/embed/…">`) and needs a fact the
embed's own message API doesn't send.
*Discrimination:* the page can't read that frame (cross-origin), and `evaluateJavaScript` runs in the main frame only. The
embed's messages can also say "playing" before the frame holds its full answer, so an early read gives a false "nothing there".
*Action:*
1. `WKUserScript(source:, injectionTime: .atDocumentEnd, forMainFrameOnly: false)`, added before the first load; the
   script returns at once unless `window.top !== window` and the host and path are the ones it is for.
2. It only reads, then tells the page with `window.parent.postMessage(…, location.ancestorOrigins[0])`. Poll every
   100 ms until the full answer is there, then stop and keep a `MutationObserver` for later changes.
3. The page trusts a message only when `event.source` is that iframe's `contentWindow`, and treats silence as its own
   answer (a timeout), never as a yes.
4. Test both ways: a planted positive that must be caught, and a run on the real site kept apart from the normal tests.

## 103. `position: sticky` that never sticks, and what a sticky filter bar needs

*Trigger:* a toolbar or filter area above a long list should stay in view while the list scrolls with the page.
*Discrimination:* the rule is there and nothing happens, with no warning: ANY ancestor with `overflow: hidden` (the
usual way to clip a card's rounded corners) becomes its scroller. Once it sticks, four more things break quietly: rows
show through the rounded corners, arrow keys select rows hidden behind the bar, filtering while scrolled leaves an
empty view, and a short window has no room for rows at all.
*Action:*
1. Take `overflow` off every ancestor; draw the rounded panel in the bar's own `::before`, with a solid background behind it.
2. One CSS variable for the sticky start, set from the measured height above it (a `ResizeObserver`); no `transition` on
   `top` when the list already glides, or the bar moves twice.
3. Measure the room left: whole area sticks, else only the filter box (`display: contents` on the wrapper lets one child
   stick by itself), else nothing. Keep at least one whole row visible.
4. Keyboard selection scrolls a row clear of the bar; typing in the filter scrolls back to the first row.
5. Tests: `elementFromPoint` at the corners and in the gap, ↑ / ↓ through the list while scrolled, the smallest window.
   Off-screen WebKit never advances `element.animate()`, so finish it first: `document.getAnimations().forEach((a) => a.finish())`.

## 104. "Pause all motion while covered" with a near-zero duration leaves changes half done

*Trigger:* a stylesheet pauses motion in a covered or hidden window with `* { transition-duration: 0.01ms; animation-duration: 0.01ms }`.
*Discrimination:* that trick works for a VISIBLE page. A covered one never draws the frame that ends the transition, so
a class changed meanwhile keeps its old look (a panel half faded) until the window shows again; it reads as a state bug.
*Action:* `transition: none` (and `animation-play-state: paused` for loops) under the paused class, and skip any
scripted glide while it is on. Guard: a test that fails when the paused rule holds a duration.

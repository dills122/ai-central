# Swift And macOS Steering

## Scope And Enforcement

Use this guidance for Swift and SwiftUI code that targets macOS under `{{SWIFT_ROOT}}`.

Repository-specific instructions and closer-scoped steering take precedence. Replace every
placeholder before enforcing this file.

The words **must**, **do not**, and **never** describe default requirements. Exceptions require a
documented reason, narrow scope, and a regression guard. Do not relax compiler, concurrency, test,
accessibility, or dependency gates merely to make a change pass.

Label claims about platform behavior: **[verified]** when read in Apple's documentation or measured,
**[inferred]** when reasoned from code or a known pattern, **[unverified]** when nobody has checked.
Do not rely on an unverified claim without checking it first.

## Toolchain And Package Layout

- Declare the Swift tools version, language mode, and minimum macOS deployment target explicitly in
  the package manifest or project settings.
- Do not raise the tools version, language mode, or deployment target inside a feature change. Each
  is its own reviewed item.
- Guard APIs newer than the deployment target with `#available` and provide a fallback.
- Split the package into layers with one-way dependencies: a core library with models, clients, and
  business rules; shared UI components; per-screen modules; and a thin app target that composes
  them.
- The core library must not import SwiftUI or AppKit. Screens may depend on core and shared UI but
  not on each other unless the manifest lists the dependency deliberately.
- Default to `internal`; use `public` only where another target needs the symbol, and `private` for
  helpers. Use `final` on classes, `struct` and `enum` for values, and one main type per file.

## Concurrency And Isolation

- Build with Swift 6 strict concurrency. Do not downgrade the language mode or disable checking to
  land a change.
- Mark every view-facing model `@MainActor` and `@Observable`. Do not use `ObservableObject` or
  `@Published` in new code.
- Give one `actor` ownership of each connection, cache, or pending-request table. Keep its state
  private and expose small `async` methods.
- Everything that crosses an isolation boundary must be `Sendable`. Prefer value types and state the
  requirement in generic signatures.
- Use structured concurrency (`async let`, task groups) for fan-out inside one function.
- Store long-lived `Task`s in an owner, cancel them in one place, check cancellation in loops, and
  capture `[weak self]` in tasks that outlive the call.
- Restartable or debounced tasks need a generation counter or equivalent so a cancelled task that
  wakes late cannot finish its replacement.
- Do not use `DispatchQueue`, completion handlers, or `Task.sleep` to wait for something to become
  ready in new code. Await a named event, stream element, or continuation. A wait for elapsed time
  goes through an injected clock or sleeper.
- Do not hold a lock across an `await`. Do not use `Task.detached` to leave the main actor by
  reflex; mark the work `nonisolated` or move it into an actor.
- `@unchecked Sendable` and `nonisolated(unsafe)` are escape hatches. Each use needs a one-line
  comment naming exactly what protects the state, and a reviewer must be able to check that claim.
  Do not let the count grow; prefer an actor when call sites already `await`.

## SwiftUI Structure

- Keep three things apart: the data from the core library, a pure presentation type that turns it
  into the words and numbers a screen shows, and the SwiftUI view. The view only draws; it never
  performs I/O or calls a service directly.
- A presentation type is pure: the same input gives the same text, so a test can pin it.
- Put behavior, enablement rules, sorting, and filtering in the model or a pure type so tests run
  without drawing a view.
- Own state with `@State` in the view or app root that creates it, share it with `@Observable`
  models, bind into a model with `@Bindable`, and read system values with `@Environment`.
- Make model state `public private(set)` or `private(set)` and change it only through methods. Mark
  collaborators the view must not react to `@ObservationIgnored`.
- `body` must be a pure function of state: no I/O, no task started per evaluation, and no date or
  random reads that change the result. Start work from `.task`, `.onChange`, or a model method.
- Coalesce bursts of change notifications before they reach a view, and treat notifications as
  hints to re-read rather than as data to apply.
- Give `ForEach` and `Table` stable identity from the data's own id. Never use an array index or a
  fresh `UUID()` per refresh; selection and scroll position reset when identity changes.
- Stay in SwiftUI unless it cannot do the job. Wrap AppKit behind a small protocol with a fake, and
  justify `NSViewRepresentable` with a missing control, text behavior SwiftUI cannot provide, or a
  measured need, never a style preference. Do not search `NSApp.windows` for "the" window; track
  your own windows by identity.
- Keep one sheet shell for confirmations and do not stack sheets. Prefer a menu command over
  `onKeyPress` for anything with an effect.

## Keyboard, Focus, And Destructive Actions

- Everything must work from the keyboard. Every command is reachable from a menu, and a menu item
  that cannot act is disabled rather than allowed to run and fail.
- Use standard shortcuts only for their standard meanings, such as Settings, Quit, Close, Find, and
  Refresh. Declare shortcuts once in a table, build menus from it, and test it for duplicates.
- Escape cancels. A destructive button never answers Return and is never the default action.
- A key equivalent that deletes or removes anything is prohibited unless it provably cannot fire
  from a text field, a non-removable row, or stale focus. Menus can claim keys before a focused text
  field sees them. Prefer a disabled-unless-valid menu item without a shortcut.
- Do not read `@FocusState` to decide whether a destructive action is safe; it goes stale after a
  screen change. Drive focus requests from model state with a changing value, such as a counter,
  not a Bool that may already be true.
- A destructive control's accessibility label says what it removes. When an action cannot be undone,
  say so, show a preview of what will change, and require a deliberate confirmation.

## Errors, Text, And Accessibility

- A person must never see an error code, a type name, or `"\(error)"`. Screen text says what
  happened, what it means, and what to do, in plain words.
- Model failures as typed values and map them to words in one place. Keep raw descriptions for logs
  and tests.
- When a refresh fails, keep the previous good data on screen and say the data may be out of date.
  Never blank a screen because one read failed.
- Say what is measured, what is estimated, and what is unknown. Show missing data as missing, never
  as zero. Do not use claims such as "protected" or "safe" for anything unproven.
- Use semantic and system colors, text styles, and a shared spacing scale from one tokens file. Do
  not use fixed point sizes or raw colors for text.
- A status is never color alone: always words, plus a symbol for any color. Reserve red for errors.
- Every control has a label VoiceOver can read; icon-only buttons have `.accessibilityLabel` and
  `.help`; decorative images are `accessibilityHidden(true)`; groups that read as one thing are
  combined.
- Respect Reduce Motion, Increase Contrast, and light and dark appearance. Keep hit targets large
  enough to click comfortably.

## UI Process

- Keep UI bare bones, built from stock controls, until the project owner approves a design. Do not
  invent custom styling, branding, or layout systems beforehand.
- Write a short design note or mockup before building a new screen, and get it reviewed.
- Build and review one stage at a time. Each stage ends with an owner click-check script listing
  what only a person on a real Mac can confirm.
- Mark behavior nobody has seen on a real Mac as "[unverified] on a real Mac" in code comments,
  documentation, and the change description. Do not write "should work".
- Offscreen renders catch layout bugs but cannot draw AppKit chrome such as sidebars and toolbars,
  hover and focus states, key-window appearance, or accessibility settings. They never prove that
  something "looks right".

## Resources, Persistence, And Logging

- Look in `Bundle.main.resourceURL` first and touch `Bundle.module` only when that misses; the
  generated accessor can call `fatalError` inside a packaged app. Make every resource lookup
  optional with a fallback, such as a system symbol.
- Keep small preferences in `UserDefaults` behind a protocol with an in-memory twin and constant
  keys. Do not store user file paths or secrets there.
- Put application files under `~/Library/Application Support/{{APP_NAME}}`, never inside a user's
  project or ad hoc dotfolders.
- Use `Logger` with a subsystem and category. Interpolated values are private by default; mark a
  value public only when it holds nothing private. Never log secrets, environment variables, or
  user content.

## Dependencies And Style

- Prefer no third-party packages; Apple frameworks and a small amount of project code usually
  suffice. A new package needs a stated reason, a license and maintenance check, a review of what it
  pulls in, an exact version or revision, a committed `Package.resolved`, and an owner decision.
- Put a dependency behind a protocol so it can be removed. It must not phone home.
- Add no entitlement, permission request, signing, or network call without an owner decision.
- Use four-space indentation and follow one formatter configuration once the project adopts one.
  Write `///` documentation on public types and methods that says why, not what.
- Do not use force unwraps, `try!`, or `fatalError` in app code; use `guard let` with a plain-words
  fallback.

## Pitfalls

- A destructive shortcut that collides with text editing keeps growing new guard cases; use a menu
  item with no shortcut instead.
- A wall-clock test passes locally and fails on a loaded runner; inject the clock.
- A cancelled task that wakes late can mark its replacement finished.
- `Bundle.module` crashes a packaged app when the resource bundle is not where SwiftPM expects it.
- An app started from the Dock has a minimal `PATH`; probing its own environment says nothing about
  the user's shell, so say whose environment was read.
- Offscreen pictures do not show the sidebar or toolbar; do not judge them from images.

## Testing And Quality Gates

- Write the failing test first and compare against a written expectation or reference, not against
  what the code currently does. Never weaken, skip, or delete a test to get green.
- XCTest and Swift Testing are both acceptable; follow what the package already uses and do not mix
  them within one file.
- Test models with fakes behind protocols for every system touchpoint, including login items,
  launch services, activation policy, defaults, the file system, and network or service clients.
- Test presentation types as pure functions, and snapshot their text so a changed sentence changes a
  reviewed file in the same change.
- Inject a clock or sleeper wherever delay matters. Tests never sleep for wall-clock time or assert
  on elapsed time; drive a manual sleeper and a gate instead.
- Cover normal paths and refusal paths, including a failed read that keeps the previous data.
- Tests must never touch the real home directory, login items, Dock policy, live services, or a
  real user repository. Use disposable temporary directories, a temporary `HOME`, and
  `UserDefaults(suiteName:)` or an in-memory store, and made-up names. Add a guard test when a type
  must never be constructed under test.
- Run strict concurrency checking and treat warnings as errors for project-owned code.
- A test that cannot pass is a stop and a report, not a skip.

## Before A UI Change

Tick every line in the change description. A line nobody can verify is written as "[unverified] on a
real Mac", never ticked.

- [ ] Behavior is in a model or presentation type with a test written first; views only draw.
- [ ] No destructive key equivalent; destructive buttons name what they remove and never answer
  Return.
- [ ] Strings are plain words; unknown and estimated values say so.
- [ ] No status is color alone; text and spacing use shared tokens; red is only for errors.
- [ ] Every control has an accessibility label; decorative images are hidden; a keyboard path exists.
- [ ] Light and dark were checked, and what offscreen renders cannot show is written down.
- [ ] No wall-clock sleeps in tests; time is injected.
- [ ] No test touches the real machine; fixtures use made-up names.
- [ ] Each new `@unchecked Sendable` or `nonisolated(unsafe)` has a comment naming its protection.
- [ ] No `Bundle.module` without the `Bundle.main` check first.
- [ ] No new dependency, entitlement, or CI change without an owner decision.
- [ ] The design was approved, and a click-check step exists for anything only a real Mac can show.

## Verification

Run the smallest relevant checks first, then the complete gate:

```sh
{{SWIFT_BUILD_COMMAND}}
{{SWIFT_TEST_COMMAND}}
{{SWIFT_FORMAT_CHECK_COMMAND}}
{{SWIFT_STRICT_CONCURRENCY_COMMAND}}
```

Report exact commands and results. If a check cannot run, state why and what risk remains; list
macOS-only checks and anything not seen on a real Mac as such.

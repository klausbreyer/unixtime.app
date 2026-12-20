# unixtime.app

Follow [WORKFLOW.md](WORKFLOW.md) in this repository. This file adds
unixtime.app product rules, traps and local overrides.

unixtime.app converts Unix timestamps inside text, API responses and lists.
Plain JavaScript, HTML and SCSS built as a static PWA by Parcel (no server,
database or accounts). Note: `readme.md` still mentions Yarn, but npm +
`package-lock.json` is the real workflow.

## Workflow overrides

- **Tests:** No test suite exists yet. Add a small focused test setup only when
  behavior needs automated coverage (never add a framework for docs-only edits).
- **Versioning:** Bump `package.json` and `package-lock.json` together based on
  `main` for releases. *(Candidate to simplify or migrate to CI tags.)*
- **Visual QA:** Phone first, desktop second. Check both browser tab and
  installed PWA (offline, cache updates).

## What makes unixtime.app special?

- **Local only:** Never send pasted text or API responses to a server.
- **Tiny footprint:** Weigh every dependency and kilobyte; no framework or
  backend without a concrete need.
- **Preserve input text:** Conversion and highlighting belong in the output
  only; treat pasted content as untrusted text (never executable HTML).
- **Explicit timestamp semantics:** Seconds, milliseconds and minimum year stay
  explicit. Date formatting uses browser local timezone and `en` locale; never
  change this as a side effect.
- **Consistent PWA:** Keep browser app and installed app aligned across offline
  use and asset/service-worker updates.
- **Dense dark UI:** True black (`#000`), white primary text, minimal copy, no
  decorative cards/pills/subtitles or continuously repainting animations.

## Ways to hurt yourself

1. **Production deploy:** Pushing to `main` deploys directly to bunny.net
   (`unixtime-app`).
2. **Bundled vendor code:** Never hand-edit minified code under
   `src/lib/highlight.js-11.5.1/`.
3. **PWA state bleed:** Use isolated browser profiles for PWA/service-worker
   tests and clear storage/caches you created.

## Hit every surface

Walk this list before finishing a change and state which entries applied:

- **Conversion:** Seconds, milliseconds, minimum year, repeated timestamps,
  plain text, JSON, input without timestamps and out-of-range values.
- **Input and output:** Preserve formatting, prevent XSS/HTML injection, verify
  conversion and syntax highlighting together.
- **Settings:** Fresh storage, saved preferences, edits after typing; welcome
  example follows settings without overwriting user input.
- **Dates:** Threshold boundaries and explicit local timezone assumptions.
- **Reverse states:** Switching settings back, clearing input, returning from
  offline.
- **Browser and installed app:** First install, existing install update, cached
  assets and offline navigation.
- **Phone and desktop:** Judge together, phone first.
- **Docs:** Update `readme.md` for setup, command, behavior or deploy changes.

## Domain terms

Use consistent names in code and UI: **input**, **output**, **timestamp**,
**seconds**, **milliseconds**, **minimum year**.

# Contributing

This is a small, dependency-free project — one HTML file with inline CSS and
JS — so the workflow is intentionally simple.

## Making a change

1. Fork/clone the repo.
2. Edit [`index.html`](index.html) directly — there's no build step.
3. Test in a browser (see below).
4. Open a pull request describing the change and why it's needed.

## Testing locally

Because the app uses `fetch`-free, dependency-free vanilla JS, the fastest
loop is just opening the file:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
```

Or serve it (recommended if your browser restricts `file://` scripts):

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

Check, at minimum:

- The default calculation (`10:30 AM` + `30 minutes`, Eastern) still yields
  `11:00 AM`.
- A DST-crossing example (e.g. the second Sunday in March, US zones) shows
  the correct result and the DST note.
- Both light and dark OS themes render legibly (`prefers-color-scheme`).
- Keyboard focus is visible on all interactive controls.

## Code style

- Vanilla JS, no build tooling, no external dependencies — keep it that way
  unless there's a strong reason otherwise (and discuss it in an issue
  first).
- Time zone logic should go through the `Intl` API, not hardcoded offset
  tables — see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for why.
- Match the existing naming and comment density rather than introducing a
  new style in one corner of the file.

## Reporting bugs

Open an issue with:

- The base time, zone, date, and adjustment you entered.
- What result you expected vs. what you got.
- Browser and OS version (time zone bugs are sometimes browser-specific).

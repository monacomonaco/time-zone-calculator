# Time Zone Calculator

A single-page, dependency-free calculator that adds or subtracts time across
time zones. It is Daylight Saving–aware and defaults to **Eastern Time**.

> Example: `10:30 AM` + `30 minutes` (Eastern) → `11:00 AM EDT`

## Features

- Add or subtract any combination of days, hours, and minutes from a base time.
- Any IANA time zone as the base (defaults to `America/New_York`).
- Correctly resolves Daylight Saving Time for the *specific date* entered —
  not just today's rules — and flags results that cross a DST transition.
- "Also shown in" view: see the computed result converted into several other
  zones (Pacific, UK, Japan, UTC by default) at the same time.
- "Use current time in this zone" to pull the live clock for whichever zone
  is selected.
- No build step, no dependencies, no network calls — it's one HTML file.

## Quick start

Clone the repo and open [`index.html`](index.html) directly in a browser:

```bash
git clone https://github.com/monacomonaco/time-zone-calculator.git
cd time-zone-calculator
open index.html   # macOS; on Linux/Windows just open the file in a browser
```

Or serve it locally with any static file server, e.g.:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Documentation

- [Usage guide](docs/USAGE.md) — walkthrough of every field and control.
- [Architecture](docs/ARCHITECTURE.md) — how the DST-safe time zone
  conversion actually works under the hood.
- [Contributing](CONTRIBUTING.md) — how to propose changes.

## Browser support

Uses the standard `Intl.DateTimeFormat` API (time zone database, `formatToParts`,
`hourCycle`). Supported in all current versions of Chrome, Firefox, Safari, and
Edge — no polyfills required.

## License

No license file is currently included, which means all rights are reserved
by default. Open an issue if you'd like a specific license added.

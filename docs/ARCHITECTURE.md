# Architecture

The whole app is one file, [`index.html`](../index.html): markup, styles, and
a single inline `<script>`. There is no build step and no dependency —
correctness comes entirely from the browser's built-in `Intl` time zone
database (the IANA tz database), not from a bundled library.

## Why naive `Date` arithmetic doesn't work

A JavaScript `Date` is fundamentally a UTC timestamp. If you take a wall-clock
string like `10:30 AM` typed by a user, that string is meaningless on its own
— it only becomes a specific instant once you know *which time zone* it's
being read in, on *which date* (because a zone's UTC offset can change
depending on the date, i.e. Daylight Saving Time).

Two common shortcuts both fail:

- Using `new Date(y, m, d, h, min)` interprets the input in the **browser's
  local zone**, not the zone the user picked in the dropdown.
- Adding minutes/hours directly to a formatted wall-clock string breaks
  across a DST boundary, because the same local time can be ambiguous
  (falls back) or nonexistent (springs forward).

## The approach used here

The core logic lives in three functions:

### `zoneOffsetMinutes(timeZone, utcDate)`

Given a UTC instant, formats it *as if local* in `timeZone` using
`Intl.DateTimeFormat` with `hourCycle: "h23"`, then compares that wall-clock
reading against the original UTC instant to derive the zone's current offset,
in minutes. This works for any IANA zone without hardcoding any offset table.

### `zonedTimeToUtc(year, month, day, hour, minute, timeZone)`

Converts a wall-clock date/time that's meant to represent local time *in*
`timeZone` into the correct UTC instant:

1. Take a first guess by treating the wall-clock numbers as if they were UTC.
2. Ask `zoneOffsetMinutes` what `timeZone`'s offset is *at that guess*.
3. Subtract that offset to get a better guess.
4. Repeat once more.

Two passes are enough to converge, including across a DST transition,
because the offset only ever changes once within the span of a single
correction step for real-world tz rules.

### Everything else operates on the UTC instant

Once the base time is a real `Date` (a UTC instant), adding or subtracting
days/hours/minutes is trivial and always correct:

```js
const resultInstant = new Date(baseInstant.getTime() + sign * totalMinutes * 60000);
```

No DST-aware logic is needed here — DST only matters when translating
between a wall-clock string and an instant, never when doing arithmetic on
instants themselves.

### Rendering back to wall-clock time

To display `resultInstant` in any zone (the base zone, or one of the "also
shown in" chip zones), the code uses `Intl.DateTimeFormat` directly:

- `formatTime` — the `h:mm AM/PM` readout.
- `formatLongDate` — the full weekday/month/day/year line.
- `formatZoneAbbr` — pulls the `timeZoneName: "short"` part (e.g. `EDT`,
  `EST`, `GMT+1`) for the exact instant, so it's automatically correct on
  either side of a DST boundary.
- `formatUtcOffset` — turns the offset from `zoneOffsetMinutes` into a
  `UTC±HH:MM` label.

### DST-crossing detection

The app compares `zoneOffsetMinutes(zone, baseInstant)` against
`zoneOffsetMinutes(zone, resultInstant)`. If they differ, the interval
crossed a transition, and the UI surfaces a note explaining the direction
and size of the shift.

## File map

```
index.html          the entire application (structure, styles, logic)
README.md           project overview and quick start
docs/USAGE.md        field-by-field usage guide
docs/ARCHITECTURE.md this file
CONTRIBUTING.md      how to propose changes
```

## Extending

- **Add a time zone to the base dropdown or chip row**: edit the `ZONES` or
  `CHIP_ZONES` arrays near the top of the `<script>` block in `index.html`.
  Any valid IANA zone name works (e.g. `"Asia/Singapore"`).
- **Change the default zone**: edit `DEFAULT_ZONE`.
- **Add a 24-hour display mode**: the formatting helpers all take an
  `Intl.DateTimeFormat` options object — swap `hour12: true` for `false` (and
  drop the AM/PM segmented control) to support it.

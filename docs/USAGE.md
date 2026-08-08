# Usage guide

The calculator is laid out in three sections: **Base time**, **Adjustment**,
and **Result**.

## 1. Base time

| Field | What it does |
|---|---|
| Hour / Minute / AM–PM | The starting clock time, in 12-hour format. |
| Time zone | The IANA zone that the hour/minute above is *in*. Defaults to `America/New_York` (Eastern Time). |
| Date | The calendar date the base time falls on. Matters because DST rules depend on the date, not just the time. Defaults to today, in the selected zone. |
| "Use current time in this zone" | Fills in the hour, minute, AM/PM, and date with the live time for whichever zone is currently selected. |

## 2. Adjustment

- **Add / Subtract** — a toggle for the direction of the calculation.
- **Days / Hours / Minutes** — how much to add or subtract. These combine,
  so "1 day, 2 hours, 15 minutes" is a single adjustment of 1590 minutes.

## 3. Result

- The large readout is the resulting time, in the *same* zone as the base
  time, formatted like `11:00 AM`.
- Below it: the full date (weekday, month, day, year), then the zone's
  abbreviation and UTC offset at that moment (e.g. `EDT · UTC-04:00`). The
  abbreviation updates automatically if the result lands on the other side
  of a DST boundary from the base time (`EST` vs `EDT`).
- **DST warning** — if your adjustment spans a Daylight Saving transition,
  a note explains which direction the clock shifted and by how much, since
  wall-clock time and elapsed real time diverge in that case.
- **Also shown in** — toggle any of the chip zones (Pacific, UK, Japan, UTC)
  to see the same result instant converted into those zones as well. This
  answers "what time is it there, at the same moment" — it does not change
  the base time or the calculation, only how the result is displayed.

## Worked example

Base time `10:30 AM`, zone `America/New_York`, date today, **Add** `30`
minutes:

```
Result: 11:00 AM
EDT · UTC-04:00
```

## Worked example with a DST crossing

Base time `1:30 AM`, zone `America/New_York`, date **March 8, 2026** (the
morning Eastern time springs forward), **Add** `1 hour`:

```
Result: 3:30 AM
EDT · UTC-04:00
Note: this interval crosses a daylight saving change in Eastern Time —
the clock springs forward by 60 minutes, so wall-clock and elapsed real
time differ.
```

Naively adding one hour to `1:30 AM` would suggest `2:30 AM` — but 2:30 AM
never occurs that day in Eastern Time, because clocks jump from 2:00 AM
straight to 3:00 AM. The calculator resolves this correctly because it does
the arithmetic on the underlying UTC instant, not the wall-clock string. See
[Architecture](ARCHITECTURE.md) for how that works.

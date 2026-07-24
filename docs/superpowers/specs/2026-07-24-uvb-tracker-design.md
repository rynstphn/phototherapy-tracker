# UVB Phototherapy Tracker — Design

**Date:** 2026-07-24
**Status:** Implemented as `uvb-tracker.html`

## Purpose

A personal log for home UVB phototherapy. Records what was done in each session, suggests
the next session's exposure based on the last session's skin response, and shows dose
progression over time. Everything stays in the browser.

This is a record-keeping tool. It does not prescribe treatment, and the UI says so.

## Constraints

- **Single file.** One `.html` opened directly from disk. No server, no build step, no
  package manager.
- **No network, ever.** No CDN for CSS or JS. Hand-written CSS in a `<style>` block,
  vanilla JS, hand-rolled SVG chart. A treatment log kept for years must not break because
  a CDN URL changed or the user is offline.
- **localStorage only.** No accounts, no sync, no telemetry.

The no-CDN rule was chosen over the more conventional Tailwind + Alpine CDN pair
specifically because of the longevity requirement. The CSS deliberately imitates Tailwind's
design language (utility-scale spacing, rounded cards, muted borders) without the dependency.

## Data model

One localStorage key, `uvbTracker.v1`.

```js
{
  schema: 1,
  settings: {
    irradiance: 8,        // mW/cm², the lamp's current output
    stepPercent: 15,      // increment applied on a clean session
    zones: [...]          // the body-area vocabulary offered by the form
  },
  sessions: [{
    id,                   // uuid; stable across export/import
    datetime,             // ISO 8601
    seconds,              // exposure, always stored in seconds
    inputUnit,            // 's' | 'm' — display preference only
    irradianceUsed,       // mW/cm² at the time of THIS session
    doseMjcm2,            // mJ/cm²
    doseOverridden,       // true = user typed the dose; stop recomputing it
    zones: [],            // free strings, not references
    erythema,             // 0–4
    notes
  }]
}
```

### Design decisions in the model

**Dose is derived, not primary.** `irradiance (mW/cm²) × seconds = dose (mJ/cm²)`, since
mW·s = mJ. The user enters exposure time, which is what they actually set on the device.

**Each session stores its own irradiance.** Editing the setting later — for bulb aging, or
a replacement lamp — must never rewrite history. `irradianceUsed` is a snapshot; the
settings value is only a default for new entries and the basis for planning the next one.

**`doseOverridden` is a latch.** If the device reports a dose that disagrees with the
arithmetic, the user ticks a box and types it. From then on that row's dose is inert:
changing the time or irradiance will not clobber it. Overridden rows are marked in history.

**Zones are strings, not IDs.** Removing "Left shin" from the settings vocabulary must not
corrupt sessions that already recorded it. The form widens its chip list to include any
zone present on the record being edited.

## Erythema grading and the increment rule

The skin response grade recorded on a session determines what the app suggests next.

| Grade | Meaning | Effect on next session |
|---|---|---|
| 0 | No response | `+stepPercent` |
| 1 | Faint pink, fades within 24h | `+stepPercent` |
| 2 | Defined erythema, no symptoms | Hold — repeat the same dose |
| 3 | Erythema with tenderness / burning | `−25%` |
| 4 | Blistering / pain | Stop — no dose suggested at all |

This mirrors the shape of standard narrowband-UVB protocols, but the numbers are the
user's to set. Only the step-up percentage is configurable; the −25% step-down is fixed,
on the view that a burn response should not be tunable downward by the person who got burned.

Grade 4 does not produce a reduced number. It produces no number, disables the
"Load into form" control, and shows a message to suspend and contact a clinician.

## Components

Rendering is a set of pure `render*()` functions reading global `state`. Any mutation calls
`save()` then `render()`. No framework, no virtual DOM, no reactivity system — the data
volume (a few hundred sessions at most) makes full re-render free.

### Next session card
Shows last session's time/dose, the suggested next time/dose, the percentage delta, and a
plain-language sentence naming the grade that drove the decision. Colour-coded by outcome:
green step-up, amber hold/step-down, red stop.

Suggestion arithmetic works in **dose**, then converts to time using the *settings*
irradiance — not whatever is currently typed into the form. This is what makes a bulb
change propagate correctly: the target dose is preserved, the exposure time adjusts.

"Load into form" pre-fills the entry form and nothing else. It never writes a session.

### Entry form
Date/time, exposure (number + seconds/minutes unit), per-session irradiance, computed dose
with a manual-override checkbox, erythema select with a live hint of what the choice implies
for next time, zone chips, notes.

Doubles as the edit surface. Clicking Edit in the history table loads the row here, retitles
the card, reveals Cancel, and highlights the source row. Chosen over inline table editing
because it works on a phone, which is where a session gets logged.

### Chart
Hand-built SVG, `viewBox` 800×300, scaled to container width. Line + faint area fill.
X axis is real elapsed time, not session index, so gaps in treatment are visible as gaps.
Y axis starts at zero with 5 gridlines.

Points are coloured by erythema grade (green 0–1, amber 2–3, red 4) and enlarged at grade ≥2,
so a burn that interrupted a ramp is legible at a glance. Native SVG `<title>` supplies
hover detail — no tooltip engine.

Toggles: dose vs exposure time, 30d / 90d / all.

### History table
Reverse-chronological, all fields, erythema as a coloured pill, edit and delete per row.
Delete confirms with the session's date in the prompt.

### Backup
- **JSON** — full fidelity including settings, round-trips exactly.
- **CSV** — flat, ten columns, spreadsheet-friendly, one-way. Quoted per RFC 4180.
- **Import** — JSON only. Parsed, validated, then a modal reports how many sessions the
  file holds and how many are new before offering **Merge** (add new, update matching IDs,
  absorb unknown zones, keep local settings) or **Replace all** (discard everything). Never
  writes without that choice.

## Error handling

**Untrusted input at every boundary.** `sanitize()` guards anything entering `state` —
localStorage contents and imported files alike. It rejects non-objects and anything without
a `sessions` array, and runs each row through `normalize()`, which drops rows with an
unparseable date or non-numeric exposure, clamps erythema to 0–4, coerces missing numbers
to defaults, mints an ID where absent, and de-duplicates IDs. A malformed row is discarded,
not repaired into something misleading.

**Corrupt localStorage is never overwritten silently.** If the stored blob fails to parse,
the app starts empty and shows a persistent banner rather than saving over it.

**Failed writes are surfaced.** Quota exhaustion or private-browsing restrictions raise a
banner telling the user to export now.

**Destructive actions confirm.** Delete once; erase-everything twice, with the session count
in the second prompt.

## Testing

Verified by driving the live page in a browser: 58 assertions across formatting helpers, the
suggestion engine at all five grades, form-to-storage round-trips, override latching, edit
without duplication, delete, merge/replace import, junk-file rejection, export payload
validity and CSV quoting against notes containing commas, quotes, and newlines. Both light
and dark rendering checked; console clean.

Two defects were found and fixed this way:

1. `fmtNum` stripped trailing zeros with a regex that did not require a decimal point, so
   180 mJ/cm² displayed as "18". Wrong everywhere a dose appeared.
2. Loading a suggestion into the form rounded the minutes value to 2 decimals before
   converting back, drifting the dose (1380 → 1382.4). Now carries 4 decimals, making the
   round trip exact at practical values.

## Deliberately excluded

- Multi-user or multi-patient profiles — one person, one file.
- Scheduling, reminders, notifications — needs a server or permissions the file can't have.
- Cumulative lifetime-exposure risk modelling — a clinical judgement, not arithmetic.
- Cloud sync or encryption — the answer to both is export the JSON.
- Editing history inline in the table — the form already does it, on every screen size.

## Known limitation

localStorage is scoped to the file's exact path. Moving or renaming the HTML file orphans
the data. Export a JSON backup before moving it. This is inherent to the single-file,
no-server constraint and is called out in the handoff rather than engineered around.

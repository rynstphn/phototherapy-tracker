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
  schema: 2,
  settings: {
    irradiance: 8,        // mW/cm², the lamp's current output
    stepPercent: 15,      // increment applied on a clean session
    zones: [...]          // the body-area vocabulary offered by the form
  },
  sessions: [{
    id,                   // uuid; stable across export/import
    datetime,             // ISO 8601
    seconds,              // exposure, always stored in seconds
    irradianceUsed,       // mW/cm² at the time of THIS session
    doseMjcm2,            // mJ/cm²
    doseOverridden,       // true = user typed the dose; stop recomputing it
    zones: [],            // free strings, not references
    response: {           // null until assessed — see "Skin response" below
      grade,              // 0–4
      observedAt,         // ISO 8601; when the skin was actually read
      note
    } | null,
    notes
  }]
}
```

**Schema 1 → 2 migration.** Version 1 stored a bare `erythema: 0–4` graded at logging time.
`normalizeResponse()` carries it into `response`, timestamped to the session itself. The lag
then reads as 0 h and the UI flags it as read before erythema develops — which is exactly what
those values were. Migration preserves the data without laundering it into something more
trustworthy than it is.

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

## Skin response: timing and grading

### Why response is a separate record

UVB erythema **begins 2–6 h after exposure, peaks at 12–18 h, and persists ~48 h**. MED
phototesting is read at 24 h by convention. Grading at the moment of treatment therefore
measures nothing — the reaction has not happened yet — and would systematically under-read.

Consequently the entry form has **no** response control at all. Removing the affordance is
the point: a session is logged when it happens, and the response is recorded later as its own
timestamped observation. `response` is `null` until then, and `null` is a first-class state
distinct from grade 0 ("no erythema"), which is itself a meaningful finding.

### The increment rule

Published protocol reads the skin **immediately before the next treatment** and lets that
reading drive the dose. The app follows the DermNet NZ scheme:

| Grade | Finding | Effect on next session |
|---|---|---|
| 0 | No erythema | `+stepPercent` |
| 1 | Asymptomatic pink erythema | Hold — repeat the same dose |
| 2 | Symptomatic red erythema, now resolved | `−10%` |
| 3 | Persistent erythema with tenderness | **Skip** this treatment |
| 4 | Severe pain or blistering | Withhold, then resume `−25%` |

Only the step-up percentage is configurable. The −10% and −25% reductions are fixed, on the
view that a burn response should not be tunable downward by the person who got burned.

Grade 3 produces no dose at all and disables the "Load into form" control — *skip* is an
outcome the arithmetic cannot express as a number. Grade 4 does yield a resume dose, because
the user will eventually need it and forcing manual arithmetic at that moment is worse, but
it is labelled "on resuming" and carries an explicit instruction to contact a clinician.

### The assessment window

An unassessed session is surfaced in an **Awaiting skin check** card with a state derived
from elapsed time: *too early* (<12 h), *ready* (12–48 h), *overdue* (>48 h, erythema may
have faded). The response modal shows the same lag for whatever observation time is entered
and warns outside the window, so a reading taken at 3 h is recorded honestly as a 3 h reading
rather than silently treated as authoritative.

An observation may not predate its session — rejected on save, clamped on import.

### Per-area dose ladders

**Each body area runs its own ladder.** The previous treatment *of that area* governs its next
dose, regardless of what other areas did in between. Treating left and right hands in separate
sessions means two independent ramps that must not contaminate each other — a global "most
recent session" reads whichever hand happened to be logged last, which is arbitrary.

`lastForZone(zone)` resolves the most recent session whose `zones` include that area. A session
covering several areas feeds every one of their ladders, since the dose reached all of them.

The suggestion is scoped to **the areas currently selected in the entry form**, recomputing as
chips are toggled. The card header names the scope, so the number on screen is never ambiguous
about what it applies to.

| Areas selected | Behaviour |
|---|---|
| One | That area's ladder. Clean case. |
| Several | Most constrained area governs, at the **lowest** dose any of them allows |
| None | Falls back to the log as a whole — preserves behaviour for users who don't tag areas |

**Combining rule.** A single exposure covering several areas is bound by its most constrained
member, ranked `up < hold < down10 < none < withhold < skip < pending`. The dose is the minimum
across areas, since the lowest ceiling binds them all. When areas disagree the reason says so
and suggests treating them separately to keep the ladders apart — collapsing two ladders into
one cautious number loses information the user needs.

A per-area breakdown lists each selected area with its own reading and recommendation, with the
governing row highlighted. With nothing selected it becomes an overview of every area that has
history, so the state of an area you are *not* currently treating stays visible.

**Self-exclusion.** While a session is being edited it is excluded from its own ladder, so the
suggestion reflects the prior session rather than the half-edited row.

**Selection survives loading.** "Load into form" carries the area selection through the form
reset — the selection is what produced the suggestion, so clearing it would invalidate the
number just loaded.

### Refusing to guess

If the governing session has no response, `suggest()` returns `kind: "pending"`: no dose,
no exposure time, "Load into form" disabled, and a message naming the unassessed session.
Since the protocol *is* "read the skin, then dose", an increment computed without that
reading has no basis. Guessing `+15%` would be worse than refusing.

Where a reading was taken before the erythema window opened, the suggestion still computes
but appends a caveat naming the actual lag.

## Components

Rendering is a set of pure `render*()` functions reading global `state`. Any mutation calls
`save()` then `render()`. No framework, no virtual DOM, no reactivity system — the data
volume (a few hundred sessions at most) makes full re-render free.

### Next session card
Shows the governing session's time/dose, the suggested next time/dose, the percentage delta,
and a plain-language sentence naming the reading that drove the decision. Colour-coded by
outcome. Scoped to the areas selected in the form (see *Per-area dose ladders*), with the
scope named in the header and a per-area breakdown beneath.

Suggestion arithmetic works in **dose**, then converts to time using the *settings*
irradiance — not whatever is currently typed into the form. This is what makes a bulb
change propagate correctly: the target dose is preserved, the exposure time adjusts.

"Load into form" pre-fills the entry form and nothing else. It never writes a session.

### Entry form
Date/time, exposure (minutes and seconds), per-session irradiance, computed dose
with a manual-override checkbox, zone chips, notes. **Session facts only** — no skin
response, for the reasons above.

**Exposure is two number boxes, minutes and seconds.** A single box plus a unit dropdown
forced a two-part quantity into one unit, so a 99-second suggestion loaded as "1.6429
minutes": correct, unreadable, and impossible to dial into a timer. Two boxes match how a
treatment timer is set and how the rest of the app already reads a session back ("1m 39s").
`inputmode="numeric"` raises the numeric keypad on a phone — the one picker that is always
the right size, never traps a scroll, and needs no code to maintain.

Stored exposure is whole seconds, the finest division a treatment timer can be set to.
Doses recompute from the rounded value, so a saved session stays internally consistent, at
the cost of landing a few mJ/cm² off the arithmetic suggestion — equipment resolution, not
lost precision.

Empty is distinct from zero: two blank boxes mean *no answer* and `readSeconds()` returns
NaN, so the dose field blanks rather than reading 0. One blank box counts as zero, so a
45-second session needs nothing typed in minutes. Seconds ≥ 60 roll into minutes on blur
(90 → 1 / 30) rather than failing validation, and fractional input rounds instead of
tripping a native step mismatch — `step="any"` is deliberate.

Two pickers were tried and rejected before this. A hand-built iOS-style wheel let the page
behind it scroll on a phone, which is the failure mode custom overlays keep producing;
fixing it means scroll-locking, focus trapping and momentum tuning. `<input type="time"
step="1">` avoided all that but is a *time of day*, so it carries an hours segment and
renders in the OS clock format — a 1m 39s exposure displayed as "12:01:39 AM" under a
12-hour locale, and `lang` does not override it (verified in Chromium: page and element
`lang` both ignored).

Doubles as the edit surface. Clicking Edit in the history table loads the row here, retitles
the card, reveals Cancel, and highlights the source row. Chosen over inline table editing
because it works on a phone, which is where a session gets logged. Editing a session carries
its existing `response` through untouched — the two are edited on separate surfaces and must
not clobber each other.

### Response modal
The single place a response is set, changed, or cleared, reached from either the pending card
or the history table. Holds the five grades as labelled buttons (each with a plain-language
description), the observation time defaulting to now, a live lag readout, and a note field.
Clearing a response returns the session to pending rather than defaulting it to grade 0.

One surface for one concern: the modal owns `response`, the form owns everything else.

### Chart
Hand-built SVG, `viewBox` 800×300, scaled to container width. Line + faint area fill.
X axis is real elapsed time, not session index, so gaps in treatment are visible as gaps.
Y axis starts at zero with 5 gridlines.

Points are coloured by response grade across a green→red ramp and enlarged at grade ≥2, so a
burn that interrupted a ramp is legible at a glance. Unassessed sessions render as hollow
outlined dots — visibly missing data rather than an implied zero. Native SVG `<title>`
supplies hover detail — no tooltip engine.

**Response ribbon.** Beneath the plot, sharing the same x-axis, a strip of one cell per
session coloured by grade; unassessed cells are hollow with a dashed outline. Grade is
ordinal, not a quantity, so plotting it as a second line or a right-hand axis would imply
arithmetic that does not exist. Stacking it as a categorical band keeps the dose curve
readable while making the dose/reaction relationship visible in one glance — the ramp above,
the skin's answer below. The ribbon honours the body-area filter along with everything else.

Toggles: dose vs exposure time, 30d / 90d / all, and a body-area filter.

#### Body-area filter

A session can treat several areas, so filtering by area means *sessions whose zone list
contains it*. The dose plotted is the session dose — the dose that area received — not a
share of it. The axis rescales to the filtered subset, so an area treated only early in a
course reads at its own scale rather than as a stub on a longer timeline. A subtitle reports
"N sessions of M in range" to keep the subset honest about what is being hidden.

The option list is rebuilt from `zoneUniverse()` on every render, so it tracks settings
without a subscription mechanism. Its two rules:

- **Added in settings → appears immediately**, in settings order.
- **Removed in settings → disappears only if no session used it.** An area still present in
  history stays selectable under a "No longer in settings" group. Removing "Back" from the
  vocabulary means *stop offering it on new entries*; it cannot mean *make five years of
  back treatments unchartable*. This mirrors the entry form, which already widens its chip
  list to cover zones on the record being edited.

If the active filter names an area that has vanished from both settings and history, it
falls back to "All areas" rather than silently charting nothing.

### History table
Reverse-chronological, all fields, erythema as a coloured pill, edit and delete per row.
Delete confirms with the session's date in the prompt.

### Backup
- **JSON** — full fidelity including settings, round-trips exactly.
- **CSV** — flat, thirteen columns, spreadsheet-friendly, one-way. Quoted per RFC 4180.
  Response is broken out into `response_grade`, `response_label`, `response_observed_at`,
  `response_hours_after`, and `response_note`; unassessed rows carry a blank grade and the
  label "not assessed" rather than a misleading 0.
- **Import** — JSON only. Parsed, validated, then a modal reports how many sessions the
  file holds and how many are new before offering **Merge** (add new, update matching IDs,
  absorb unknown zones, keep local settings) or **Replace all** (discard everything). Never
  writes without that choice.

## Storage durability

Opened from disk, localStorage is as durable as the file. Served from a host it is not:
Safari's ITP **deletes all script-writable storage, localStorage included, after 7 days of
browser use without a visit to the site**, with each visit resetting the counter. A treatment
log survives a normal schedule but not a fortnight's break — precisely when the history
matters most. Two mitigations, both preserving the single file:

**Persistent storage.** `navigator.storage.persisted()` is read on load; it never prompts.
The permission is only *requested* after a session is saved — the first moment there is data
worth protecting — and once only, so a denial never becomes a nag. Settings carries a manual
request button, since Firefox prompts and a user gesture makes that explicable.

Settings reports the true state, including failure: *Protected*, *Not protected* (with the
7-day rule named and the install route offered), *Unknown* on browsers without the API, and
*Local file* on `file://`, where none of it applies but moving the file does lose the data.
A silently denied request reported as success would be worse than not asking, because the
user would stop taking backups.

**Denials must be visible.** Browsers grant `persist()` from usage heuristics and decline
without any UI of their own. A denial leaves the state exactly where it was, so re-rendering
the panel produced an identical result and the button looked broken. The outcome is now
reported explicitly — a "Requesting…" state while in flight, then either a confirmation or a
note saying the browser declined, why asking again will not help, and that installing to the
home screen is the route that actually works (it is the main heuristic WebKit grants on). The
button relabels to "Try again" so a second press is clearly a retry rather than a no-op.

**Home-screen install.** iOS exempts home-screen web apps from the 7-day cap, and reaching
that needs only meta tags — `apple-mobile-web-app-capable`, a title, theme colours, and an
`apple-touch-icon`. No manifest file, no service worker, no build step. The icon is a 2.5 KB
PNG generated at design time and inlined as a data URI, so the file stays self-contained.
Safe-area insets keep content clear of the notch when running standalone.

A service worker would add true offline support but must be a separate same-origin file,
which would end the single-file property. Deferred — see below.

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

Verified by driving the live page in a browser: 220 assertions across formatting helpers, the
suggestion engine at every grade, form-to-storage round-trips, override latching, edit
without duplication, delete, merge/replace import, junk-file rejection, export payload
validity and CSV quoting against notes containing commas, quotes, and newlines. Both light
and dark rendering checked; console clean.

Coverage concentrates on the parts most likely to break:

- **Body-area filter (29)** — filter × date range, filter across a metric switch, adding a
  zone mid-session, removing an unused zone, removing the actively-filtered zone while it
  still has history, removing a zone with no history while it is selected, zones via import.
- **Response engine (21)** — every grade's dose rule, skip vs withhold presentation, the
  three assessment-window states, early-reading caveat, pending refusal.
- **Response modal (35)** — refusal without a grade, refusal of a pre-session observation,
  save, reopen-and-change, clear-back-to-pending, Esc discarding without writing.
- **Migration and ribbon (25)** — schema 1 carry-over, malformed response rejection, grade 0
  surviving falsy checks, ribbon cell colouring, hollow unassessed cells.
- **Per-area ladders (51)** — an area pulling its own prior session rather than the globally
  newest one, multi-area sessions feeding every ladder they touch, most-cautious governance,
  lowest-dose selection when areas disagree, pending in one area blocking a combined exposure,
  untreated areas, self-exclusion while editing, and selection surviving "Load into form".

Three defects were found and fixed this way:

1. `fmtNum` stripped trailing zeros with a regex that did not require a decimal point, so
   180 mJ/cm² displayed as "18". Wrong everywhere a dose appeared.
2. Loading a suggestion into the form rounded the minutes value to 2 decimals before
   converting back, drifting the dose (1380 → 1382.4). Fixed at the time by carrying 4
   decimals — which held the arithmetic together but put "1.6429 minutes" on screen.
   Superseded by the minutes/seconds pair above, which removes the unit conversion the
   defect lived in.
3. A future-dated session rendered the "Last session" tile as "-1d". The date field permits
   future entries, so the tile now reports "Scheduled" and the pending card matches.

## Deferred — revisit later

### Service worker / full PWA

**Raised 2026-07-25 alongside the durability work.**

Meta tags get the app onto the home screen and out of ITP's 7-day sweep, but they do not make
it work offline — a hosted copy still needs the network for the initial load. A service worker
caching the single document would fix that, and is the natural companion to the home-screen
install already in place.

The blocker is structural rather than hard: service worker scripts must be separate
same-origin files and cannot be inlined, registered from a `blob:`, or embedded as a data URI.
Adding one turns the deliverable into `index.html` + `sw.js` + `manifest.webmanifest`, ending
the single-file property that motivated the no-CDN decision in the first place.

A reasonable resolution is two targets from one source: the single file for local use, and a
hosted build that adds the worker and manifest. That is a build step, which is its own cost.
Not worth it until the app is actually hosted and the offline gap is felt.


### Per-area irradiance

**Raised 2026-07-24, deferred by the user the same day. Not rejected — parked.**

Irradiance is currently one value per session (`irradianceUsed`). Since dose is
`irradiance × seconds`, the app assumes every area in a session received the same mW/cm².

That holds when areas are treated at a consistent lamp distance. It breaks when they are not —
a hand held close to the lamp and a back at arm's length receive materially different
irradiance from the same fixture. Under the current model the user has two bad options: enter
one averaged figure (making both areas' doses wrong in opposite directions) or override the
dose manually per session (losing the time→dose relationship that drives the ladder).

The distortion compounds. Per-area ladders ramp independently on *recorded dose*, so a
systematically over-stated irradiance for one area inflates its whole ramp.

If picked up, roughly:

- `settings.zoneIrradiance: { [zone]: mW/cm² }`, falling back to `settings.irradiance` for any
  area without its own figure — so existing data and single-distance users are unaffected.
- A session spanning areas with differing irradiance can no longer carry one `doseMjcm2`.
  Either store dose per area, or (simpler) treat differing irradiance as a signal to prompt
  splitting into one session per area — which is what the user already does in practice.
- Schema 3 with migration; `irradianceUsed` stays as the per-session snapshot for old records.

The second bullet is the real design question, and the reason this is not a small change: it
decides whether `doseMjcm2` stays a scalar on the session or becomes per-area.

## Deliberately excluded

- Multi-user or multi-patient profiles — one person, one file.
- Scheduling, reminders, notifications — needs a server or permissions the file can't have.
- Cumulative lifetime-exposure risk modelling — a clinical judgement, not arithmetic.
- Cloud sync or encryption — the answer to both is export the JSON.
- Editing history inline in the table — the form already does it, on every screen size.

## Sources

- [DermNet NZ — UVB phototherapy](https://dermnetnz.org/cme/phototherapy/uvb-phototherapy)
  — erythema timing (begins 2–6 h, peaks 12–18 h, persists ~48 h), MED read at 24 h, and the
  pre-treatment assessment scheme the increment rules implement.
- [WebKit — Full Third-Party Cookie Blocking and More](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)
  — the 7-day cap on script-writable storage that the durability work exists to survive.
- [Tailwind CSS — Play CDN](https://tailwindcss.com/docs/installation/play-cdn)
  — "designed for development purposes only, and is not intended for production", the basis
  for keeping hand-written CSS rather than adopting the CDN when hosting.

## Known limitation

localStorage is scoped to the file's exact path. Moving or renaming the HTML file orphans
the data. Export a JSON backup before moving it. This is inherent to the single-file,
no-server constraint and is called out in the handoff rather than engineered around.

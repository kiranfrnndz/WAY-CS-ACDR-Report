# ACDR agent productivity

Single-page dashboard for reviewing **one agent's activity on one day** from
Agent Call Detail Report exports.

Everything runs in the browser. No server, no build step, no network calls —
uploaded files are parsed locally and never leave the machine.

---

## Use

Open `index.html`. Drop in one or more exports, pick an agent, and step
through their days with the arrows.

Accepted inputs:

| Format | Notes |
|---|---|
| `.xlsx` / `.xls` | Durations stored as Excel day-fractions. |
| BI Publisher `.xls` | Actually MHTML/HTML. Durations stored as `HH:MM:SS` text. |
| `.csv` | Same columns as above. |

Both duration encodings are detected automatically. Multiple files can be
loaded together; records are deduplicated on agent + call start time + type,
so overlapping exports do not double-count.

Required columns: `Agent Name`, `Call Start Time`, `Call End Time`,
`Call Type`, `Talk Time`, `Hold Time`, `Wrap Up Time`.

---

## Metric definitions

| Metric | Definition |
|---|---|
| Call time | Talk + Hold |
| Admin time | Number of calls × admin minutes per call |
| **Occupied** | Call time + Admin time |
| **Idle** | Net available − Occupied |
| **Occupancy** | Occupied ÷ Net available |
| **Inbound AHT** | (Talk + Hold + recorded Wrap) ÷ inbound calls |
| **Outbound AHT** | (Talk + Hold + recorded Wrap) ÷ outbound calls |
| **Avg hold time** | Total inbound hold ÷ all inbound calls |

**Inbound** groups `Inbound ACD`, `Inbound` and `Internal`.
**Outbound** is `Outbound` only.

### Why wrap-up is excluded from Occupied

Many ACD systems write a fixed wrap value on every call — a system timer
rather than measured after-call work. Admin time replaces it rather than
adding to it, so the same activity is not counted twice. Recorded wrap
remains visible inside AHT, which keeps AHT comparable with other ACD
reporting.

---

## Configurable inputs

Two values are **modelled, not measured**. Both are editable in the UI and
should be validated against local conditions before any figure derived from
them is used for assessment.

**Admin minutes per call.** Applied to every call. Typically accounts for a
double-digit percentage of the occupancy figure, so an unvalidated value
materially moves the result.

**Break minutes.** Deducted from the shift window to give net available
time. Not read from any system — if the break was not taken, occupancy is
understated.

Shift windows are configured in the `SHIFTS` array near the top of the
script block in `index.html`. Edit them to match local rosters.

---

## Shift handling

Each agent-day is matched to whichever configured window contains most of
its activity. Net available = window length − break.

**Overnight shifts.** Where a window crosses midnight, early-morning calls
are reassigned to the previous calendar date when that date shows evening
activity, so one night stays a single record instead of being split in two.

**Extended days.** Where activity runs more than 30 minutes past the window
end, the available window is extended to cover the real span and the day is
flagged. Without this, a long day inside a fixed denominator would report
impossible occupancy. Overruns under 30 minutes are ignored so a single long
call does not inflate the denominator.

**Override.** The shift dropdown forces a specific window or falls back to
the observed span — for split shifts, unrostered cover, or days where
detection is visibly wrong.

---

## Known limitations

- Occupancy measures phone load, which is driven largely by queue volume.
  Comparing agents on different shifts is not like-for-like.
- Idle time is not the same as unproductive time. Email, chat, training and
  breaks all land in it. Call detail exports have no visibility of non-call
  work.
- Occupancy above 100% means the agent worked through the assumed break.
  Set break to 0 for that day to see the true figure.
- Windows sharing identical hours cannot be distinguished from call data
  alone.

---

## Data handling

No call data is stored, transmitted or persisted. Files are read in the
browser and discarded when the page is closed.

`.gitignore` blocks `.xlsx`, `.xls` and `.csv` so exports are not committed
by accident. **Do not override it** — this repository is public, and git
history cannot be reliably undone.

---

## Third-party

SheetJS Community Edition 0.18.5 (Apache-2.0, https://sheetjs.com) is inlined
into `index.html`, so the page is self-contained and makes no external
requests. To update, replace the inlined block and re-test parsing against
both a spreadsheet and a BI Publisher export.

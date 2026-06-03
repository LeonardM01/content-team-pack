---
name: script-formatter
description: "Turn a raw script into a production-ready document with timestamps, B-ROLL cues, key-point markers, and 5 hook styles ranked by predicted engagement. Use when the user (or Blake) has a draft script that needs production formatting."
---

# Script Formatter

Turn a raw script into a production-ready document: a chronological timeline with embedded production notes, plus a ranked menu of hooks.

## Step 1 — Take the inputs

Take the raw script (ask for it if not provided), along with the platform and target length. These set the pacing and the timestamp granularity.

## Step 2 — Build the timeline

Lay the script out chronologically with `0:00–0:30` style timestamps for each beat. Keep beats tight and paced for the platform — shorter beats for short-form, longer arcs for YouTube.

## Step 3 — Embed production notes

Annotate the timeline inline:

- `[B-ROLL: directions]` — visual cues describing what should be on screen during each beat.
- `💡` — key-point markers on the most important lines, so the editor and creator know what must land.

## Step 4 — Generate the ranked hook menu

Produce 5 hook styles, ranked by predicted engagement:

1. **Question** — open with a question that hits the audience's pain.
2. **Bold claim** — lead with a confident, surprising statement.
3. **Story open** — drop straight into a moment mid-scene.
4. **Stat / curiosity gap** — tease a number or a gap the viewer needs closed.
5. **Pattern interrupt** — break expectation in the first second.

For each hook, give a rough CTR prediction (Low / Med / High, or a % range) and a one-line rationale. Label every CTR prediction as an estimate, not a guarantee.

## Output format

Deliver a production-ready document:

1. **Timeline first** — timestamps + script lines + embedded `[B-ROLL: ...]` and `💡` notes.
2. **Ranked hook menu** — the 5 hooks with CTR predictions and rationales, strongest first.

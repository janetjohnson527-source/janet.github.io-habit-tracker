# How Muse updates Janet's Mind Map habits

**File to edit:** `mind-map-data/habit-log.json` (repo `janetjohnson527-source/janet.github.io-habit-tracker`, branch `main`).
Do not edit `mind-map.html` to log habits.

## Format

```json
{
  "log": {
    "2026-11-03": { "bank": true, "collagen": true, "clean": true, "nopick": true },
    "2026-11-04": { "water": true, "zoloft": true, "draw": false }
  }
}
```

- One key per date, `YYYY-MM-DD`.
- Inside each date: habit id → `true` (done) or `false` (not done).
- Only list habits you are changing. Leave everything else out. Never delete other dates.
- The exact habit name also works as the key (e.g. `"Collagen": true`), but ids are preferred.

## Habit ids

| id | habit |
|---|---|
| water | Daily water goal (3 mason jars on the page — `true` fills all 3) |
| vit | Vitamins |
| stretch | Stretching |
| shower | Showering |
| nospend | No spending money |
| nopick | No picking at skin |
| floss | Flossing |
| mouth | Mouthwash |
| teeth | Brushing teeth twice |
| clean | Cleaning something |
| draw | Drawing |
| zoloft | Zoloft |
| bank | Checking bank balance via Money Pals |
| lymph | Lymphatic drainage |
| collagen | Collagen |
| posture | Posture exercises |
| strength | Strength training (weekly, 3x) |
| walk | Walking pad (weekly, 3x) |

For weekly habits, mark `true` on each day it was done; the page counts them toward the 3x target.

Janet can rename or remove habits on the page. Renaming keeps the same id, so always log by **id** (names can change). A habit she removed is ignored if it appears in this file.

## How the page combines Muse + Janet's own taps

One rule, per habit per date: **whichever changed most recently wins.**

- When Muse sets or changes a value in this file, that shows on the page.
- When Janet taps a habit on the page after that, her tap shows (it's saved on her Mac and remembered against the value Muse had set).
- If Muse later changes that same habit/date to a different value, Muse's newer change wins again.

Pushing the same value again does not override Janet's later tap — to undo her tap, set the value Muse means (`true` or `false`) explicitly and make sure it differs from what she tapped.

## Timing

After a push, GitHub Pages takes about 1–2 minutes to publish. The page re-checks the file every time it's opened or brought back into focus.

## Limitation (by design, no paid backend)

The page cannot write back to this file. Janet's own taps are stored only in her browser on that device. Muse will not see her on-page taps in this file.

## Adding list items with startup updates (important)
When you add a to-do / to-buy item through an "add if missing" startup update, the page now remembers anything Janet deletes (`D.removedItems`, keyed `list|title`) or un-stars (`D.unpri`) and removes or un-stars it again after your updates run. So a deleted item won't come back even if your update re-adds it by title. If Janet asks you to bring one back, she can just add it again on the page, or you can delete its key from `D.removedItems` in your update.

## Wins, Ideas and Stars (Dec 2026)
- **Wins** (home Wins spot / top-right Wins pill): one weekly feed = auto wins (streaks, comebacks, personal bests, milestones, cycle-aware cheers) + list items crossed off this week (`doneOn`) + wins Janet logs (`D.wins` = [{id,d,t}]). The home number = how many are in that feed. Resets Mondays. Wins matching current star themes get a ✨ "aligned" tag.
- **Next up / Ideas**: lanes — Top pick, ✨ Star-aligned, ⚡ Quick, 🌙 Gentle (low-energy days) or 🚀 Go bigger. Scores use ★ priorities, cycle phase, moon phase + moon house (rising sign `D.rising`, default Libra), weekly/monthly/daily readings (do vs. go-easy, day-specific lines), long transits, time of day (weekday 9–5 = quick stuff), 👍/👎 feedback (`D.ideaFb`). Heads-ups (nails, period, star dates) live in Next up.
- To make a to-do land in Quick, start it with a verb like order/call/book/pay/email; words like organize/purge/rebrand mark it as big.

## Dated lines in readings (Dec 2026)
Stars readings (weekly + monthly) can have dated lines. Format: `DEC 9 · Title: what it means.` (also `DEC 8–10 · …` and `DEC 21 ONWARD · …`). A dated line only counts during its window (single date = day before to day after; range = those days; ONWARD = to month end). Shorter windows outweigh long ones. Each dated line (except ONWARD) shows as a ☾ star date in the calendar and Coming up, titled with the text between `·` and `:`. Undated lines count for the whole period. Avoid weekday words ("Sun", "Mon") inside dated lines.

## Art ideas (Art drawer)
- The Art drawer has a simple "Art ideas" checklist at the bottom: drawing ideas with a checkbox. Ticking one off shows it struck through, adds it to this week's Wins, and keeps it on the list. ✕ deletes one idea; "Clear checked off" removes all ticked ideas (and their Wins).
- It's stored separately from the Art projects (as D.artIdeas), so Muse doesn't need to add to it. Only add ideas here if Janet asks.

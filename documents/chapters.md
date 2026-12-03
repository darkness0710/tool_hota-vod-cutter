# Chapters

The chapter list is written beside the video, sharing its name —
`output/[23-08-2026] Stream.txt` — and ready to paste into a YouTube
description. A copy stays in `work/<name>/chapters.txt`, which is also the only
copy a `--dry-run` or `--parts-only` run leaves, since neither writes an output
video:

```
00:00 Day 1 - Week 1 - Month 1 vs Opponent (game 1)
07:02 Day 2 - Week 1 - Month 1 vs Opponent (game 1)
33:39 Day 4 - Week 3 - Month 1 vs Opponent (game 1) - COMBAT
35:29 Day 1 - Week 1 - Month 1 vs Opponent (game 2)
```

Timestamps are on the **cut** timeline, not the source. Entries closer than ten
seconds are folded together, because YouTube rejects a list that packs them
tighter, and the first entry is pinned to 00:00 for the same reason.

## The day counter

Read from "Month: M, Week: W, Day: D" at the bottom right. It is on every
in-game screen and absent in the lobby, so its anchor doubles as an "are we in
a game" test.

Two measured details drive the reader: in combat and in a no-timer game the
whole bottom panel is **dimmed** (text peak 250 -> 228), so the strip is
binarised with Otsu rather than a fixed threshold; and in that variant the
leading "M" of "Month:" is clipped, so the anchor is "Week:", which survives
both.

A digit can still fail in the dimmed variant — the "5" of Day 5 has only a
bright template and scores just outside the cutoff in combat. A sample that
reads some fields and agrees with the full reading right before it is
therefore taken as that same day. Without this a game ended at its last fully
read sample, and one video stopped mid-fight half a minute before "YOU WIN".

The digit windows are fixed, and the panel does not always sit where they
were measured. On one stream it moved **4 px left** from the second game on:
the "W" of "Week" poked into the month window and the "D" of "Day" into the
week window, each as tall as a digit and taken for the number, so month and
week failed in nearly every sample. With only the day to go on, the timeline
stalled for up to an hour, games split in the wrong places (one per-game video
began at Month 1, Week 4, Day 1) and others ended mid-fight. A field that does
not read is now tried again with any blob cut off by its window's right edge
dropped. Only as a retry: another stream sits 10 px *right*, where the week
digit itself can touch that edge, and a field that already reads is left
exactly as it was. `daycount.READER` is bumped with any change like this; it
is part of the signal cache's fingerprint, so a VOD analysed before is read
again rather than keeping its wrong days.

## Games

Split where the day counter goes backwards. That is what a restart looks like —
the players re-roll the map and start again at day 1 — and it happens without
passing through the lobby, so a lobby-based split would miss it. Anything
shorter than two minutes is a re-roll rather than a game and gets no chapter.

A new game has to be **confirmed**: the counter must read exactly Month 1,
Week 1, Day 1, and either hold it for 10 seconds or go straight on to a legal
Day 2. Before this, "Week 1, Day 1" of any month was taken as a restart after
1.5 seconds. A three-second misread of "1-1-1" in the middle of a game then
split it in two -- the half before usually under the minimum game length, so
never rendered -- and every real day read afterwards failed the legality check
against the false Day 1 and was swallowed into it. Reported from a stream of
competitive games as per-game videos that started mid-game with everything
before them gone; reproduced with the old code on a synthetic counter, where
the misread split a ten-day game at the eighth.

Holding for a while is not required on its own, because a real Day 1 cut short
by an unreadable stretch would then be refused, and the whole new game swallowed
into the last day of the old one.

## Battles

Marked only when they are hero against hero: a battle screen shows a "Spell
Points" panel per side, and two of them means a PvP fight while one means
neutral guards. Measured, this separates at 0.99 against 0.17 — far sharper
than judging a battle by the colour of the bottom bar, which cannot tell combat
from a tavern or an open spell book.

## Why players are not named

Reading a stylised game font well enough to print someone's name is the least
reliable thing that could go in this pipeline, and a misread is silent. Games
are numbered instead, and the number matters more than a name would: every game
restarts the day counter, so without it a dozen chapters would all read
"Day 1 - Week 1".

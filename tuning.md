# Tuning — What the Data Revealed

## The approach

Playtesting a game with AI opponents tells you if it's broken. It doesn't reliably tell
you if it's balanced. Human players make decisions that AIs don't — they overcommit to
a favourite guardian, they avoid certain fight shapes, they abandon games when they feel
hopeless. That behaviour shows up in data, not playtests.

The telemetry backend was built before any serious balance work happened. Every attack,
every elimination, every game result — captured from real play. The dashboard made it
possible to ask questions like: which guardians are humans picking, and are those
guardians winning? How early are players being eliminated? Does that differ by guardian?

One signal stood out.

---

## The Owl problem

The **elimination intelligence** section of the dashboard tracks when each guardian gets
knocked out — specifically the distribution of elimination order across games. In a
balanced game, you'd expect all five guardians to be eliminated early, mid, or late
roughly in proportion to how often they're played.

Owl wasn't surviving. Across enough games to be meaningful, Owl players were being
knocked out earlier and more consistently than the other guardians. Not catastrophically
— they weren't always first out — but the pattern was clear enough in the data to not
be noise.

The playtesting hadn't surfaced this because it's hard to notice in a single game.
You play as Owl, get eliminated mid-game, and the natural human reaction is "I played
badly" or "the map was unfair". The telemetry removed that rationalisation by
aggregating across many games.

---

## Why Owl was struggling

Owl's original passive was a narrower version of what it is now. The 2-hop attack
range — the ability to strike territories two steps away rather than just adjacent ones
— was either absent or more restricted. Without it, Owl was a faction whose active
ability (Dice Transfer) was situationally useful but whose passive didn't change how the
game was played enough to compensate.

Dice Transfer is genuinely powerful when you need to consolidate dice from a safe
interior territory onto a frontline one — but it requires the right board state to matter.
A faction whose power is contingent on a specific situation is a weak faction when the
game ends before that situation arises.

Meanwhile, guardians like Fox (stored critical, 2-hop flanking from border territories)
and Turtle (resilience on defence) have passives that fire continuously, every turn,
without requiring specific conditions.

---

## The change

Owl's passive was strengthened to its current form: **2-hop attack range from any owned
territory**, not just border territories.

This is a significant expansion. Fox's flanking reach is limited to territories that
touch the map edge or interior holes. Owl's reach covers the entire board — every owned
territory is a potential two-hop launch point. In practice this means:

- Owl can threaten territories that opponents didn't defend because they weren't
  adjacent to any Owl territory
- As Owl expands, the web of two-hop targets expands with it — passive value scales
  with territory count
- Opponents have to defend more of their territory, not just their border

The active ability (Dice Transfer) stayed the same. The passive change was enough.

---

## Did it work?

The dashboard's guardian stats showed Owl's elimination profile shifting toward the
middle of the pack after the change — still not the strongest faction, but no longer
a consistent early exit. Human players picking Owl were surviving into late game more
often.

The more interesting signal was the pick rate. Owl was being picked more often after
the change, which suggests players were noticing it felt stronger — not because they
read a patch note, but because the games were going differently.

---

## What this process changes

The most important thing the telemetry enabled wasn't the specific Owl fix — it was the
feedback loop. Before it existed, balance was intuition plus playtesting. After:

- A pattern that would take dozens of conscious playtests to notice appeared in the data
  after enough real games accumulated
- The fix could be targeted: one specific mechanic, not a wholesale redesign
- The outcome could be verified in subsequent data rather than re-playtested

The game is small. The dataset is small. But the principle scales: instrument first,
then tune. The alternative is guessing.

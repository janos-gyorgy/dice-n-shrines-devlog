# The Math

## Attack probability

Each side rolls all their dice (d6) and sums the results. Attacker wins on a **strict
greater-than** — ties go to the defender.

The exact win probability for *a* attack dice vs *d* defence dice is a combinatorial
calculation over all possible roll outcomes. The key values:

| Attack dice | Defence dice | Attacker win % |
|:-----------:|:------------:|:--------------:|
| 1 | 1 | 41.7% |
| 2 | 1 | 83.8% |
| 2 | 2 | 44.4% |
| 3 | 1 | 97.2% |
| 3 | 2 | 73.5% |
| 3 | 3 | 45.6% |
| 4 | 2 | 88.3% |
| 4 | 3 | 69.7% |
| 4 | 4 | 46.3% |
| 5 | 3 | 82.4% |
| 5 | 4 | 71.9% |
| 6 | 4 | 82.1% |
| 8 | 1 | ~99.9% |
| 8 | 8 | ~47.5% |

Two structural observations from this table:

**1. Defender's tie advantage persists but shrinks with scale.**
At 1v1 the defender wins 58.3% of the time. At 8v8 they still win slightly more than
50% — but the margin has nearly disappeared. Large dice pools make ties proportionally
rarer relative to the spread of outcomes, so the tie-break rule matters less.

**2. The attack threshold for >50% win rate is roughly +2 dice.**
At equal dice counts, the attacker is always at a disadvantage (the tie rule). A
one-die advantage brings you close to even. Two more attack dice than defence typically
gets you above 70% — a comfortable attacking position.

This is why the game's maximum of 8 dice per territory matters: a territory stacked to
8 dice requires a 10+ die attacker to be a reliable proposition — which is exactly what
the shrine cap of 10 enables.

---

## Reinforcement economy

At end of turn you receive dice equal to the size of your **largest contiguous group**.
This creates compounding returns for connected play.

A player holding 10 territories in one connected bloc earns 10 dice per turn. The same
10 territories split across two groups of 5 earns only 5 dice — half the income for the
same land area.

**The cut attack.** The highest-value attack in the game is often not the one that
captures the most territory — it's the one that splits the opponent's largest group.
Reducing their income from 12 to 6 in one move is frequently worth more than taking
three easy border territories.

**Shrine aura.** Each own territory adjacent to your shrine receives a guaranteed +1 die
before random distribution. In a tight cluster around your shrine, this can mean 3–4
territories receiving guaranteed reinforcement rather than competing in the random draw.
The shrine effectively makes a small zone of your territory mechanically superior to
land elsewhere on the map.

---

## Starting position variance

Maps are procedurally generated and players are assigned territories randomly. No two
starts are the same. This creates natural variance in starting quality — some players
begin with more connected territory, better shrine placement, or stronger chokepoint
access.

The reinforcement rule means this variance **compounds over time**. A player who starts
with a slightly better connected position earns slightly more dice each turn, uses those
dice to expand further, and the gap widens. The game's tension often comes from one
player with a positional advantage failing to close it out before the dice variance gives
someone else an opening.

This is intentional. A game where perfect positional play always wins would remove the
reason to make any attack at non-trivial odds. The variance keeps every position
provisional.

---

## Attack efficiency

The game tracks every attack in its telemetry: number of attack dice, number of defence
dice, sum rolled by each side, and outcome. Aggregating this across real games surfaces
the actual attack risk profile of human players versus expected probability.

See [tuning.md](tuning.md) for what the real data showed.

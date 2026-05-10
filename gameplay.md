# Gameplay Design

## Core rules

You start with a random slice of a procedurally generated map. So do up to seven
opponents. The goal is total domination. The means: dice rolls.

**Attacking:** select one of your territories, then click an adjacent enemy territory.
Both sides roll all their dice and sum the results. Higher total wins.

- **Attacker wins:** capture the territory. Your dice advance into it, minus one — that
  die stays behind to hold the ground you came from.
- **Defender wins:** attack repelled. Your attacking territory drops to one die.

You can attack as many times as you like on your turn, chaining captures across the map.

**Reinforcements:** at the end of your turn, you receive bonus dice equal to the size of
your **largest contiguous group of territories**. Distributed randomly across your lands,
up to a maximum of eight dice per territory.

This one rule shapes everything. Fragmented, scattered territory generates almost
nothing. A solid connected bloc snowballs.

**Shrines:** each player starts with one special territory — their shrine. Shrines:

- Cap at 10 dice instead of 8
- Never drop below 2 dice after an attack (even on loss)
- Always receive +1 die at reinforcement before random dice are distributed
- Project a bonus: each adjacent own territory also gets a guaranteed +1 die per turn

Losing your shrine collapses your reinforcement safety net. Protecting it while
threatening your opponent's shrine is a constant background pressure.

---

## Why the rules work

The reinforcement rule creates an **economy that punishes overextension**.

Expand recklessly and you gain territories, but split your group — so your reinforcement
income drops. Your opponent, holding a tighter bloc, outpaces you in dice generation and
eventually rolls you back.

This means the interesting decisions aren't "should I attack?" but:
- Which attack preserves my group's contiguity?
- Which enemy cut would split *their* largest group in half?
- When is a territory worth taking if it disconnects me from my main bloc?

Corners and peninsulas are naturally defensible because they limit the number of fronts.
Chokepoints — single territories that connect two halves of someone's empire — are
high-value targets for exactly that reason.

---

## The five Guardians

Guardians are asymmetric faction abilities chosen at game start. Each bends one aspect
of the economy differently.

---

### Hippo — Tide Surge

**Passive:** at end of turn, chooses one territory manually to receive the first bonus
die (instead of it landing randomly).

**Active (Tide Surge):** place +2 dice on any owned territory immediately. Cooldown: 2
turns.

*Design intent:* rewards territorial awareness. A human player who knows which front
needs reinforcing gets more value from the passive than an AI playing randomly. Tide
Surge lets Hippo shore up a crumbling front or spike a territory before a critical
attack.

---

### Hedgehog — Spine Shield

**Passive:** bonus dice at reinforcement go to the weakest frontline territories first
(lowest dice among territories adjacent to enemies), rather than randomly.

**Active (Spine Shield):** designate one territory as shielded. If it is attacked this
turn, the attacker's dice are reduced by 2 for that attack. Cleared at the start of your
next turn. Cooldown: 2 turns.

*Design intent:* a defensive faction that's hard to crack when playing cautiously.
The passive means frontline territories stay topped up without manual intervention.
Spine Shield punishes a telegraphed attack on a key chokepoint.

---

### Fox — Stored Critical

**Passive:** every other turn, +1 die is banked into a stored reserve (max 3). From any
border territory (one whose hexes touch map edge or interior holes), Fox can attack
territories two hops away — flanking enemies who thought they were safe behind a buffer.

**Active (Critical Strike):** spend all stored dice on one attack as a bonus before
rolling. The critical fires immediately; stored pool resets to zero.

*Design intent:* high-risk, high-reward. The 2-hop flanking passive opens unexpected
attack vectors that opponents don't defend. The stored critical creates a timing element —
hold it until you have 3 stored dice, then strike somewhere devastating.

---

### Owl — Dice Transfer

**Passive:** can attack territories two hops away from any owned territory (not just
border territories — full-board reach). Owl sees the whole map as a potential front.

**Active (Dice Transfer):** move all dice from one owned territory to an adjacent owned
territory. No cooldown period makes this the most flexible repositioning tool in the game.

*Design intent:* Owl is a manoeuvrability faction. The 2-hop passive means Owl can
project force from behind the front line, making every owned territory a potential
launch point. Dice Transfer lets Owl consolidate a weak position or suddenly spike a
territory for a surprise attack.

---

### Turtle — Iron Rush

**Passive:** when an attack is lost, the defending territory gains +2 dice from the
attacker (in addition to surviving). Turtle is hard to grind down.

**Active (Iron Rush):** declare before attacking. If the attack is lost, the attacking
territory keeps 3 dice instead of dropping to 1.

*Design intent:* a resilience faction. Attacking into Turtle is expensive — successful
defence actively strengthens them. Iron Rush makes Turtle's attacks less punishing to
fail, enabling aggressive plays that would be suicide for other factions.

---

## Luck vs. skill

Rolling eight dice against two still means you can lose. A run of bad rolls can unravel
a dominant position. The randomness isn't a flaw — it's the tension. It means no
position is ever truly safe, and no deficit is ever truly hopeless. Tactical positioning
improves your odds dramatically, but it never eliminates risk.

The game is honest about this. A 6v1 attack is the right call even though it can fail.
The expected value is the only thing a player can optimise. See [math.md](math.md) for
the numbers.

# Technology

## Architecture overview

The game is a single `index.html` file served by nginx from a Kubernetes ConfigMap.
No server, no framework, no build dependencies at runtime — just a browser loading one
file.

The stats service is a separate FastAPI backend with a PostgreSQL database, running as a
standard Kubernetes deployment. The game posts telemetry events to it in the background.

```
Player browser
    │
    │ loads index.html (nginx / k8s ConfigMap)
    │
    ├─── renders game (canvas + DOM)
    │
    └─── POST /event  ──►  game-stats service (FastAPI)
                                    │
                                    └──► PostgreSQL
                                              │
                                              └──► /  dashboard (embedded HTML)
```

---

## Single-file build

The game is developed as multiple source files under `src/` for readability, then
compiled into a single `index.html` for deployment. A Python build script inlines
`src/style.css` and every `src/js/*.js` file in explicit load order:

```
telemetry.js   → event posting
constants.js   → CW/CH, NUM_TERRITORIES, PLAYER_COLORS, GUARDIANS
rules.js       → all tunable constants (MAX_DICE, ability cooldowns, etc.)
dom.js         → DOM element refs
state.js       → mutable globals: territories[], players[], game{}
hex.js         → hex math, territory outline computation
map.js         → BFS territory flood-fill → generateMap()
players.js     → starting dice distribution, home territory selection
game.js        → resolveAttack(), computeReinforcementSteps(), guardian hooks
ai.js          → runAI() — greedy attacker with Owl-aware gap targeting
turns.js       → endTurn(), animateReinforcements()
render.js      → three-pass canvas draw: fill → borders → labels
input.js       → mouse handlers, button listeners
init.js        → showGameOver(), initGame()
```

Load order is explicit because all files share a global scope — no modules, no bundler.
The constraint (a single static HTML file with zero external dependencies) was
intentional: deployment is one `kubectl rollout restart`, the entire game fits in a
ConfigMap, and it works offline.

**Deployment is ~5 seconds:** build script regenerates `index.html`, deploy script
patches the ConfigMap and restarts the pod.

---

## Map generation

Maps are built from a hex grid. The generation process:

1. **Seed placement** — scatter territory seeds across the hex grid with a minimum
   separation distance (controlled by `MAP_SEED_SPREAD_MULT`).

2. **BFS flood-fill** — each seed expands outward, claiming adjacent unclaimed hexes.
   Territories grow simultaneously, competing for space, until no unclaimed hexes remain.

3. **Hole punching** — 2–4 interior holes (3–10 hexes each) are removed from the map
   to create irregular terrain and interior coastlines.

4. **Acceptance criteria** — a generated map is accepted only if every territory has at
   least 5 hexes (`MAP_MIN_HEXES_PER_TERR`) and at least 2 neighbours
   (`MAP_MIN_NEIGHBORS`). Rejected maps are regenerated. The `maps` table in the
   database records how many attempts each accepted map required.

The result is irregular, organic-looking territory shapes with jagged borders — unlike
the grid-straight regions you'd get from a Voronoi or regular partition. Internal hex
edges within a territory are hidden; only the outer border of each region is drawn, so
territories read as solid coloured shapes rather than hex grids.

---

## All game state is globals, mutation is explicit

The game uses one pattern throughout: a single mutable `game{}` object plus two global
arrays (`territories[]`, `players[]`). Every function reads from and writes to these
directly.

This is unusual by modern standards — deliberately so. The game is small enough that a
reactive or immutable pattern would add more complexity than it removes. The rendering
pipeline is one function (`render()`) called on every state change. There is no virtual
DOM, no diff, no reactivity layer. Canvas is redrawn from scratch on every call.

The payoff: the entire game state at any point in time is completely legible. No
closures, no hidden state, no subscriptions. Debugging is `console.log(game)`.

---

## Telemetry

Five event types are posted to the stats service:

| Event | When | What's captured |
|-------|------|----------------|
| `map_generated` | after map creation | territory count, avg/min territory size, generation attempts, accepted |
| `game_start` | when game begins | map ID, player count, all guardian selections, IP address |
| `attack` | on every attack | turn number, attacker/defender player IDs, dice counts, sums rolled, outcome |
| `elimination` | when a player is knocked out | turn number, guardian eliminated, players remaining |
| `game_end` | on win or abandon | winner guardian, total turns played, abandoned flag |

All events carry a `gameId` so they can be joined. Maps carry a `mapId` so game length
can be correlated with map topology.

The schema is append-only. Nothing is deleted or updated — each event is an immutable
record of something that happened. The dashboard queries are all aggregations over the
raw event stream.

---

## Stats dashboard

The dashboard is a FastAPI endpoint that returns a self-contained HTML page with
Chart.js embedded. Sections:

- **Overview** — games played, human win rate, average turns, attack win rate, abandoned
  count
- **Activity** — games per day (7-day chart), game duration histogram
- **Death spiral analysis** — when players abandon (by turn), first-mover win % by
  player slot
- **Attack behaviour** — win rate by dice margin (attack − defence), human vs AI attack
  quality
- **Guardian intelligence** — win rate, pick rate, avg attacks/game, survival to 50+
  turns, avg turns on win — all per guardian, human players only
- **Elimination intelligence** — when the first elimination happens, guardian fate
  (elimination order and survival rates)
- **Map influence** — territory count vs game length, attack efficiency heatmap

All data is queried live from PostgreSQL on page load. No caching, no pre-aggregation —
the dataset is small enough that this is fine.

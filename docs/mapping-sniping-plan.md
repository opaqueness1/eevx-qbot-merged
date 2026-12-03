# Mapping feed + sniping integration (plan)

Status: **plan / not yet implemented**
Branch: `dev-mapping`
Scope: how the Eevx-QBOT fork consumes a local Unown#/Golbat scan feed for
sniping, layered over the in-game fallback. Backed by our own deviceless
(Lunala) mapping stack.

---

## 1. Background — how Eevx originally worked

From field reports + the decompiled agent:

- **Eevx's sniping never scanned by itself.** It consumed a pre-computed map feed.
- The feed was **Bpost mapping** (a person running a Unown#-style map). That backend
  already knew each spawn's **IVs**, so the sniper could show "instant hundos by
  anchor + radius" — it was *looking up* known spawns, not finding them.
- **Dainzs** (Eevx author; "Copyright (c) 2026 Dainzs" in the agent header) ran
  **~7 phones** for his own mapping — used **only during events when Bpost's map
  was thin**. So the real-world pattern was always:
  **external map feed first → own-device coverage as fallback.**

This plan reproduces that pattern with our own infrastructure:

| Eevx era | This plan |
|---|---|
| Bpost's map | **Our Golbat feed** (Unown# stack: Lunala→Golbat→DB/ReactMap) |
| Dainzs' 7 phones | **Deviceless Lunala workers** (fallback coverage) |
| Sniper consumed Bpost feed | Connector reads Golbat → sniping targets |
| Sniping fallback when feed thin | **In-game map-cell scan** (existing agent path) |

**pogocoordinates.com** was evaluated and **scrapped** — free tier caps at 10
results/search, no bulk feeds; our own Golbat is strictly better and we control
sweep freshness. (Kept only as an optional manual/global locator, not in the
automated path.)

---

## 2. Two-tier sniping design

Single sniping scenario run, **3 km radius max** (matches raid cap). Order:

```
FEED PASS  (fast, cheap — no travel, no encounter)
  └─ query Golbat for spawns in radius matching filters
  └─ build snipingRoute targets (carry feed IVs/level/size/gender/cp/pvp/expiresAt)
  └─ agent teleports to each, waits cooldown/settle, opens the exact encounter
  └─ verifies: actualIvs vs feedIvs, level, size, gender, cp, shiny, background
     (stale feed data is caught here; expired spawns skipped via despawn_at)

FALLBACK PASS  (slower — in-game scan, only for what the feed didn't cover)
  └─ if feed exhausted / empty / stale for radius
  └─ scan map cells (get_AllCellWildPokemon) for matching species in area
  └─ teleport → open encounter → check IV/size/level/etc (existing Zenith-style path)

LOOP / WRAP per the agent's existing route engine, respecting travel cooldown.
```

Rationale: the feed gives **free instant hits** (Golbat already has IVs); the
in-game sweep **guarantees the radius is fully checked**. This is exactly the
Bpost→Dainzs fallback model.

---

## 3. Feed source: Golbat (our stack)

Our stack (see `pokemon-go-mapping` repo): `Lunala/Cosmog → Golbat → MariaDB/ReactMap/webhooks`.

- **Golbat** = the feed. It parses raw spawns **with IVs**, caches in-memory,
  writes DB, and emits `pokemon_iv` webhooks. Ports `:9001` HTTP, `:50001` gRPC.
- The connector queries Golbat (HTTP in-memory API or a thin local service fed by
  webhooks) for spawns within radius + filters, then marshals to the target schema.

### Golbat field → sniping target mapping

| Sniping target field | Golbat / scan field | Notes |
|---|---|---|
| `encounterId` | `encounter_id` | dedupe + in-game verify |
| `pokemonId` (+ form) | `pokemon_id`, `form` | species/form filter |
| `cp` | `cp` | filter (cp range) |
| `iv{attack,defense,stamina}` | `raw_iv` "a/d/s" / `atk_iv,def_iv,sta_iv` | split into 3 ints |
| (percent) | `iv_percent` | quick range filter |
| `level` | `level` | **new filter, see §4** |
| `size` | `size` | 1–5 = XXS..XXL (see §4) |
| `gender` | `gender` | 1–3 enum |
| `expiresAt` | `despawn_at` | staleness / despawn skip |
| `latitude/longitude` | `lat/lon` (or reveal) | coords |
| `onlyShiny` / `shiny` | `shiny` | shiny filter |
| `requireBackground` | `background` | background filter |
| PvP (future) | `pvp` | see §4 |

> Confirmed against live API shape: results carry
> `encounter_id, pokemon_id, pokemon_name, form, costume, cp, level, raw_iv,
> iv_percent, gender, size, weather_boosted, despawn_at, reveal_code,
> distance_km, pvp, shiny, background`. Golbat's schema is a superset.

---

## 4. Filters — what exists, what to add

Current sniping `catchPolicy` (decompiled agent v3.4.426) supports:
`cp {min,max}`, `iv {min,max}` (**0–100 %**), `exactIvs [ {attack,defense,stamina} … ]`
(**up to 32 combos, each 0–15**), `gender` (0–3), `size` (1–5 = XXS..XXL),
`onlyShiny`, `requireBackground`, and per-target `requiredFormId`.

Match decision order: `species → iv-range → exact-ivs → form → gender → size →
cp-range → onlyShiny → background → matched`.

### 4a. Full IV range 0/0/0 → 15/15/15 (nundo → hundo → anything between)

Already possible **today**, two ways:
- **`exactIvs`** — list of exact combos (≤32). Hunts 0/0/0, 1/1/1, 0/15/0, … 15/15/15.
- **`iv {min,max}`** — percentage range 0–100 (broad net; exactIvs for precision).

No code change needed for IV hunting. The connector just emits the combos/ranges
from the user's filter into `exactIvs` / `iv`.

### 4b. Level filter — **to add**

Level **is already read from the encounter** (`level: e.level>=1&&e.level<=55?
Math.round(e.level*2)/2:0`, half-levels), but it is **not** in `catchPolicy`.
Add:
- `catchPolicy.levelMin` / `levelMax` (integers 1–55; half-levels optional).
- One line in the match chain: `… → level-range → …`; plus validation.
Small, low-risk change.

### 4c. Size + gender — supported now
- `size` 1–5 = **XXS, XS, M?, XL, XXL** (1=XXS, 5=XXL; mid values per game).
- `gender` enum 0–3.

### 4d. PvP IVs — **future, but cheap to enable**

Two options:
1. **No code change:** precompute the exact PvP IV combos (from another site /
   our DB) for the target species+league+cp-cap and feed them via `exactIvs`.
2. **Cleaner:** add a `pvpRankMax` (or per-league `pvp {great,ultra,master}`)
   filter. Rank data is computed from species base stats + level + IVs; we can
   compute client-side in the connector and pass a `pvpRank` field, or add the
   filter to the agent.
Not needed now; design so it can slot in without reworking the route model.

---

## 5. Sweep intervals

Two distinct clocks — define both.

### 5a. Scanner sweep (Lunala → Golbat) — the feed freshness

Determines how current the feed is per area.

- **Target freshness:** **90 % of area fresher than ~30 min** (from mapping plan Phase 3 gate).
- **Game mechanics:** map cell ≈ 0.5 km; one GMO covers a ring of cells around the
  worker. A **3 km** sweep ≈ a grid of ~90–110 half-km cells.
- **Per-GMO latency:** ~2–3 s; **account cooldown / `location_delay` ~10 s** dominates.
- **One worker, one 3 km sweep:** ~100 cells × 10 s ≈ **~17 min** raw (plus retry).
- **Formula:** `sweep_interval ≈ max(30 min, cells × delay / workers_in_area)`.
- **Practical:** 1 worker ≈ 17 min/3 km (borderline vs 30-min gate); **2 workers**
  comfortably inside 30 min.
- **3 km = max per-sweep range** (as given); larger areas = more workers or more passes.

### 5b. In-game sweep (agent fallback) — encounter turnaround

- Per candidate: teleport + `settleUntil` (~1–2 s) + **travel cooldown** +
  encounter load + catch/leave ≈ **5–15 s** each.
- So N fallback candidates ≈ N × ~10 s. Feed pass usually covers most, so fallback
  is only for gaps — inherently slower, acceptable.

### 5c. Worker capacity and scaling (Lunala)

- **Lunala has no hard cap on workers or devices** (unlike Cosmog's free-tier
  limits). Practical guidance: **≤ ~16 workers per device** by default; up to
  **32** with a custom plan from Sylvie (Cosmog/Lunala author).
- Therefore **sweep interval can be driven down by adding workers**:
  `sweep_interval ≈ max(30 min, cells × delay / workers_in_area)` — with 4–8
  workers per 3 km area, a sweep drops well under the 30-min gate and supports
  larger or more numerous areas.
- **Account supply is the real constraint, not worker slots.** Plan (in progress):
  1. Finish the **PTC generator** project.
  2. Buy **Outlook email accounts** → generate **PTC accounts** from them.
  3. Run accounts through **Dragonite's leveler/route tool**.
  4. Once an account reaches **level 31**, it is eligible to **begin scanning**.
- Once the PTC pipeline is producing level-31 accounts, scale workers upward to
  tighten freshness / cover more areas. Until then, size areas around the small
  current worker pool.

---

## 6. Configuration knobs (proposed)

| Key | Default | Meaning |
|---|---|---|
| `feedEnabled` | true | use Golbat feed pass |
| `feedFirst` | true | feed before in-game fallback |
| `feedUrl` | local Golbat | HTTP base for feed query |
| `feedMaxAgeMinutes` | 15 | ignore spawns older than this |
| `fallbackEnabled` | true | in-game scan when feed thin |
| `sweepRadiusM` | 3000 | max radius (≤3000) |
| `ivRange {min,max}` | – | 0–100 % |
| `exactIvs[]` | – | ≤32 combos (0/0/0 … 15/15/15) |
| `levelMin` / `levelMax` | 1 / 55 | **new filter** |
| `sizeAllow[]` | all | subset of 1–5 (XXS..XXL) |
| `genderAllow[]` | all | subset of 0–3 |
| `cpRange {min,max}` | – | cp filter |
| `onlyShiny` / `requireBackground` | false | flags |
| `pvpRankMax` (future) | – | per-league rank cap |
| `cooldownSeconds` | per-worker | travel cooldown |

---

## 7. Implementation touch points (no code yet)

1. **Connector service** (new, small): polls/subscribes Golbat → HTTP endpoint the
   app/agent can call → returns target list in the sniping schema. Or webhook
   collector (`pokemon_iv`) keeping a rolling in-radius list.
2. **Route population:** populate `snipingRoute` (targets) from the connector before
   the in-game fallback.
3. **Fallback wiring:** when feed pass reports exhausted, enter the existing
   map-cell scan path (`get_AllCellWildPokemon`) within `sweepRadiusM`.
4. **Agent change:** add `levelMin/levelMax` to `catchPolicy` (validation + one
   match step). Everything else exists.
5. **Native/app:** expose the new settings (level, exactIvs, size/gender allow,
   feed toggles, radius) in the sniping config UI; pass through to the scenario
   request.
6. **Version note:** deviceless **Lunala ceiling = 0.435.1** (Cosmog 0.437.0). Keep
   workers on the supported version. Current device PoGO is 0.439.0 — irrelevant
   while deviceless/Lunala, but flag it for the playing side later.

---

## 8. Open decisions

1. Connector transport: HTTP query vs webhook-collector cache (lean toward
   webhook collector — lower latency, no polling load on Golbat).
2. Sweep sizing for target areas (1 vs 2 workers per 3 km; how many areas).
3. Exact `size`/`gender` enum values to expose in UI.
4. PvP: enable via `exactIvs` first (no code) or add `pvpRank` filter now?
5. Whether feed pass should also verify on encounter (it does, via actualIvs vs
   feedIvs) or trust fresh feed (probably verify — cheap safety).
6. Worker ramp plan: how many level-31 accounts to target once the PTC generator +
   Dragonite leveler pipeline is producing, and how to allocate workers across
   areas (≤16/device default, up to 32 with a Sylvie custom plan).

---

## 9. Summary

- **Feed = our Golbat** (modern Bpost), **fallback = in-game scan** (modern Dainzs
  phones). Two-tier, feed-first. pogocoordinates scrapped.
- **IV 0/0/0–15/15/15 + any combo**: supported now (`exactIvs` / `iv`).
- **Size, gender, cp, form, shiny, background**: supported now.
- **Level**: add `levelMin/levelMax` (value already read) — tiny change.
- **PvP**: future; slot via `exactIvs` now or a `pvpRank` filter later.
- **Sweep**: feed freshness target ≤30 min (1 worker ~17 min/3 km; 2 workers safe);
  in-game fallback ~5–15 s/candidate; 3 km max per sweep.
- **Workers**: Lunala has no hard worker/device cap (≤16/device default, up to 32
  with a Sylvie custom plan). Real constraint is account supply — PTC generator →
  Outlook emails → PTC accounts → Dragonite leveler → level 31 → scanning; scale
  workers as accounts come online.

# 03 · Progression & Stages

> *From a leaky one-belt garage to a glowing world map of squishy factories — the player climbs 7 Stages, and prestige lets them re-climb the early ones in a blink.*

This document defines the **7 Stages** of **Squishy.co**, the gates between them, the pacing across a player's lifetime, and how automation gradually turns the game from *thumb-busy* to *hands-off-but-optimizable*. All numbers follow canon (see `08-economy-and-balancing.md`).

---

## 1. The 7 Stages at a Glance

```
   1 🚗 Garage ─► 2 🎨 Starter ─► 3 🏭 Indie ─► 4 📦 Warehouse ─►
   Studio          Factory       Distribution
                                       │
   5 🏢 Office Tower ─► 6 🌆 Mega HQ ─► 7 🌍 Global Distribution Network
                                          (endgame, world map)
```

| Stage | Name | Lines | Emp. Slots | Automation | New "toy" |
|-------|------|:-----:|:----------:|------------|-----------|
| 1 | 🚗 The Garage | 1 | 1 | Manual tap | The first squish |
| 2 | 🎨 Starter Studio | 2 | 2 | Manual + auto-collect | A **2nd line** |
| 3 | 🏭 Indie Factory | 3 | 3–4 | **Automation I** (auto-collect all) | **Machine tiers** + roster |
| 4 | 📦 Distribution Warehouse | 4 | 4–5 | Auto-collect + bulk shipping | **Branching conveyors** + bulk |
| 5 | 🏢 Squishy Office Tower | 4 (+depts) | 6 | **Automation II** (auto-balance) | **Departments** + Followers boom |
| 6 | 🌆 Mega HQ | multi-floor | 8 | **Automation III** (full idle) | **Executives** 🦫 + factory floors |
| 7 | 🌍 Global Distribution Network | world-wide | many | Full idle + regional auto | **World map** + regional trends |

---

## 2. Stage Details

### Stage 1 — 🚗 The Garage *(start)*

- **Theme & art vibe:** A cozy, slightly messy single-car garage. Cardboard boxes, a string of fairy lights, a beanbag. Warm afternoon light, lo-fi hum. Everything is *small and hopeful*.
- **What unlocks:** 1 production **line**, **1 employee slot**, the **Bread Squishy** blueprint. The full 6-machine line exists but most stations start at Lv1.
- **Gate to reach:** *Starting state.* ~**50 coins**, 1 **Foam Mixer Lv1**, 1 **Hamster Intern** 🐹.
- **The "new toy":** **the first squish itself** — discovering that producing → shipping → coins feels *so good*.

```
   [Foam]→[Press]→[Paint]→[Scent]→[Pack]→[🚚 Ship]
     🐹  one line, fairy lights, beanbag in the corner
```

### Stage 2 — 🎨 Starter Studio

- **Theme & art vibe:** Moved into a rented studio room. A proper workbench, a mood board on the wall, a second window. Tidier, brighter pastels. "We're a *real* tiny company now."
- **What unlocks:** **2nd production line**, **2nd employee slot**, **auto-collect** for shipped batches (no more tapping every truck).
- **Gate to reach:** Stage flag + ~**1,000 Followers 📈** (also unlocks Uncommon blueprints) + reinvested Coins. The 2nd line costs **lineCost(2) = 2,500 × 8¹ = 20,000 coins**.
- **The "new toy":** **a SECOND LINE** — run two squishies at once (e.g. Bread + an Uncommon), the first taste of parallel production and "which line gets the trend?"

```
   Line 1: [F]→[P]→[Pa]→[Sc]→[Pk]→🚚    🐹
   Line 2: [F]→[P]→[Pa]→[Sc]→[Pk]→🚚    🐸
   mood board • two windows • auto-collect ✓
```

### Stage 3 — 🏭 Indie Factory

- **Theme & art vibe:** A small leased unit with concrete floors, a roller door, branded crates. The first "factory" feeling — but still cute, with potted plants and an employee break corner.
- **What unlocks:** **3rd line**, **3rd–4th employee slots**, **machine tiers** (each of the 6 stations can be upgraded to higher *tiers*, not just levels), the full **employee roster** opens (you can now meet 🦦 Otter Engineer & 🐼 Panda Manager), and **Automation I = auto-collect everything** across all lines.
- **Gate to reach:** Stage flag + ~**25,000 Followers** (unlocks **Rare** blueprints) + Coins. 3rd line = **lineCost(3) = 2,500 × 8² = 160,000 coins**.
- **The "new toy":** **machine tiers + the roster** — suddenly stations *transform* into bigger, shinier versions, and you assemble a little team with complementary traits.

```
   L1 ████→🚚   L2 ████→🚚   L3 ████→🚚
   🐹 🐸 🦦 (+1)   roller door • plants • break corner
   TIER ▲ on each station • Automation I: auto-collect ✓
```

### Stage 4 — 📦 Distribution Warehouse

- **Theme & art vibe:** A big warehouse with high shelving, forklifts (driven by employees!), pallet racks, skylights. Busy but still wholesome — a capybara naps on a beanbag pile of plushies.
- **What unlocks:** **4th line** (now at the canonical **4 lines**), **4th–5th employee slots**, **branching conveyors** (one feeder station can split into multiple downstream belts), and **bulk shipping** (the Shipping Dock sends *pallets* of squishies per truck).
- **Gate to reach:** Stage flag + ~**400,000 Followers** (unlocks **Epic** blueprints) + Coins. 4th line = **lineCost(4) = 2,500 × 8³ = 1,280,000 coins**.
- **The "new toy":** **branching conveyors + bulk shipping** — the line stops being a straight pipe; you route flow and ship in pallets, multiplying `qty` per shipment. The first time the bottleneck math gets *spicy*.

```
        ┌─►[Pa]→[Sc]┐
   [F]→[P]           ├─►[Pk]→🚚🚚🚚 (bulk pallets)
        └─►[Pa]→[Sc]┘
   4 lines • forklifts • skylights • napping capy
```

### Stage 5 — 🏢 Squishy Office Tower

- **Theme & art vibe:** A glossy pastel mid-rise. Glass elevators, a rooftop garden, a marketing floor with neon "Go Viral" signage. The brand has *clout*. This is where the company becomes a media darling.
- **What unlocks:** **Departments** (e.g. R&D, Marketing, Logistics — passive buff hubs you staff and level), a **6th employee slot**, the **Followers boom** (Fox Marketer 🦊 + Marketing dept make `followerMult` snowball), and **Automation II = auto-balance** (the game can auto-route upgrade spend to keep lines balanced if you let it).
- **Gate to reach:** Stage flag + ~**5,000,000 Followers** (unlocks **Legendary** blueprints) + Coins.
- **The "new toy":** **departments + the Followers boom** — staffing a whole Marketing floor and watching `followerMult = 1 + √(F/50000)` visibly accelerate. The meta-game (social clout) takes the wheel.

```
   ┌─────────────────┐  rooftop garden 🌿
   │ R&D │ MKTG │ LOG │  glass elevators
   │ 🐸  │ 🦊🦊 │ 🦦  │  "Go Viral" neon
   ├─────────────────┤
   │ 4 lines (auto-balance ✓) → 🚚🚚 │
   └─────────────────┘
```

### Stage 6 — 🌆 Mega HQ

- **Theme & art vibe:** A sprawling corporate campus / mega-building with **several factory floors**, a glass atrium, a fountain shaped like a squishy, and an executive suite. Awe-inspiring but still soft and pastel — kawaii capitalism at scale.
- **What unlocks:** **multiple factory floors** (each floor = its own set of lines), an **8th employee slot**, **executives** — the **🦫 Capybara Executive** arrives, granting a *huge global multiplier* — and **Automation III = full idle** (auto-collect + auto-balance + auto-ship; the factory runs itself).
- **Gate to reach:** Stage flag + very high Followers + Coins (deep into Legendary territory, approaching Mythic access via the **Squish Lab/Capsule** route).
- **The "new toy":** **executives + factory floors** — promoting a Capybara Executive 🦫 for a chunky global mult, and stacking floors so production is genuinely *vast*. The game now plays beautifully on its own.

```
   FLOOR 3  ████ ████ ████ → 🚚🚚  🦫 exec suite
   FLOOR 2  ████ ████ ████ → 🚚🚚  atrium fountain
   FLOOR 1  ████ ████ ████ → 🚚🚚  Automation III: full idle ✓
```

### Stage 7 — 🌍 Global Distribution Network *(endgame)*

- **Theme & art vibe:** Zoom out to a **world map** dotted with glowing squishy factories across regions. Day/night sweeps the globe; little planes carry pallets between continents. Cozy-cosmic: your empire seen from orbit.
- **What unlocks:** **factories worldwide** (place/level regional factories), **regional trends** (different themes peak in different regions simultaneously — chase several at once), and the deepest **Squish Lab** nodes. Effectively unlimited employee/automation scaling.
- **Gate to reach:** Stage flag + endgame Followers + Coins; typically multiple prestige cycles deep.
- **The "new toy":** **the world map + regional trends** — the ultimate "Ride the Trends" power fantasy: managing a planet of factories, each surfing its own local hype curve. This is the long-tail, prestige-fueled endgame.

```
        🌍  N.America[🏭🔥]   Europe[🏭]   Asia[🏭🔥🔥]
            S.America[🏭]      Africa[🏭]   Oceania[🏭🔥]
        regional trends peak independently • planes ✈ carry pallets
        endgame: prestige loops + deepest Squish Lab nodes
```

---

## 3. Milestone / Pacing Table

Time-to-reach assumes a fresh first playthrough (no prestige carryover). Prestige collapses these dramatically (see §5). Recall: **first prestige reachable in ~45–90 min** of active play.

| Stage | Approx. time-to-reach (first run) | Sessions | Follower gate | Key unlock | Primary multiplier source |
|-------|-----------------------------------|----------|---------------|------------|---------------------------|
| 1 🚗 Garage | 0 (start) | 1st | — | First line & employee | Base production |
| 2 🎨 Starter Studio | ~10–20 min | 1–2 | ~1,000 📈 | 2nd line + auto-collect | Parallel lines + `followerMult` begins |
| 3 🏭 Indie Factory | ~45–90 min *(≈ first prestige)* | 2–4 | ~25,000 📈 | Machine tiers, roster, Automation I | Machine tiers + trait synergies |
| 4 📦 Warehouse | ~Day 1–2 | several | ~400,000 📈 | 4 lines, branching, bulk shipping | Bulk `qty` + Epic blueprints (×15) |
| 5 🏢 Office Tower | ~Week 1 | many | ~5,000,000 📈 | Departments, Automation II | **Followers boom** (`followerMult` snowball) |
| 6 🌆 Mega HQ | ~Weeks 2–4 | many | very high 📈 | Executives, floors, Automation III | Capybara global mult + `globalMult` (prestige) |
| 7 🌍 Global Network | ~Month 1+ | endgame | endgame 📈 | World map, regional trends | Stacked regional trends (×3–10 each) + deep SK |

> **Pacing philosophy:** early Stages are *minutes apart* (constant "new toy" dopamine); mid Stages are *days apart* (the Follower gate does the pacing); the endgame is *prestige-loop infinite*. Each Stage introduces exactly one headline mechanic so the player is never overwhelmed.

---

## 4. Progression Narrative (Pillar Spotlight by Timescale)

| Window | What the player experiences | Foregrounded pillar |
|--------|-----------------------------|---------------------|
| **First 10 minutes** | FTUE in the Garage → first sale → first bottleneck → meet 🐹 Hamster → cross into **Starter Studio** with a 2nd line. "Oh, I get it, and it's *cute*." | **Cozy & Satisfying** |
| **First hour** | Three lines humming in the **Indie Factory**, machine tiers shining, a little team of animals on the floor, Rare blueprints unlocking around 25k Followers. Reaches the **first "Rebrand & Go Viral"** prompt. | **Always Progressing** + **Adorable Employees** |
| **First day** | Pushes into the **Warehouse**: 4 lines, branching conveyors, bulk shipping, Epic squishies (×15). Starts caring about the **Squishypedia** completion %. Likely 1–3 prestiges in. | **Collect Them All** |
| **First week** | The **Office Tower** Followers boom hits; `followerMult` visibly snowballs; departments staffed; chasing Legendary blueprints (5M gate). Trend events become a weekly ritual. | **Ride the Trends** (events) + **Always Progressing** |
| **First month** | **Mega HQ → Global Distribution Network**: executives, full idle, a world map of factories surfing regional trends. Deep in the **Squish Lab** tree; optimizing prestige cadence; hunting Mythics via Capsule/Lab. | **Ride the Trends** (regional) + **Collect Them All** (endgame chase) |

---

## 5. Gating Logic & How Prestige Accelerates Re-Progression

### The 3-part gate

Advancing a Stage requires **all three** conditions — this keeps any single resource from trivializing pacing:

```
   ADVANCE TO STAGE k+1  ⟺
        ┌──────────────────────────────────────────┐
        │ (a) STAGE FLAG: completed Stage k's       │
        │     headline unlock (e.g. built 2nd line) │
        │ (b) FOLLOWERS ≥ threshold  (gates content │
        │     tier: 1k→25k→400k→5M→…)                │
        │ (c) COINS ≥ requirement (afford lineCost / │
        │     tier / department buy-in)             │
        └──────────────────────────────────────────┘
```

- **(a) Stage flag** = a structural milestone (you actually built the thing).
- **(b) Followers** = the *content* gate; it's also the social-meta multiplier, so chasing it is doubly rewarding. **Followers are never purchasable**, so this gate is always *earned*.
- **(c) Coins** = the *spend* gate, driven by `lineCost(k) = 2,500 × 8^(k-1)` for lines, plus `cost(n) = baseCost × 1.12^n` for upgrades/tiers.

| Line | lineCost | Stage it belongs to |
|------|----------|---------------------|
| Line 1 | free (start) | 1 Garage |
| Line 2 | 2,500 × 8¹ = **20,000** (k=2) | 2 Starter Studio |
| Line 3 | **160,000** (k=3) | 3 Indie Factory |
| Line 4 | **1,280,000** (k=4) | 4 Warehouse |
| Line 5+ | **10,240,000** (k=5) and up | 5+ (extra lines / floors) |

### How prestige accelerates re-progression

Pressing **"Rebrand & Go Viral"** resets factory progress (Stages, lines, Coins) but grants **Squish Knowledge 🧠** and **permanently** keeps the **Squishypedia** and **Squish Lab**:

```
   SK_gain   = floor(12 × (LifetimeCoins / 1e9)^0.5)
   globalMult = 1 + 0.02 × totalSK_spent      ← applies to EVERYTHING
```

Each prestige run, the early Stages **melt away faster** because:

1. **`globalMult` compounds** — every coin/sec, every batch, scaled up. Stage 1→3 that took ~90 min now takes minutes.
2. **Squishypedia persists** — you keep all unlocked blueprints, so high-rarity squishies (Epic ×15, Legendary ×40) are available *immediately* on early lines.
3. **Squish Lab nodes persist** — Factory/Brand/Design/Staff/Launch buffs give head-start production, cheaper upgrades, faster Follower gain, and even **starting Coins / a free early line** (Launch branch).
4. **Follower gates feel lower** — with `followerMult` Lab nodes and a Fox-heavy roster, you blast through 1k → 25k → 400k far quicker.

> **Loop feel:** Run 1 = a careful climb. Run 5 = you *blow through* Garage→Warehouse in one sitting and push deeper than ever, because the persistent layers + `globalMult` stack run over run. The early game becomes a satisfying *speedrun*, not a chore.

---

## 6. Automation Tiers Across Stages

The game's "labor" curve goes from **thumb-busy** to **hands-off-but-optimizable**, so late-game is relaxing yet still strategic.

```
   MANUAL TAP ──► AUTO-COLLECT ──► AUTO-BALANCE ──► FULL IDLE
   (Stage 1)      (Stage 2–3)       (Stage 5)         (Stage 6–7)
   you ship &     trucks ship &     upgrade spend     everything runs;
   collect by     coins collect     auto-routes to    you only set
   hand           themselves        kill bottlenecks  STRATEGY (which
                                                       blueprint, which
                                                       trend, when to
                                                       prestige)
```

| Tier | Unlocks at | What it automates | What the player still does |
|------|-----------|-------------------|-----------------------------|
| **Manual tap** | Stage 1 🚗 | Nothing — pure tactile play | Tap "Ship it!", tap "Squish it!" to upgrade, do The Squish |
| **Auto-collect** | Stage 2–3 (Automation I) | Shipping & coin collection across all lines | Choose upgrades, balance bottlenecks, catch trends |
| **Auto-balance** | Stage 5 🏢 (Automation II) | Routing upgrade spend to keep stations balanced | Set blueprints, staff departments, manage Followers/trends, prestige decisions |
| **Full idle** | Stage 6–7 🌆🌍 (Automation III) | Collect + balance + ship + per-floor/region ops | **Pure strategy**: rarity mix, trend chasing (incl. regional), Squish Lab planning, prestige cadence |

> **Design rule:** automation removes *chores*, never *choices*. Even at Full Idle, the high-skill decisions — *which blueprint to run, which trend to ride, when to Rebrand, how to spend SK* — stay firmly in the player's hands. The Optimizer always has a lever; the Idler always gets a tidy welcome-back pile.

---

## 7. Stage Progression Summary Diagram

```
 STAGE   GATE (Followers)   AUTOMATION        HEADLINE TOY        MULT DRIVER
 ─────   ────────────────   ──────────        ────────────        ───────────
 1 🚗    — (start)          manual            first squish        base
 2 🎨    ~1k                +auto-collect     2nd line            parallel + follower√
 3 🏭    ~25k               Automation I      machine tiers       tiers + traits
 4 📦    ~400k              +bulk shipping    branching+bulk      Epic ×15, big qty
 5 🏢    ~5M                Automation II     departments         Followers BOOM
 6 🌆    very high          Automation III    executives 🦫       global mult + SK
 7 🌍    endgame            full idle (regl.) world map           regional trends ×3–10
 ───────────────────────────────────────────────────────────────────────────
 PRESTIGE ("Rebrand & Go Viral") → 🧠 SK → Squish Lab → re-climb faster forever
```

---

*See also: `02-core-gameplay-loop.md` (the loop & FTUE), `08-economy-and-balancing.md` (all formulas & costs), `09-prestige-system.md` (the Squish Lab skill tree), `17-content-roadmap.md` (blueprint & trend rollout).*

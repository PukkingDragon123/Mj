# 02 · Core Gameplay Loop

> *"Squish it!" → watch the line flow → "Ship it!" → numbers go up → "Go Viral" → "Rebrand" → do it all again, bigger.*

This document defines how **Squishy.co** actually *plays* — the macro loop that spans days, the micro-loop that spans seconds, and the feedback chains that make both feel cozy and satisfying. Every number here follows the canon formulas (see `08-economy-and-balancing.md`).

---

## 1. The Macro Loop (9 Steps)

The game is one big satisfying circle. Each lap makes the next lap faster and squishier.

```
                        ┌──────────────────────────────────────────────┐
                        │                                              │
            (1) CREATE squishy designs                                 │
                        │   choose a blueprint to run on a line         │
                        ▼                                              │
            (2) PRODUCE in factory machines ──► Foam→Press→Paint        │
                        │   →Scent→Pack→Shipping (bottleneck = output)  │
                        ▼                                              │
            (3) PACKAGE & SHIP orders  ──► "Ship it!"                   │
                        │   coins = value×qty×trend×follower×quality    │
                        ▼                                              │
            (4) EARN Coins 💰 + Followers 📈                            │
                        │                                              │
                        ▼                                              │
            (5) UNLOCK new squishies (Squishypedia grows)              │
                        │                                              │
                        ▼                                              │
            (6) EXPAND the factory (machine tiers, new LINES)          │
                        │                                              │
                        ▼                                              │
            (7) HIRE & promote employees (kawaii animals)              │
                        │                                              │
                        ▼                                              │
            (8) GO VIRAL through trends ("Go Viral", Trend Radar)      │
                        │   ×3–10 sales while a theme is hot 🔥         │
                        ▼                                              │
            (9) PRESTIGE & repeat  ──► "Rebrand & Go Viral" → 🧠 SK ────┘
                  (Squishypedia & Squish Lab persist)
```

### Step-by-step

| # | Step | What the player *does* | How it *feels* | Systems touched |
|---|------|------------------------|----------------|-----------------|
| 1 | **Create squishy designs** | Picks an unlocked **blueprint** (e.g. Bread Squishy) and assigns it to a production **line**. | "I'm the creative director." A tiny preview squish wobbles in the picker. | Squishypedia, blueprints, rarities, line assignment |
| 2 | **Produce in factory machines** | Watches the 6-machine conveyor run; upgrades the slowest station. | Hypnotic flow; the glowing bottleneck is an itch to scratch. | Production line, bottleneck math, Quality 0–100 |
| 3 | **Package & ship orders** | Lets the Shipping Dock auto-sell, or taps **"Ship it!"** to flush a batch. | A truck pulls away, coins fountain out. *Chunk-chunk.* | Shipping formula, batch selling, offline catch-up |
| 4 | **Earn Coins + Followers** | Collects the payout. | "Cha-ching." Followers tick up = bragging rights & multipliers. | Coins 💰, Followers 📈, followerMult |
| 5 | **Unlock new squishies** | Spends Coins/Followers/Capsules to add blueprints. | "Gotta catch 'em all" dopamine; a new page flips in the Squishypedia. | Squishypedia, follower gates, Capsule Machine 🥚 |
| 6 | **Expand the factory** | Buys machine tiers, then a whole new **line**. | The garage feels small now — time for more belts. | Stages, lineCost, machine tiers, automation |
| 7 | **Hire employees** | Recruits/assigns a 🐹/🐸/🦦/🐼/🦊/🦫 to a slot. | Attachment! A little otter walks in and waves. | Employees, traits, buff auras, slots per Stage |
| 8 | **Go viral through trends** | Reads the **Trend Radar**, switches a line to the hot theme, taps **"Go Viral"**. | Urgent, joyful FOMO: "Oceancore is peaking — GO." | Trend Radar, trendMult 3–10, Trend Tokens 🔥, +Followers |
| 9 | **Prestige & repeat** | When growth slows, hits **"Rebrand"** → **"Rebrand & Go Viral"**. | Bittersweet reset → "I'm so much stronger now." | SK 🧠, Squish Lab, globalMult, persistence |

> **The hook:** each lap of steps 5–9 *permanently* shortens steps 2–4. Prestige (step 9) makes the whole circle spin faster forever via `globalMult = 1 + 0.02 × totalSK_spent`.

---

## 2. The Moment-to-Moment Loop (10–30s Micro-Loop)

This is what the player's thumb is doing on the **Factory screen** minute after minute. The whole point is the **feedback chain** — every action gives instant, juicy, kawaii confirmation.

```
   ┌────────────────────────────────────────────────────────────────┐
   │  WATCH the line flow  (squishies ride the conveyor, bouncing)    │
   │            │                                                     │
   │            ▼                                                     │
   │  SPOT the glowing bottleneck  (slowest station pulses red→amber) │
   │            │                                                     │
   │            ▼                                                     │
   │  TAP "Squish it!" to upgrade that station                        │
   │            │   cost(n) = baseCost × 1.12ⁿ                        │
   │            ▼                                                     │
   │  SEE throughput jump → glow MOVES to the new bottleneck          │
   │            │                                                     │
   │            ▼                                                     │
   │  TAP "Ship it!" → sell a batch → coin fountain 💰                │
   │            │                                                     │
   │            ▼                                                     │
   │  COLLECT → Followers tick 📈 → next upgrade now affordable       │
   └─────────────────────────────► repeat (≈10–30s) ─────────────────┘
```

### The satisfying feedback chain

Every micro-action fires a **multi-sensory payoff** within ~120ms:

| Action | Visual | Audio (ASMR-leaning) | Haptic | Reward |
|--------|--------|----------------------|--------|--------|
| Spot bottleneck | Station glows, others dim slightly | soft "uh-oh" chime | — | clarity ("I know what to do") |
| Tap upgrade | Machine *pops* one size bigger, sparkle burst | satisfying *ka-chunk* + level-up arpeggio | light tap | throughput +X/s, glow relocates |
| Batch ships | Truck rolls out, boxes stack | conveyor *whirr* + door slam | medium tap | coin fountain |
| Collect | Coins arc into the counter | coin *shimmer* | tiny tick | counter rolls up, FOMO for next |
| Quality up | Squishies look glossier, +scent puff | gentle *sparkle* | — | qualityMult inches toward 2.5× |

> **Design rule:** the glow always shows *exactly one* clear next move. The player is never asking "what do I upgrade?" — the line *tells* them. That is the core "cozy optimization" fantasy.

---

## 3. Deep Dive: "Create / Design a Squishy"

You don't model geometry — you **curate and assign**. A "design" = a **blueprint** placed on a **line**.

### Picking a blueprint to run

1. Tap a production **line** → the **Blueprint Picker** slides up (a cute carousel of squishy cards).
2. Each card shows: **art preview** (wobbling on tap), **rarity** (Common→Mythic), **base squishyValue**, and the theme tag (e.g. `Bread`, `Oceancore`, `Frog`).
3. Assign it. The line retools with a short, charming animation; the conveyor starts producing that squishy.
4. **Trend tip:** if the card's theme matches the live **Trend Radar**, it gets a 🔥 badge — assigning it stacks `trendMult` (×3–10).

### Where new designs come from (blueprint sources)

| Source | How you unlock | Gate | Flavor |
|--------|----------------|------|--------|
| **Squishypedia base set** | Earned via Coins/Followers as you grow | Follower gates: Common 0 · Uncommon 1k · Rare 25k · Epic 400k · Legendary 5M | The "main collection" path |
| **Trend Shop** | Spend **Trend Tokens 🔥** during/after events | Token cost per item | Seasonal, themed (Blobfish Week, etc.) |
| **Capsule Machine 🥚** | Open **Mystery Capsules** (gacha) | Capsules from play or IAP | Surprise rarity pulls; only route to some Mythics |
| **Squish Lab 🧠** | Unlock **Design**-branch nodes after prestige | SK spend | Exclusive blueprints + Mythic blueprints |

> **Rarity matters:** value× vs Common — Common ×1, Uncommon ×2.5, Rare ×6, Epic ×15, Legendary ×40, **Mythic/Secret ×120**. Running a higher-rarity blueprint on a fully-upgraded line is the single biggest *coins-per-second* jump available.

```
   BLUEPRINT PICKER (one line selected)
   ┌───────────────────────────────────────────────┐
   │  ◄  [Bread]   [Frog🔥]   [Blobfish]   [Mochi]  ►│
   │      C×1      Uncom×2.5   Rare×6       Epic×15  │
   │      ✓run     [Assign]    [Assign]     🔒5M📈   │
   └───────────────────────────────────────────────┘
        🔥 = matches live trend → bonus sales + Followers
```

---

## 4. "The Squish" — The Tap-to-Deform Minigame

**"The Squish"** is the game's signature *tactile* moment and its most **shareable** clip. It complements idle play; it never replaces it.

### How it works

- Tap-and-**hold** a featured squishy on screen to **deform** it with juicy spring physics — it squashes, jiggles, and *boings* back when released.
- Each satisfying squish grants a **small burst**: a handful of **Coins 💰** + a few **Followers 📈** (people "saw your squish online").
- Combo squishes (rapid, rhythmic) build a tiny "satisfaction meter" for a slightly bigger burst + a sparkle.

### Rate-limiting (so it stays a treat)

| Property | Value | Why |
|----------|-------|-----|
| Squish charges | Regenerate over time (e.g. a small pool that refills) | Prevents tap-spam from replacing the idle economy |
| Per-squish reward | **Small** relative to line output | The factory is the engine; The Squish is the garnish |
| Followers from squishing | Capped per session | Keeps `followerMult` growth tied to *production*, not tapping |
| Shareable hook | One-tap **"share clip"** of your best squish | Free virality → real-world Followers funnel |

> **Pillar served:** *Cozy & Satisfying* (ASMR, spring physics) + *Ride the Trends* (share clips of trending squishies). It's the "fidget toy inside the tycoon."

---

## 5. Session Design

Squishy.co is built for **bursty, low-pressure** play. Three canonical session shapes:

### ⏱️ The 30-Second Check-In

> *Open → grab the welcome-back pile → squish once → close.*

1. **Welcome-back pile**: offline earnings (50% of active rate, capped 2h→8h→24h via Squish Lab/IAP) fountain in. A panda waves.
2. Glance at the **Trend Radar** — is anything peaking?
3. One **"The Squish"** for a Follower nibble.
4. Maybe tap the one glowing bottleneck. Done.

### ⏱️ The 5-Minute Session

> *Catch up → rebalance one line → catch a trend → unlock a squishy.*

1. Collect offline pile.
2. Walk each line, clear glowing bottlenecks (3–6 upgrade taps).
3. If a trend is hot → swap a line to the trending theme, tap **"Go Viral"**.
4. Spend a surplus on the next **Squishypedia** unlock or open a **Capsule**.
5. Check if a new **employee slot** or **line** is affordable.

### ⏱️ The 20-Minute Session

> *Optimize everything → push a Stage → prep or pull a prestige.*

1. Full catch-up + trend setup across all lines.
2. **Min-max**: balance every station so the bottleneck is shared (all lines glowing evenly).
3. Hire/promote employees; match traits to roles (Creative → Paint, Efficient → cost).
4. Grind toward the next **Stage gate** (Coins + Followers).
5. Evaluate **"Rebrand & Go Viral"**: is `SK_gain = floor(12 × (LifetimeCoins/1e9)^0.5)` worth the reset? If yes → prestige → spend SK in the **Squish Lab** skill tree.

---

## 6. First Session (FTUE) — Beat-by-Beat (First ~3 Minutes)

Starting state: **The Garage**, 1 **Foam Mixer Lv1**, 1 **Hamster Intern**, **Bread Squishy** unlocked, ~**50 coins**. The whole FTUE secretly teaches **the bottleneck**.

```
 0:00  COLD OPEN — a single Foam Mixer plops a raw Bread Squishy blob.
       It rides a short conveyor. Soft music, pastel garage. Cursor glows
       on the squishy.  ── "Squish it!" prompt
        │
 0:15  FIRST SQUISH — player taps the blob; it jiggles (The Squish teaser).
       +a few coins. "Aaah, satisfying." (Teaches: tapping feels good.)
        │
 0:30  FIRST PRODUCTION — the line runs one squishy to the Shipping Dock.
       A box forms. Big friendly button pulses: ── "Ship it!"
        │
 0:45  FIRST SALE — player taps "Ship it!"; tiny truck rolls out, coins
       fountain. Counter rolls 50 → ~80. (Teaches: production → coins.)
        │
 1:00  FIRST UPGRADE — Foam Mixer glows (it's the only/​slowest station).
       Tooltip: "Your Foam Mixer is the bottleneck — upgrade it!"
       Player taps ── "Squish it!" → Mixer pops bigger, output up.
       (Teaches: THE BOTTLENECK = the slowest station, and it glows.)
        │
 1:30  MEET HAMSTER INTERN 🐹 — a hamster scurries in, waves, hops onto
       the line. Speed buff visible (squishies move faster). 
       "Meet your first employee! Hamsters are fast all-rounders."
       (Teaches: employees walk the floor & buff the line.)
        │
 2:00  SECOND BOTTLENECK — now Shipping is the slow station (it glows).
       Player upgrades it. Glow MOVES. (Teaches: bottleneck relocates →
       you must BALANCE the line, not spam one machine.)
        │
 2:30  TREND TEASE — the Trend Radar blips in the corner: "🔥 Frog Summer
       starts soon!" A locked Frog blueprint shimmers behind a 1k 📈 gate.
       "Produce trending themes for ×3–10 sales!" 
       (Teaches: trends + Followers gate future content — a goal to chase.)
        │
 3:00  HANDOFF — player has: shipped, upgraded twice, met an employee,
       balanced a bottleneck, seen a trend & a locked goal. The loop is
       legible. Free play begins; soft goal = "reach 1,000 Followers."
```

**Teaching ladder:** tap feels good → production makes coins → glow = bottleneck → upgrade moves the glow → balance the line → employees help → trends + Followers = the long game. No walls of text; the **glow** and the **buttons** do the teaching.

---

## 7. Systems-Interlock Diagram

Everything feeds everything. This is the engine behind "always one more thing."

```
                          ┌───────────────────────────┐
                          │        FACTORY 🏭          │
                          │  6-machine lines, bottleneck│
                          │  Quality 0–100 → ×1.0–2.5   │
                          └───────────┬───────────────┘
                  produces squishies  │  earns Coins 💰 (reinvest → tiers/lines)
            ┌──────────────┬──────────┴──────────┬───────────────┐
            ▼              ▼                     ▼               ▼
   ┌────────────────┐ ┌──────────────┐  ┌────────────────┐ ┌──────────────┐
   │ COLLECTION 📚  │ │ FOLLOWERS 📈 │  │  TRENDS 🔥     │ │ EMPLOYEES 🐹 │
   │ Squishypedia   │ │ followerMult │  │  Trend Radar   │ │ walk floor,  │
   │ rarities ×1–120│ │ =1+√(F/50000)│  │  trendMult 3–10│ │ buff auras   │
   └───────┬────────┘ └──────┬───────┘  └───────┬────────┘ └──────┬───────┘
           │                 │                  │                 │
   higher-rarity      gates blueprint     producing hot      Fox 🦊 → +Followers
   blueprints →       unlocks & trend      theme → ×sales,    Frog 🐸 → +Quality
   bigger sales       tiers; meta mult     +Followers,        Otter 🦦 → +throughput
           │                 │              +Trend Tokens 🔥   Panda 🐼 → automation
           │                 │                  │             Capy 🦫 → +globalMult
           └────────┬────────┴─────────┬────────┴─────────────────┘
                    ▼                  ▼
            ┌───────────────────────────────────────┐
            │           PRESTIGE 🧠                  │
            │  "Rebrand & Go Viral" → SK             │
            │  SK_gain=floor(12×(LTC/1e9)^0.5)       │
            │  globalMult = 1 + 0.02×totalSK_spent   │
            │  → Squish Lab tree:                    │
            │    Factory · Brand · Design · Staff ·  │
            │    Launch                              │
            └───────────────┬───────────────────────┘
                            │  globalMult boosts EVERYTHING
                            └────────────► back into FACTORY (faster laps)
   (Squishypedia & Squish Lab PERSIST across every Rebrand)
```

### Interlock cheat-sheet

| This system… | …feeds this system | …via |
|--------------|--------------------|------|
| Factory output | Coins, Followers | sales formula (`value×qty×trend×follower×quality`) |
| Collection (rarity) | Factory output | higher squishyValue (×1 → ×120) |
| Followers | Collection + Trends | unlock gates (1k/25k/400k/5M) + meta `followerMult` |
| Trends | Followers + economy | `trendMult` 3–10, bonus Followers, Trend Tokens 🔥 |
| Employees | Factory + Followers + automation | trait-based buffs (speed/quality/throughput/aura) |
| Prestige | *All of the above* | `globalMult` + persistent **Squish Lab** & **Squishypedia** |

> **Net effect:** the player is always being pulled toward *the next satisfying click* — clear one bottleneck and the glow moves; hit a Follower gate and a new squishy unlocks; catch a trend and coins explode; prestige and the whole machine spins faster. Cozy on the surface, deeply interlocked underneath.

---

*See also: `03-progression-and-stages.md` (the 7 Stages & pacing), `08-economy-and-balancing.md` (every formula), `09-prestige-system.md` (the Squish Lab tree).*

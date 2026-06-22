# 06 · Employee System

> *Your factory isn't just machines — it's a little world of cute animal coworkers who clock in, walk the floor, sip tiny coffees, high-five over a good batch, and (quietly, adorably) make your whole empire run faster.*

This document defines **Squishy.co**'s employees: the six kawaii animal **species**, their personalities and signature abilities, the five rollable **traits**, employee **rarity / levels / Star-Up fusion**, the **assignment** system (station slots, drag-to-assign, the Panda Manager aura, synergy combos), the light cozy **morale** layer, **cosmetics**, and a few ready-made **dream-team rosters**. All numbers follow canon (see `00-design-bible.md` and `08-economy-and-balancing.md`).

---

## 1. The Fantasy — Coworkers, Not Spreadsheet Rows

Most idle games hide their "workers" inside a number. Squishy.co puts them on the floor.

Every employee is a **chibi kawaii animal** with a job, a personality, and a body that walks, idles, and emotes. You watch a Hamster Intern jog a stack of foam between machines. You see two Frog Designers fist-bump (flipper-bump?) when Quality crosses 90. A Panda Manager strolls past and everyone nearby visibly perks up. When the line's been humming a while, somebody wanders off to the **break room** for a tiny coffee and comes back happier.

The promise: **the cute coworkers are the mechanics.** Caring about them — who's where, who pairs with whom, who needs a nap — *is* the optimization game, just dressed in fur and pastel.

| What you see | What it means mechanically |
|---|---|
| Animal jogging foam between machines | That employee is assigned & boosting a station's speed |
| Two Frogs flipper-bumping | Quality milestone hit on this line |
| Panda strolling, sparkles trailing | AURA buff radius, live, affecting nearby workers |
| Coffee-break wander to the break room | Morale top-up (small productivity bonus) |
| Sparkle "ding!" over a head | That worker's trait just procced (e.g. Lucky → bonus capsule) |

> **Design rule:** employees are *never* punishing to manage. There is no firing-for-failure, no starvation, no negative spiral. The worst case is "slightly less bonus." Cozy first, always.

---

## 2. The Six Species

Six species, each a clean mechanical **niche** with a matching vibe. Species defines the *role*; rarity and traits define the *power*. Color identity is fixed so you can read your floor at a glance.

### Quick Reference

| Species | Niche (canon) | Best Station | Core stat it pushes | Unlocks |
|---|---|---|---|:---:|
| 🐹 Hamster Intern | Cheap all-rounder (speed) | Any station | Station **speed** | Stage 1 (start) |
| 🐸 Frog Designer | Quality / design variants | **Paint Station** | **Quality** | Stage 2 |
| 🦦 Otter Engineer | Throughput / −upgrade cost | **Engineering** | Speed + cost↓ | Stage 3 |
| 🐼 Panda Manager | Buff **aura** + automation | Roams the floor | **Aura** (team buff) | Stage 4 |
| 🦊 Fox Marketer | +Followers & +Trend gains | **Shipping / Marketing** | Followers + Trend | Stage 4 |
| 🦫 Capybara Executive | Late-game global multipliers | Anywhere (global) | **Global ×** | Stage 6 |

---

### 🐹 Hamster Intern — *the eager all-rounder*

- **Personality / vibe:** bright-eyed, caffeinated, says "yes!" to everything. Sprints everywhere even when walking would do. Your first hire and your sentimental favorite.
- **Look:** round caramel-and-cream chibi hamster, puffy cheeks (literally stores foam pellets in them), oversized company apron, tiny hard hat that's slightly too big. Color identity: **warm caramel #E8A87C**.
- **Mechanical niche:** cheap, flexible **speed** boost on *any* station. The backbone of the early game and great filler later.
- **Signature ability — "Cheek Stash":** every ~30s the Hamster "stashes" a micro-batch, granting a brief **+15% speed burst** to its station (visualized as cheeks puffing, then a happy exhale).
- **Base boost:** +8% station speed (scales with level).
- **Best station:** any — but shines on the current **bottleneck**.
- **Animations:** *Idle* — bounces on heels, nibbles a sunflower seed. *Walk* — full-tilt jog, little dust puff. *Emote* — puffs cheeks then "pop!" with sparkles.
- **Unlocks:** available from **Stage 1 · Garage** (your very first employee).
- **Flavor quote:** *"I already did it! …Should I do it again?"*

---

### 🐸 Frog Designer — *the quality artist*

- **Personality / vibe:** calm, dreamy, a little extra. Stares thoughtfully at a squishy for ages, then makes one tiny change that fixes everything. Keeps a mood board.
- **Look:** smooth mint chibi frog with big shimmery eyes, a paint-smeared smock, a beret, a tiny brush behind one ear. Color identity: **mint #A8E6A1**.
- **Mechanical niche:** raises **Quality** (feeds `qualityMult` 1.0→2.5×) and **unlocks design variants** of squishies — new colorways/patterns added to the Squishypedia.
- **Signature ability — "Design Eye":** while assigned to the **Paint Station**, slowly fills a *Variant Meter*; when full, unlocks a new cosmetic **variant** of the squishy currently in production (cute, shareable, collection bait).
- **Base boost:** +12 Quality points at Paint (scales with level); smaller elsewhere.
- **Best station:** **Paint Station** (where Quality is generated).
- **Animations:** *Idle* — dabs an invisible canvas, tilts head. *Walk* — springy little hops. *Emote* — holds up a finished squishy and beams; hearts float up.
- **Unlocks:** **Stage 2 · Starter Studio** (when Quality starts to matter).
- **Flavor quote:** *"It's not done… okay, now it's done. Look how happy it is."*

---

### 🦦 Otter Engineer — *the throughput tinkerer*

- **Personality / vibe:** practical, playful, always holding a wrench they don't strictly need. Floats on their back during breaks. Loves a clean conveyor.
- **Look:** sleek river-brown chibi otter, utility belt of tiny tools, safety goggles pushed up on the forehead, a smooth pebble in one pocket ("my favorite one"). Color identity: **river brown #9C7C5C** with **safety-orange #FF9E5C** accents.
- **Mechanical niche:** **throughput** (raises the whole line's effective speed) and **reduces upgrade costs** — pairs beautifully with the **Efficient** trait.
- **Signature ability — "Tune-Up":** periodically services a machine, granting a temporary **−% upgrade cost** on that station and a small permanent-feeling speed smoothing (reduces bottleneck severity).
- **Base boost:** +10% throughput on its station; −5% upgrade cost on that station (scales with level).
- **Best station:** **Engineering** (the upgrade/throughput hub), excellent on any mechanical bottleneck.
- **Animations:** *Idle* — lies back, juggles the pebble. *Walk* — confident waddle, wrench over shoulder. *Emote* — taps a machine; it sparkles and hums a happier tone.
- **Unlocks:** **Stage 3 · Indie Factory** (when lines multiply and costs bite).
- **Flavor quote:** *"Give me ten seconds and a wrench. …Okay, five."*

---

### 🐼 Panda Manager — *the morale aura*

- **Personality / vibe:** unbothered, warm, deeply chill. Moves slowly because everything's fine. Hands out encouragement (and snacks). The emotional center of the floor.
- **Look:** big squishy chibi panda, company lanyard, a clipboard they rarely look at, a bamboo travel mug. A soft sparkle aura trails behind them. Color identity: **panda monochrome #2E2E2E / #F5F5F5** with **bamboo green #7FB069** trim.
- **Mechanical niche:** a roaming **AURA** that buffs *nearby* employees, plus **automation** (auto-collect, auto-restart lines). Doesn't man a station — they manage the floor.
- **Signature ability — "Good Vibes Aura":** all employees within the aura **radius** get **+15% to their boosts** and a morale top-up. The Panda **roams** a patrol path, so the buffed cluster shifts over time (you can park them by your most important line).
- **Base boost:** aura +15% to nearby boosts (radius & % scale with level); unlocks/strengthens automation toggles.
- **Best station:** **none** — roams. Position the patrol near your power line.
- **Animations:** *Idle* — sips bamboo tea, gives a slow thumbs-up. *Walk* — gentle stroll, sparkles drifting. *Emote* — claps softly; nearby workers do a little "yay!" bounce.
- **Unlocks:** **Stage 4 · Distribution Warehouse** (when you have enough workers for an aura to matter).
- **Flavor quote:** *"You're all doing amazing. Tea?"*

---

### 🦊 Fox Marketer — *the hype machine*

- **Personality / vibe:** charismatic, online, a little chaotic-good. Always filming a "behind the squish" clip. Knows what's about to trend before anyone.
- **Look:** vivid ginger chibi fox, trendy oversized headphones, a tiny phone-on-a-gimbal, a sticker-covered tote. Color identity: **ginger #FF8C42** with **cream #FFF3E0** chest.
- **Mechanical niche:** **+Followers** and **+Trend gains** — the bridge between the factory and the meta-virality layer (see `07-viral-trend-system.md` and `14-viral-social-features.md`).
- **Signature ability — "Going Viral":** while assigned to **Shipping / Marketing**, converts a slice of shipped output into bonus **Followers 📈**, and **boosts Trend Token gains**. Owning a Fox also grants the **next-trend early reveal** (12–24h) on the **Trend Radar** — see canon.
- **Base boost:** +20% Followers from this line; +15% Trend Token gain (scales with level).
- **Best station:** **Shipping Dock / Marketing**.
- **Animations:** *Idle* — films a clip, checks "the numbers," nods. *Walk* — confident strut, phone up. *Emote* — flashes a peace sign as a 📈 pops over their head.
- **Unlocks:** **Stage 4 · Distribution Warehouse** (alongside meta-virality systems).
- **Flavor quote:** *"Trust me, this is going to blow up. …Told you."*

---

### 🦫 Capybara Executive — *the chill endgame multiplier*

- **Personality / vibe:** serene, wise, completely unbothered. Has seen every trend come and go. Radiates "it's all going to be fine." Possibly has a tiny orange (yuzu) on their head.
- **Look:** large, supremely relaxed chibi capybara, a smart-casual blazer over the apron, reading glasses, a hot-spring towel they bring "just in case." Color identity: **warm taupe #B5A187** with **deep teal #2F6F6A** blazer.
- **Mechanical niche:** **late-game global multipliers** — boosts that apply across *all* lines and currencies. The reward for a deep roster.
- **Signature ability — "Executive Calm":** a passive **global multiplier** to Coins (and a smaller one to Followers) that scales with the number of *distinct species* employed — rewarding a full, diverse roster. Also extends Panda aura ranges company-wide.
- **Base boost:** +5% global Coins per Capybara (scales with level & roster diversity); +company-wide aura radius.
- **Best station:** anywhere (effect is global) — usually parked somewhere photogenic.
- **Animations:** *Idle* — eyes closed, gentle breathing, yuzu wobbles. *Walk* — unhurried amble. *Emote* — slow approving nod; a calm golden ✨ ripples across the floor.
- **Unlocks:** **Stage 6 · Mega HQ** (true endgame power).
- **Flavor quote:** *"Relax. The squishies sell themselves now."*

---

## 3. Traits

Traits are **rolled per hire** and are **stackable**. They're the "build" layer that turns a generic species into *your* favorite worker.

| Trait | Icon | Exact effect (base) | Stacks how |
|---|:---:|---|---|
| **Fast Worker** | ⚡ | +12% station **speed** | Additive per copy: 2× = +24% |
| **Lucky** | 🍀 | +10% **rare-squishy** chance & +10% **capsule** odds on this employee's procs | Additive per copy |
| **Creative** | 🎨 | +10 **Quality** at station & +chance to roll a **new design** variant | Additive (Quality); diminishing on variant chance |
| **Efficient** | 🔧 | −8% **upgrade cost** & −8% **power** for its station | Additive, capped at −40% per station |
| **Trend Hunter** | 🔥 | +15% **Trend multiplier** gains & **early trend warning** (reveals next trend 12–24h early) | Multiplier stacks additively; early-warning doesn't stack (one is enough) |

### 3.1 How many traits per employee (scales with rarity)

The number of trait **slots** an employee can hold scales with its **rarity** — a key reason to chase rarer hires and to Star-Up.

| Rarity | Trait slots | Notes |
|---|:---:|---|
| Common | 0–1 | Often blank; great cheap filler |
| Uncommon | 1 | One guaranteed trait |
| Rare | 2 | The first "build" feels possible |
| Epic | 2–3 | Real synergy potential |
| Legendary | 3 | Full build |
| Mythic | 4 | Stacked, often duplicate traits (e.g. ⚡⚡) |

> **Stacking rule of thumb:** the *same* trait twice stacks its number (⚡⚡ = +24% speed). The early-warning half of **Trend Hunter** is a binary perk — having it once is enough; extra copies still add the +15% trend-gain part.

### 3.2 Rolling & re-rolling traits

- **On hire / on pull:** traits roll randomly within the employee's slot count, weighted by rarity (rarer hires bias toward stronger trait values).
- **Re-roll — "Trait Tonic":** a consumable (from events, the **Trend Shop**, or Capsules) re-rolls *all* of an employee's traits at once. Cozy framing: the worker drinks a fizzy potion and comes back with fresh ideas. ✨
- **Targeted lock — "Sticky Note":** a rarer consumable lets you **lock one trait** before re-rolling the rest (so you can hunt a second/third good trait without losing your favorite).
- **No trait can be bought directly** — they're always rolled, keeping hires exciting and collection-flavored.

---

## 4. Rarity, Levels & Star-Up Fusion

Three independent power axes: **rarity** (trait slots + base value), **level** (linear-ish boost growth), and **stars** (caps & a prestige flex).

### 4.1 Rarity → base value multiplier (canon)

| Rarity | value× | Trait slots | Vibe |
|---|:---:|:---:|---|
| Common | ×1 | 0–1 | "Welcome aboard!" |
| Uncommon | ×2.5 | 1 | solid |
| Rare | ×6 | 2 | a keeper |
| Epic | ×15 | 2–3 | a star |
| Legendary | ×40 | 3 | a centerpiece |
| **Mythic** | **×120** | **4** | a legend on the floor |

An employee's effective boost ≈ `speciesBaseBoost × rarityValue× × levelGrowth × (1 + traitBonuses) × auraBonus × moraleBonus`.

### 4.2 Levels

Level up an employee to grow its boosts smoothly. Canon cost:

```
levelCost(emp, lvl) = empBase × 1.15^lvl          // Coins
boostAtLvl(emp, lvl) = baseBoost × (1 + 0.05 × lvl)   // ~+5% of base per level
```

- Level cap is set by **star tier** (below). Hitting the cap nudges you to fuse.
- Leveling uses **Coins** (and occasionally **SK** for past-cap "Mastery" levels via the Squish Lab).

### 4.3 Star-Up Fusion (duplicates → higher star tier)

Pulled a third copy of the same Hamster? Don't sweat it — **fuse** duplicates to raise an employee's **star tier**, which raises its **level cap** and **base boost**, and adds a sparkle border.

```
                ★ STAR-UP FUSION ★
   3× same species+rarity  ──►  +1 Star  (▲ level cap, ▲ base boost)

   1★ → 2★ : cap 20 → 30,  base ×1.25,  small VFX glow
   2★ → 3★ : cap 30 → 40,  base ×1.25,  sparkle border + hat slot
   3★ → 4★ : cap 40 → 55,  base ×1.30,  aura shimmer
   4★ → 5★ : cap 55 → 75,  base ×1.40,  golden nameplate (flex!)
```

- **Fusion rule:** combine **3 copies of the same species at the same rarity** to add a star to one of them (the others are consumed). Higher rarities need fewer copies at higher Lab tiers (Mentorship node, below).
- Stars are a **collection flex** as well as power — a 5★ Legendary Capybara is a status symbol on your floor and your Squishygram.
- **No dupes wasted:** any duplicate that can't fuse converts to **Squish Knowledge 🧠** or **employee XP**, so pulls always feel good.

### 4.4 Where employees come from

| Source | What you get | Cost / gate |
|---|---|---|
| **Hire Shop** | Pick a species, hire on demand | `hireCost(species,tier) = speciesBase × 1.9^(count owned of that species)` (Coins) |
| **Capsule Machine** 🥚 | Random species + rarity + traits | Mystery Capsules (login/events) or Gems |
| **Events / Trends** | Limited / themed employees & outfits | Trend Tokens 🔥 in the **Trend Shop**; event currencies |
| **Squish Lab — "Mentorship"** | Permanent hire/level/fusion perks | Squish Knowledge 🧠 (prestige) |

**Hire-cost example** (Hamster, `speciesBase = 50`):

| # owned | hireCost (×1.9 each) |
|:---:|---:|
| 0 | 50 |
| 1 | 95 |
| 2 | 181 |
| 3 | 343 |
| 4 | 652 |

> **Squish Lab "Mentorship" branch** (spend 🧠): raises the **employee slot cap**, reduces **fusion** copy requirements, adds a **passive trait-quality** floor on hires, and can grant a free **trait re-roll** per day. Persists through prestige (see `09-prestige-system.md`).

---

## 5. Assignment System

### 5.1 Station slots per Stage

Each production line has the canon 6 machines; each station has **assignment slots** that grow with the 7 Stages. (Lines also grow per Stage — see `03-progression-and-stages.md`.)

| Stage | Name | Slots **per station** | Roaming (Panda/Capy) slots | Total employee slots |
|:---:|---|:---:|:---:|:---:|
| 1 | 🚗 Garage | 1 | 0 | 4 |
| 2 | 🎨 Starter Studio | 1 | 0 | 8 |
| 3 | 🏭 Indie Factory | 2 | 1 | 16 |
| 4 | 📦 Distribution Warehouse | 2 | 2 | 28 |
| 5 | 🏢 Office Tower | 3 | 3 | 44 |
| 6 | 🌆 Mega HQ | 3 | 4 | 64 |
| 7 | 🌍 Global Distribution Network | 4 | 6 | 96 |

> Slots are **per station per line** at higher stages — late-game you're staffing many parallel lines, which is exactly where Panda auras and Capybara globals shine.

### 5.2 Drag-to-assign UI concept

Tap an employee to pick them up; the floor highlights valid station slots; drop to assign. Cozy, tactile, undo-friendly.

```
 ┌──────────────────────── FACTORY FLOOR (isometric) ──────────────────────┐
 │                                                                          │
 │  [Foam]   [Press]   [PAINT]    [Scent]   [Pack]    [Ship]                │
 │   🐹⚡     (empty)    🐸🐸✨     🐹        🦦🔧      🦊🔥                  │
 │  +8%spd            +Quality    +8%spd   thru/cost  +Foll/+Trend          │
 │                       ▲                                                   │
 │              ┌────────┴─────────┐     🐼  ← roams (aura radius shown)     │
 │              │  DRAG TO ASSIGN  │      ⟳ patrol path ····○····○····       │
 │              │  drop on a slot  │                                         │
 │              └──────────────────┘                                         │
 │                                                                          │
 │  Roster tray:  🐹 🐹 🐸 🦦 🦊 🐼 🦫   (drag up to place)                  │
 └──────────────────────────────────────────────────────────────────────────┘
   Bottleneck flag ⛳ marks the slowest station — assign speed there first.
```

- **Bottleneck flag (⛳):** the UI marks the slowest station (line output = bottleneck, canon). Assigning a **Fast Worker** / Hamster there is the obvious play and feels great.
- **Auto-assign suggestion:** a friendly "✨ Suggest" button proposes a decent layout (e.g. Frogs→Paint, Fox→Ship) for casual players. Optional, never forced.

### 5.3 The Panda Manager AURA

The Panda doesn't take a station slot — it occupies a **roaming** slot and projects a **radius buff**.

```
        AURA RADIUS (top-down)
            · · · · ·
         ·   +15% to    ·          Workers INSIDE the ring:
        ·   nearby      ·           • +15% to their boosts
        ·   workers' 🐼  ·          • morale top-up
        ·   boosts      ·          Workers OUTSIDE: normal.
         ·             ·
            · · · · ·              Park the patrol over your power line.
```

- Radius and % **scale with the Panda's level/stars**; the **Capybara** extends aura radius company-wide.
- Multiple Pandas → **overlapping** auras stack (additively, with a soft cap) — a late-game "buff blanket" over a key line.

### 5.4 Synergy combos (the fun part)

| Combo | Where | What it builds |
|---|---|---|
| 🐼 Panda + 🐸🐸 Frogs | at **Paint** | **Quality engine** — Panda aura amps Frog Quality → high `qualityMult` → premium sales |
| 🦊 Fox + 🔥 Trend Hunter | at **Shipping** | **Follower/Trend engine** — max Followers + Trend Tokens + early-warning |
| 🦦 Otter + 🔧 Efficient | at **Engineering** | **Cheap-upgrades engine** — stack −cost to power through expensive tiers |
| 🐹⚡ Hamsters | on the **bottleneck** | **Speed patch** — cheap, instant relief for the slowest station |
| 🦫 Capybara + diverse roster | global | **Global multiplier** — Capy bonus scales with distinct species employed |
| 🐼 Panda + 🦦 Otter line | whole line | **Throughput blanket** — aura'd Otters smooth every station at once |

> **Naming nicety:** the UI celebrates active combos with a tiny banner — e.g. *"Quality Engine online! 🐼🐸"* — so players *discover* synergies organically.

---

## 6. Cozy Morale Layer (light, never punishing)

A gentle bonus loop, not a chore. Morale is a small productivity multiplier that **floats up** when you treat your team well and **never crashes** when you don't.

```
 MORALE BAR (per employee, soft):   😴 ─────●──────── 🤩
                                    +0%        +10% (cap)

 Sources (additive, small):
   ☕ Break room nearby ............ +2%
   🍩 Snack table stocked .......... +2%
   👕 Wearing a liked outfit ....... +2%
   🐼 Panda aura morale top-up ..... +2%
   🎉 Recent "Go Viral" celebration  +2% (decays slowly)
```

- **Break rooms & snacks** are cute placeable floor objects (bought with Coins). Workers wander over on breaks; you see them relax, then return with a small **+morale**.
- **Floor: never punishing.** Morale's *minimum* is +0% (a neutral baseline), never negative. Ignoring it costs you a *bonus*, not your business — fully in line with the cozy promise.
- **Auto-managed for idlers:** offline/idle play assumes a comfortable baseline morale so nobody logs back in to a "sad factory."

---

## 7. Cosmetics — Outfits, Hats & Seasonal Costumes

Pure dress-up. Cosmetics **never** change power on their own (the small morale "liked outfit" bonus applies to *any* equipped outfit the worker likes — it's about cuteness, not stat-chasing).

| Cosmetic type | Examples | Source |
|---|---|---|
| **Hats** | beret, hard hat, party hat, tiny crown, headphones | Gems 💎, events, Capsules 🥚 |
| **Outfits** | lab coat, hoodie, summer fit, cozy sweater, exec blazer | Gems, **Trend Shop** (🔥), Squish Pass |
| **Seasonal costumes** | pumpkin suit (Spooky Season), lunar-festival robe, beach set (Frog Summer), galaxy onesie | Limited live-ops; see `07-viral-trend-system.md` & `17-content-roadmap.md` |
| **Accessories** | tiny coffee, mood-board, gimbal-phone, yuzu, sparkle trail | mixed |

- Outfits unlock with the **hat/accessory slot** earned at **3★** (see §4.3), so dressing up is also a fusion reward.
- Seasonal costumes rotate with trends and holidays, driving cute **Squishygram** screenshots (meta-virality — see `14-viral-social-features.md`).

---

## 8. Dream-Team Rosters

Concrete starter builds. Numbers are illustrative of *intent*, not final tuning.

### 8.1 Early Game (Stage 1–2, ~4–8 slots)

```
  🐹 Hamster → Foam (bottleneck patch, ⚡ if rolled)
  🐹 Hamster → Press
  🐸 Frog    → PAINT  (first Quality!)
  🐹 Hamster → Shipping
```

> **Why:** cheap Hamsters everywhere for raw speed; one Frog at Paint to start lifting `qualityMult`. Hire-cost stays low while you're spamming Hamsters early.

### 8.2 Mid Game (Stage 3–4, ~16–28 slots, 2 lines)

```
  LINE A (quality line)              LINE B (volume line)
  🐸🐸 Frogs → Paint (variant farm)  🐹⚡🐹⚡ Hamsters → bottlenecks
  🦦🔧 Otter → Engineering           🦦 Otter → Engineering
  🦊🔥 Fox   → Shipping              🐹 Hamster → Shipping
  🐼 Panda roams over LINE A's Paint (Quality Engine combo)
```

> **Why:** split into a **quality** line (Frogs + Panda aura) and a **volume** line (Hamsters). Fox on Shipping starts the Follower/Trend flywheel and unlocks the next-trend reveal.

### 8.3 Late Game (Stage 6–7, many lines)

```
  TREND-RACE LINE (dedicated to the active trend — see 07-viral-trend-system.md)
    🐸🐸🐸 Frogs → Paint        🦊🔥 Fox + Trend Hunter → Shipping
    🦦🔧🦦🔧 Otters → Engineering   🐹⚡ Hamsters → any bottleneck
    🐼🐼 Pandas overlap auras over the whole line

  GLOBAL BACKBONE
    🦫 Capybara ×2 (global Coins ×, scales with species diversity)
    🐼 Panda patrols the busiest hub
    Otters + Efficient everywhere to keep upgrade costs sane
```

> **Why:** a **dedicated trend line** maxed for Quality + Followers + Trend Tokens to ride the hype peak (×10 at peak, canon), backed by **Capybara globals** and **Panda blankets** so every other line still hums. This is the endgame optimization sandbox.

---

## 9. Cross-References

| Topic | See |
|---|---|
| Canon definitions (currencies, species, traits, costs) | `00-design-bible.md` |
| Core loop & where staffing fits | `02-core-gameplay-loop.md` |
| Stages, lines, slot growth | `03-progression-and-stages.md` |
| Trends, Trend Tokens, Fox/Trend-Hunter reveal | `07-viral-trend-system.md` |
| Hire/level/fusion economy & tuning | `08-economy-and-balancing.md` |
| Squish Lab "Mentorship", prestige perks | `09-prestige-system.md` |
| Meta-virality, Squishygram sharing | `14-viral-social-features.md` |

> **One-line takeaway:** *Squishy.co's employees are cute animals you genuinely care about — and caring about them (who's where, who pairs, who's happy) is the whole optimization game, wrapped in fur and pastel.*

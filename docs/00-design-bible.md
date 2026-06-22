# Squishy.co — Design Bible (Canon)

> **This document is the single source of truth.** Every other section of the GDD must stay consistent with the names, currencies, formulas, and palette defined here. If a number or term appears anywhere else, it is defined here first.

---

## 1. One-Line Pitch

**Squishy.co** is a cozy 3D isometric idle tycoon where you build a viral squishy-toy company — designing adorable squishies, running a satisfying conveyor-belt factory, hiring cute animal employees, and riding internet trends to global squish domination.

**Tagline:** *"Build the world's squishiest empire."*

---

## 2. Format & Platforms

| Attribute | Value |
|---|---|
| Genre | Cozy idle / incremental tycoon + factory sim + collection |
| Perspective | Fixed ~30° isometric, soft depth-of-field |
| Sessions | "Check-in" loop: 2–5 min active bursts, idle between |
| Primary platform | Mobile (iOS + Android) |
| Parallel platform | Roblox edition (shared design, platform-native systems) |
| Orientation | Portrait (mobile); Roblox supports landscape + portrait |
| Target rating | Everyone / 9+ (kid-friendly, ethical monetization) |

---

## 3. Design Pillars

1. **Cozy & Satisfying** — squash-and-stretch on everything, ASMR foley, soft pastels. The factory is *pleasant to watch*.
2. **Always Progressing** — meaningful numbers go up whether you play or idle. Coming back always feels rewarding.
3. **Collect Them All** — 100+ squishies in a beautiful **Squishypedia**; completion is a long-tail goal.
4. **Ride the Trends** — a living "viral trend" system that mirrors real internet culture; reacting fast = huge payoffs.
5. **Adorable Employees** — animal staff with personality who walk the floor, emote, and matter mechanically.

Every feature must serve at least one pillar. If it doesn't, cut it.

---

## 4. Currencies (canonical)

| Currency | Icon | Type | Source | Primary Sink |
|---|---|---|---|---|
| **Coins** | 💰 | Soft | Selling squishies | Machines, employees, expansion |
| **Squish Gems** | 💎 | Hard / premium | IAP, rare rewards, events | Time-skips, capsules, cosmetics |
| **Followers** | 📈 | Social / meta | Selling (quality + trending) squishies, posting | Multiplies sales; gates trends & blueprint unlocks |
| **Squish Knowledge** | 🧠 (SK) | Prestige | "Rebrand & Go Viral" (prestige) | Squish Lab skill tree |
| **Trend Tokens** | 🔥 | Event | Producing trending squishies during a live trend | Rotating Trend Shop |
| **Mystery Capsules** | 🥚 | Gacha token | Login, events, IAP | Capsule Machine (cosmetics + blueprint shards) |

**Hard rules:**
- Coins are never purchasable directly (only via boosts that multiply earned coins). Keeps the economy honest.
- Gems are the only currency bought with real money.
- Followers and Squish Knowledge can **never** be purchased — they are earned through play. This protects fairness and leaderboards.

---

## 5. Rarity System (canonical)

| Rarity | Value × (vs Common) | Color | Drop weight (base) | Vibe |
|---|---|---|---|---|
| Common | ×1 | Soft white/gray `#EAE6F0` | 60% | Everyday cute |
| Uncommon | ×2.5 | Mint `#BDF0D6` | 24% | Slightly special |
| Rare | ×6 | Sky `#BFE6FF` | 11% | "Ooh!" |
| Epic | ×15 | Lavender `#D9C7FF` | 4% | "Wow!" |
| Legendary | ×40 | Warm gold `#FFE08A` | 0.9% | Screenshot-worthy |
| Mythic / Secret | ×120 | Pastel-holographic 🌈 | 0.1% | Brag-worthy, animated shader |

Rarity drives **sell value, Follower gain, and collection prestige**. Higher rarities have unique idle animations and shaders (Legendary shimmer, Mythic holographic).

---

## 6. Core Production Model (canonical)

The factory is a **conveyor line** of six machine types, always in this order:

```
Foam Mixer → Shape Press → Paint Station → Scent Machine → Packaging Machine → Shipping Dock
   (mass)      (shape)        (color)        (quality)        (pack)            (sell)
```

- Each machine has a **Level** (raises throughput, units/sec) and some contribute **Quality**.
- **Line output is the bottleneck** = the *minimum* throughput across the six stations. → Players must balance upgrades, not dump everything into one machine. This is the central "factory management" decision.
- **Quality** (0–100) is built mainly by Paint Station + Scent Machine (and Creative employees). Quality maps to a **Quality Multiplier (1.0×–2.5×)** on sell value and Follower gain.
- The **Shipping Dock** sells finished squishies:

```
coinsPerSale = squishyValue × quantity × trendMult × followerMult × qualityMult
```

- **Employees** assigned to a station boost its speed and/or quality per their species & traits.
- Multiple **lines** unlock as you progress (Stage gates), each producible with a different squishy.

---

## 7. Canonical Formulas

> Tuning constants are starting points for the balancing pass (see `08-economy-and-balancing.md`); the *shapes* are canon.

| System | Formula |
|---|---|
| Upgrade cost at level *n* | `cost(n) = baseCost × 1.12^n` |
| Squishy sell value | `value = baseValue(rarity) × qualityMult × followerMult` |
| Quality multiplier | `qualityMult = 1.0 + 1.5 × (quality / 100)` → range **1.0–2.5×** |
| Follower multiplier | `followerMult = 1 + sqrt(Followers / 50,000)` (soft, no hard cap) |
| Trend multiplier | `trendMult = 3 → 10` (scales with live trend hype curve; 1 when off-trend) |
| Offline earnings | `50% of active rate`, capped **2h** (upgradable 8h → 24h via Lab/IAP) |
| Prestige currency gain | `SK_gain = floor( 12 × (LifetimeCoinsThisRun / 1e9)^0.5 )` |
| Prestige multiplier | `globalMult = 1 + 0.02 × totalSK_spent` (plus Lab node bonuses) |

**Base values (Common reference):** Bread `1`, Donut `2`, Strawberry `3` coins. All other squishies derive from `baseValue(rarity)` bands defined in `05-squishy-collection.md`.

---

## 8. Employees (canonical species)

Kawaii animals who **walk the factory floor, emote, and have mechanical impact**. Each has a niche; all can be leveled and have rolled traits.

| Species | Niche | Best station | Unlock era |
|---|---|---|---|
| 🐹 Hamster Intern | Cheap all-rounder (speed) | Any | Garage (start) |
| 🐸 Frog Designer | Quality & new designs | Paint Station | Early |
| 🦦 Otter Engineer | Throughput & −upgrade cost | Any machine / Engineering | Early–Mid |
| 🐼 Panda Manager | Buff aura for nearby staff, automation | Floor (roaming) | Mid |
| 🦊 Fox Marketer | +Followers & +Trend gains | Shipping / Marketing desk | Mid |
| 🦫 Capybara Executive | Huge global multipliers, "chill" aura | HQ / Executive suite | Late |

**Traits (rolled per hire, stackable):**

| Trait | Effect |
|---|---|
| Fast Worker | +Station speed |
| Lucky | +Rare-squishy & capsule odds |
| Creative | +Quality, unlocks design variants |
| Efficient | −Upgrade cost / −power draw |
| Trend Hunter | +Trend multiplier & early trend warning |

Employees have their own **rarity** (Common→Legendary), levels, and assignable **station slots** that grow with progression.

---

## 9. Progression Stages (canonical, 7)

| # | Stage | Theme | Adds |
|---|---|---|---|
| 1 | **The Garage** | Humble start | 1 line, basic machines, 1 employee slot |
| 2 | **Starter Studio** | First real room | 2nd line, more slots, decor |
| 3 | **Indie Factory** | Cozy small factory | Machine tiers, employee roster, automation I |
| 4 | **Distribution Warehouse** | Scale up | Bulk shipping, 4 lines, conveyors branch |
| 5 | **Squishy Office Tower** | Going corporate | Departments, Followers boom, automation II |
| 6 | **Mega HQ** | Multi-floor campus | Several factory floors, executives, automation III |
| 7 | **Global Distribution Network** | Worldwide | World map of factories, regional trends, endgame |

---

## 10. Viral Trend System (canonical)

A live, rotating system that mirrors real internet culture. Producing the trending theme grants **×3–×10 sales, bonus Followers, and Trend Tokens.**

Canonical example trends: **Blobfish Week, Frog Summer, Oceancore Month, Butter Craze, Cute Animal Festival, Galaxy Night, Mochi Madness.**

Each trend has a **hype curve** (rise → peak → decay) shown on the **Trend Radar**. Fox Marketer and the *Trend Hunter* trait give early warning so prepared players profit most.

---

## 11. Prestige (canonical)

**"Rebrand & Go Viral"** resets the current run (coins, machines, line layout, current Followers-as-spendable) and grants **Squish Knowledge (SK)**. SK is spent in the **Squish Lab** skill tree for permanent multipliers, faster starts, automation, bigger offline caps, and exclusive Mythic blueprints.

The **Squishypedia** (collection log) and unlocked Lab nodes **persist** across prestige — collection is forever.

---

## 12. Art Direction Capsule

Pastel kawaii: **Squishmallows × Animal Crossing × Japanese kawaii.** Soft rounded shapes, squash-and-stretch, soft global illumination, gentle bloom, ambient occlusion, subtle bokeh. Everything looks *soft and squeezable*.

**Core palette:**

| Token | Hex | Use |
|---|---|---|
| Squishy Pink | `#FFC9DE` | Primary brand |
| Cotton Candy | `#FFE0F0` | Backgrounds, panels |
| Coral | `#FF8FA3` | Accents, CTAs |
| Mint | `#BDF0D6` | Uncommon, success |
| Sky | `#BFE6FF` | Rare, info |
| Lavender | `#D9C7FF` | Epic, premium |
| Butter | `#FFF3B0` | Legendary, coins |
| Peach | `#FFD9B8` | Warmth, wood |
| Cream | `#FFF8F0` | App background |
| Ink (warm gray) | `#6B6473` | Text |

**Type:** rounded geometric sans — **Baloo 2 / Nunito / Quicksand.** Big rounded buttons, soft drop shadows, bouncy tweens, sparkle particles.

**Audio:** ASMR foley — foam squish, paint spray, scent puff, tape rip, stamp thunk, gentle lo-fi soundtrack.

---

## 13. Naming & Voice (canonical terms)

Cozy, wholesome, playful, lightly meme-aware. Use these exact product names everywhere:

| In-game name | What it is |
|---|---|
| **Squishypedia** | Collection log / catalog |
| **Squish Lab** | Prestige skill tree |
| **Squishygram** | In-game social feed / photo mode |
| **Squish Club** | VIP subscription |
| **Trend Radar** | Live trend tracker UI |
| **Capsule Machine** | Gacha |
| **The Squish** | The tap-to-deform satisfying minigame |
| **Rebrand & Go Viral** | The prestige action |

Button voice examples: *"Squish it!"*, *"Go Viral"*, *"Rebrand"*, *"Collect All"*, *"Ship it!"*

---

## 14. Document Map

| File | Contents |
|---|---|
| `00-design-bible.md` | **This file — canon** |
| `01-vision-and-overview.md` | Vision, audience, fantasy, competitive framing |
| `02-core-gameplay-loop.md` | Moment-to-moment + macro loop, session design |
| `03-progression-and-stages.md` | The 7 stages in detail, milestones |
| `04-factory-system.md` | Machines, conveyors, factory layouts (floor plans) |
| `05-squishy-collection.md` | The 100+ squishy catalog |
| `06-employee-system.md` | Species, traits, leveling, assignment |
| `07-viral-trend-system.md` | Trends, hype curves, calendar |
| `08-economy-and-balancing.md` | Full economy, formulas, curves, tables |
| `09-prestige-system.md` | Rebrand loop, Squish Lab tree |
| `10-art-direction.md` | Visual style, palette, modeling, VFX |
| `11-ui-ux-design.md` | Screens, HUD, wireframes, flows |
| `12-monetization.md` | IAP, pass, ads, ethics |
| `13-live-events-and-retention.md` | Events calendar, daily/weekly, retention |
| `14-viral-social-features.md` | TikTok/Roblox shareability, UGC |
| `15-roblox-implementation.md` | Luau architecture, monetization, technical |
| `16-mobile-implementation.md` | Engine, offline sim, notifications, store |
| `17-content-roadmap.md` | Seasons, post-launch plan |
| `18-audio-design.md` | Music & SFX/ASMR direction |

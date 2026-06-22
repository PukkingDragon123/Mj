# 07 · Viral Trend System

> *"Oceancore is trending — go go go!" The Trend Radar lights up, a hype meter starts climbing, and for a few days the whole game leans in: build the trending squishy, race the peak, cash a ×10 wave of Coins, and stockpile Trend Tokens before it all cools off.*

This document defines **Squishy.co**'s live, time-boxed **trend** layer: the **hype curve** (rise → peak → decay), the **Trend Radar** UI, the full **trend roster** (with all canon trends), **Followers-gated tiers** and overlapping trends, **Trend Tokens & the Trend Shop**, the **strategy** of racing a forecast trend, how this **mirrors real internet trends** for meta-virality, and **live-ops / balancing** notes. All formulas follow canon (see `00-design-bible.md` and `08-economy-and-balancing.md`).

---

## 1. How Trends Work — The Hype Curve

A trend is a **time-boxed spotlight** on a squishy theme/series. While it runs, producing the trending theme pays out *dramatically* more. The payout follows a **hype value** `hype(t) ∈ [0,1]` that rises, peaks, and decays over the trend's life.

### 1.1 Canon formula

```
trendMult = 3 + 7 × hype(t)          // hype ∈ [0,1]
                                      //  hype 0  → trendMult 3
                                      //  hype 1  → trendMult 10   (PEAK)
off-trend theme:        trendMult = 1

Phases over the trend life:
   RISE  ≈ first 20%   (hype 0 → ~0.6)
   PEAK  ≈ middle 40%  (hype ≈ 1)        ← produce the trending theme HERE
   DECAY ≈ last 40%    (hype ~0.6 → 0)
```

At the **peak**, producing the trending theme yields **×10 Coins**, **×1.5 Followers**, and earns **Trend Tokens 🔥**:

```
trendTokens/sec = lineRate(trendingLine) × 0.1 × hype(t)
```

> The **Squish Lab "Hype Train"** node raises the `trendMult` ceiling **10 → 13** (i.e. `trendMult = 3 + 10×hype` once unlocked) — see `09-prestige-system.md`.

### 1.2 The curve (ASCII)

```
 trendMult
  13 ┤                       ╭───╮   ← "Hype Train" Lab ceiling
  10 ┤                    ╭──┤PEAK├──╮          (×10 Coins, ×1.5 Followers,
   8 ┤                 ╭──╯  ╰───╯   ╰──╮         max Trend Tokens here)
   6 ┤              ╭──╯                 ╰──╮
   3 ┤        ╭─────╯                       ╰─────╮
   1 ┼────────╯                                   ╰────────────►  time
     │  RISE   │          PEAK              │     DECAY     │  off
     │  ~20%   │          ~40%              │     ~40%      │
     └─────────┴───────────────────────────┴───────────────┘
       hype:0→0.6        hype≈1.0             hype 0.6→0
```

- **Rise:** the trend appears on the Trend Radar; smart players start (or finish) building a dedicated line.
- **Peak:** the money window. ×10 Coins + Trend Tokens flowing — this is when a *dedicated trend line* pays for itself many times over.
- **Decay:** still profitable, tapering. Good time to bank tokens and re-tool for the next trend.

### 1.3 Durations

| Trend class | Typical duration | Cadence |
|---|---|---|
| **Weekly trend** | ~3–5 days | Always at least one live |
| **Mega-trend (monthly)** | ~7–14 days | One headline event per month |
| **Flash trend** | ~24–36 h | Occasional surprise spike (steeper curve) |
| **Seasonal / holiday** | aligned to the real date | Live-ops (see `17-content-roadmap.md`) |

---

## 2. The Trend Radar (UI Concept)

The **Trend Radar** is the player's live dashboard for what's hot, how hot, and how long is left — plus the **early-warning** reveal for owners of a **🦊 Fox Marketer** or any employee with the **🔥 Trend Hunter** trait.

```
 ┌──────────────────────────── 🔥 TREND RADAR ───────────────────────────┐
 │                                                                        │
 │  NOW TRENDING:  🌊 OCEANCORE MONTH        Tier ●●●○○  (Mega-trend)      │
 │  Spotlight series: Ocean / Deep Sea  →  Blobfish, Jellyfish, Axolotl   │
 │                                                                        │
 │  HYPE  ▕████████████████░░░░▏  92%   ↑ rising → PEAK                    │
 │  trendMult NOW: ×9.4     at PEAK: ×10        🔥 +24 tokens/min          │
 │  COUNTDOWN:  4d 11h left   ·   PEAK window in ~6h                       │
 │                                                                        │
 │  ──────────────── NEXT TREND (🦊 Fox / 🔥 Trend Hunter) ─────────────── │
 │  COMING ~18h:   🧈 BUTTER CRAZE   (spotlight: Bakery / Dessert)         │
 │  Tip: pre-build a Bakery line now to hit its peak running.             │
 │                                                                        │
 │  [ Go Viral ]   [ Dedicate a Line ]   [ Trend Shop 🔥 ]                 │
 └────────────────────────────────────────────────────────────────────────┘
```

- **Hype meter:** live `hype(t)` bar with the current and peak `trendMult`, plus live token rate.
- **Countdown:** time left + an estimate to the **peak window** (the money moment).
- **Next-trend reveal:** *only* visible if you own a **Fox Marketer** or a **Trend Hunter** employee — reveals the **next** trend **12–24h early** (canon), letting you pre-build. Without it, you find out when it starts.
- **Friendly buttons:** "Go Viral", "Dedicate a Line" (auto-retools a chosen line to the trending blueprint), "Trend Shop".

---

## 3. Trend Roster

Twelve trends (all **canon** trends included, plus sensible extras). Trends **spotlight a squishy series** (canon series: Bakery, Fruit/Sweets, Ocean/Deep Sea, Cute Animals, Cosmic/Galaxy, Mochi/Dessert, Mythical, Seasonal). **Tier** is the Followers gate (see §4).

| Trend | Theme | Spotlighted series / squishies | Typical duration | Tier (Followers gate) | Signature reward |
|---|---|---|---|:---:|---|
| 🐟 **Blobfish Week** | Derpy deep-sea cuteness | Ocean / Deep Sea — *Blobfish, Anglerfish* | ~5 days (weekly) | T1 · 0 📈 | **Trend Blobfish** (Rare, exclusive variant) |
| 🐸 **Frog Summer** | Sunny pond vibes | Cute Animals — *Frog, Lily-pad, Tadpole* | ~5 days (weekly) | T1 · 1k 📈 | Frog **summer outfit** (employee cosmetic) |
| 🌊 **Oceancore Month** | All things sea | Ocean / Deep Sea (whole series) | ~10–14 days (mega) | T3 · 250k 📈 | **Glowing Jellyfish** (Epic) + token bonus |
| 🧈 **Butter Craze** | Buttery, golden, "smooth" meme | Bakery / Dessert — *Butter stick, Croissant* | ~4 days (weekly) | T2 · 25k 📈 | **Melty Butter** (Rare) + Gem trickle |
| 🐾 **Cute Animal Festival** | Big adorable-animal parade | Cute Animals (whole series) | ~7 days (mega) | T2 · 50k 📈 | Limited **animal employee** outfit set |
| 🌌 **Galaxy Night** | Cosmic, shimmery, dreamy | Cosmic / Galaxy — *Star, Planet, Comet* | ~3 days (flash-ish) | T3 · 300k 📈 | **Cosmic Blobfish** (Legendary) chase |
| 🍡 **Mochi Madness** | Soft, squishy, pastel mochi | Mochi / Dessert — *Mochi, Dango, Daifuku* | ~5 days (weekly) | T2 · 30k 📈 | **Rainbow Mochi** (Epic) + capsule bundle |
| 🍞 **Bread Day** | Wholesome carbs | Bakery — *Loaf, Bagel, Toast* | ~24–36 h (flash) | T1 · 5k 📈 | **Lucky Toast** (Uncommon) + 🍀 Trait Tonic |
| 🍰 **Dessert Week** | Sweets & cakes | Bakery + Mochi/Dessert | ~7 days (mega) | T2 · 40k 📈 | **Strawberry Shortcake** (Epic) |
| 🎃 **Spooky Season** | Cozy-cute Halloween | Seasonal — *Ghost, Pumpkin, Bat* | ~10 days (holiday) | T2 · 60k 📈 | **Pumpkin costumes** (employee) + Spooky Ghost (Epic) |
| 🏮 **Lunar Festival** | Lanterns & luck | Seasonal + Mythical — *Dragon, Lantern* | ~10 days (holiday) | T3 · 200k 📈 | **Lucky Dragon** (Legendary) + Gem trickle |
| 🧋 **Drink Trend** | Boba & cute cups | Fruit/Sweets — *Boba, Soda, Smoothie* | ~4 days (weekly) | T2 · 20k 📈 | **Boba Buddy** (Rare) + outfit |

> **Mythic chase:** during select mega-trends (e.g. Oceancore Month, Lunar Festival), the spotlight Legendary has a tiny chance to roll its **Mythic ×120** variant — the ultimate Squishypedia flex.

---

## 4. Trend Tiers (Followers-Gated) & Overlap

**Followers 📈** gate which trend tiers you can fully cash in on — small local trends early, global mega-trends late. This keeps trends paced with the player's growth (Followers are canonically a meta-multiplier *and* an unlock gate).

```
   FOLLOWER GATE LADDER
   ──────────────────────────────────────────────────────────────
   T1  Local Buzz      ●○○○○   0 – ~10k 📈     weekly, small trends
   T2  Regional Hype   ●●○○○   ~25k – 100k 📈  weekly + first megas
   T3  National Wave   ●●●○○   ~200k – 1M 📈   mega-trends, holidays
   T4  Global Viral    ●●●●○   ~1M – 10M 📈    multiple overlapping
   T5  Worldwide Mania ●●●●●   10M+ 📈         endgame, max overlap
   ──────────────────────────────────────────────────────────────
```

- **Below your tier:** you still benefit, just at the standard curve.
- **At/above a higher tier:** higher-tier trends unlock and pay their full **signature rewards** + Trend Token rates.
- **Followers boost the take:** the canon **×1.5 Followers** at peak compounds your social meta-multiplier, so riding trends *also* grows the gate for future trends — a virtuous loop.

### 4.1 Overlapping trends (higher Stages / Lab nodes)

Early on, **one** trend runs at a time. As you grow, trends can **overlap** so you can run multiple dedicated lines:

| Unlock | Concurrent trends | How |
|---|:---:|---|
| Stage 1–3 | 1 | Single trend on the Radar |
| Stage 4 (Distribution Warehouse) | 2 | A weekly + a flash can co-exist |
| Stage 5–6 + Lab "**Trend Forecasting**" | 3 | Mega + weekly + flash overlap |
| Stage 7 + Lab "**Hype Train**" maxed | 4 | Full multi-line trend racing (T4–T5) |

```
   OVERLAP EXAMPLE (Stage 6, 3 concurrent)
   ┌───────────────────────────────────────────────┐
   │ 🌊 Oceancore (mega) ▕███████░░▏ peak in 6h      │ → Line A (Ocean)
   │ 🍡 Mochi Madness    ▕████░░░░░▏ rising          │ → Line B (Mochi)
   │ 🍞 Bread Day (flash)▕████████▌▏ PEAK NOW!       │ → Line C (Bakery)
   └───────────────────────────────────────────────┘
   Dedicate one line per trend; race each peak.
```

---

## 5. Trend Tokens & the Trend Shop

**Trend Tokens 🔥** are the event currency you earn by producing trending themes (formula in §1). Spend them in the **Trend Shop** on time-limited, mostly cosmetic-or-collection goodies. Tokens **expire 7 days after the trend ends** (canon), so they're a "spend the hype" currency, not a hoard.

### 5.1 What's purchasable

| Trend Shop item | Examples | Typical cost (🔥) | Notes |
|---|---|---:|---|
| **Trend-exclusive squishies** | the trend's signature squishy & variants | 150–800 | Collection bait; rotates out with the trend |
| **Employee outfits / costumes** | seasonal & themed cosmetics (see `06-employee-system.md`) | 100–500 | Pure cosmetic; drives Squishygram shares |
| **Capsule bundles** 🥚 | themed Mystery Capsule packs | 200–600 | Chance at themed employees/squishies |
| **Trait consumables** | 🍀 **Trait Tonic** (re-roll), 📝 **Sticky Note** (lock one) | 120 / 300 | Build-crafting for employees |
| **Gem trickle** 💎 | small premium-currency packets | 250 (capped/day) | A *trickle* — Gems & Followers stay non-purchasable for cash; this is an earned drip |
| **Hype boosters** | temporary +token-rate or +trendMult charm | 80–200 | Consumable, single-trend |

> **Never-for-cash rule holds:** Followers 📈 and Squish Knowledge 🧠 are **never** purchasable (canon). The Gem trickle here is *earned* via play, capped, and small.

### 5.2 Rotation & expiry

```
   TREND SHOP LIFECYCLE
   ──────────────────────────────────────────────────
   Trend starts  ─►  Shop stocks that trend's items
        │              (live for the trend's duration)
   Trend ends    ─►  Items LEAVE the shelf
        │              You keep tokens for...
   +7 days       ─►  🔥 Tokens EXPIRE.  ("Spend the hype!")
   ──────────────────────────────────────────────────
   The shop nudges: "🔥 142 tokens expire in 2 days!"
```

- The shop **restocks per trend** with that trend's themed line.
- A persistent **"evergreen" shelf** (Trait Tonics, capsule bundles) is always available so leftover tokens always have a home.
- Clear expiry warnings keep it cozy, not stressful — there's always *something* worth buying before tokens lapse.

---

## 6. Strategy Layer — Racing the Hype

This is where trends turn a chill idle game into **exciting, time-boxed sessions** without ever becoming a grind.

### 6.1 The play pattern

```
   FORECAST ──► PRE-BUILD ──► DEDICATE ──► RACE THE PEAK ──► BANK ──► RE-TOOL
   (🦊/🔥 reveal) (set up a    (lock a line  (produce theme    (spend   (next
                  themed line) to the trend) at PEAK = ×10)    tokens)  trend)
```

1. **Forecast.** With a 🦊 Fox / 🔥 Trend Hunter, the Radar reveals the next trend 12–24h early.
2. **Pre-build a line.** Switch a line's blueprint to the upcoming theme, stack **🐸 Frogs** (Quality) and an Otter (throughput) so it's *running and warmed up* when hype hits.
3. **Dedicate a line.** Use "Dedicate a Line" to lock it to the trending squishy; park a **🐼 Panda** aura over its Paint, put a **🦊 Fox** on Shipping for Followers + tokens.
4. **Race the peak.** Hit the **peak window** producing the theme → **×10 Coins**, **×1.5 Followers**, max **🔥 tokens/sec**. This is the "go go go!" moment.
5. **Bank tokens** in the Trend Shop before the 7-day expiry.
6. **Re-tool** for the next trend (or keep evergreen production on other lines).

### 6.2 Why it feels exciting (not a tax)

- It's **bounded**: a peak window is hours, a trend is days. You can fully ignore a trend and still progress (see §8 balancing).
- It **rewards cleverness**: forecasting + pre-building + the right staff (see `06-employee-system.md` dream teams) turns a good trend into a *huge* Coin & Follower spike.
- It creates **"comeback joy"**: logging in to a peaking trend you pre-built is a genuine dopamine hit.

| Player style | How they engage trends |
|---|---|
| **Casual** | Sees the Radar, taps "Dedicate a Line", collects the ×3–10 bonus passively |
| **Optimizer** | Forecasts, pre-builds, staffs for Quality + Followers, races every peak |
| **Collector** | Chases each trend's **signature reward** squishy/variant for the Squishypedia |
| **Idle-only** | Off-trend production stays rewarding; trends are pure upside |

---

## 7. Mirroring Real Internet Trends (Meta-Virality)

Squishy.co's trends are deliberately shaped like **real internet trends** — derpy fish, "butter" memes, oceancore aesthetics, mochi, galaxy cuteness — so the in-game hype loop *rhymes* with the player's real feed. This is the engine room of the game's **meta-virality**.

- **Recognizable themes** make trends feel *current* and screenshot-worthy ("Oceancore is trending — in my game *and* my feed").
- **Live-ops can react** to real-world moments by scheduling/weighting a matching trend (within the canon roster), so the game feels alive.
- **The Fox Marketer's "Going Viral"** ability and trend rewards are intentionally **shareable** — cute trend squishies and seasonal costumes are made to be posted.

> **Scope note:** the *social/sharing mechanics* (Squishygram posts, referral Followers, share-to-earn, friend trends) are detailed in **`14-viral-social-features.md`**. This document defines the **in-game trend economy** that those social features amplify; the two connect at **Followers 📈** (earned in-game *and* via social) and the **Fox Marketer / Trend Hunter** reveal.

```
   THE META-VIRALITY LOOP
   in-game trend ──► you produce & "Go Viral" ──► +Followers 📈
        ▲                                              │
        │                                              ▼
   higher trend tiers  ◄──  Followers gate & multiply  ◄──  share on Squishygram
   (see §4)                                              (see 14-viral-social-features.md)
```

---

## 8. Live-Ops, Seasonal Tie-Ins & Balancing

### 8.1 Seasonal / holiday tie-ins

| Real-world window | Trend | Hook |
|---|---|---|
| Late October | 🎃 **Spooky Season** | Cozy-cute Halloween costumes & Ghost squishies |
| Lunar New Year | 🏮 **Lunar Festival** | Lanterns, Lucky Dragon (Legendary→Mythic chase) |
| Summer | 🐸 **Frog Summer** / 🌊 **Oceancore Month** | Beachy outfits, sea series spotlight |
| Anytime feed moment | 🧈 Butter / 🧋 Drink / 🍞 Bread | Quick flash/weekly reactions to real memes |

Seasonal trends ship limited **employee costumes** and **squishy variants**, coordinated with the **Squish Pass** and content cadence in `17-content-roadmap.md`.

### 8.2 Balancing notes — *trends are a bonus, not a tax*

This is the cardinal rule, in service of the cozy promise (`01-vision-and-overview.md`):

1. **Off-trend play stays rewarding.** Off-trend `trendMult = 1`, but base production, prestige multipliers, and idle gains are tuned so a player who *never* chases trends still climbs the 7 Stages at a satisfying pace. Trends are **upside**, never a prerequisite.
2. **No FOMO punishment.** Missing a trend forfeits a *bonus*, not progress. Signature reward squishies rotate back eventually (or have evergreen equivalents), so the Squishypedia is never permanently gated by attendance.
3. **Peak windows are forgiving.** The peak is a *window* (~hours, ~40% of the trend), not a single tick — idle and semi-active players both catch meaningful peak value.
4. **Token expiry is generous & well-signposted.** 7 days post-trend, with clear warnings and an evergreen shelf, so tokens are "spend the hype," not "lose your stuff."
5. **Overlap scales with growth, not pressure.** Multiple concurrent trends unlock as a *capability* (more lines, Lab nodes) — never as something you're forced to juggle.
6. **Soft cap on stacking boosts.** Hype boosters + Hype Train + Fox/Trend-Hunter stack additively into the `trendMult` ceiling (10→13) with diminishing returns, so trend racing is powerful but not run-breaking.

```
   BALANCE TARGET (illustrative share of a mid-game player's Coin income)
   Off-trend base + idle ........ ███████████████░░░░░  ~70%
   Trend bonus (when riding) .... ██████░░░░░░░░░░░░░░░  ~30%
   → Trends feel GREAT to ride, but the game is whole without them.
```

---

## 9. Cross-References

| Topic | See |
|---|---|
| Canon trend formulas, currencies, series | `00-design-bible.md` |
| Vision pillars ("Ride the Trends", cozy promise) | `01-vision-and-overview.md` |
| Where trends sit in the core loop | `02-core-gameplay-loop.md` |
| Stages, lines, overlap unlocks | `03-progression-and-stages.md` |
| 🦊 Fox / 🔥 Trend Hunter, dream-team trend lines | `06-employee-system.md` |
| Trend Token / Trend Shop / Gem-trickle economy & tuning | `08-economy-and-balancing.md` |
| Squish Lab "Hype Train" & "Trend Forecasting" nodes | `09-prestige-system.md` |
| Social sharing, Squishygram, referral Followers | `14-viral-social-features.md` |
| Seasonal cadence & content drops | `17-content-roadmap.md` |

> **One-line takeaway:** *Trends turn Squishy.co into a living feed — recognizable internet hype you can ride for a few electric days, racing the peak for ×10 Coins and Trend Tokens, while off-trend play stays cozy and complete on its own.*

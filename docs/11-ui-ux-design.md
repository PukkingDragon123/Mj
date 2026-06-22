# 11 · UI / UX Design

> **Squishy.co** — *Build the world's squishiest empire.*
> Cozy 3D isometric idle tycoon · Mobile (iOS/Android) primary + parallel Roblox edition.

This document defines the **UI/UX**: information architecture, screen layouts (ASCII wireframes), interaction & feedback patterns, onboarding, and accessibility. Visual styling (palette, type, motion tokens, juice standards) is owned by `10-art-direction.md`; this doc references those tokens and never contradicts them.

---

## 1. UX Philosophy

| Principle | What it means |
| --- | --- |
| **Portrait-first** | Designed for one-handed vertical play. Landscape is *not* a primary target; layouts assume a tall 9:19.5-ish canvas. |
| **One-thumb reachability** | All primary actions live in the **bottom third** ("thumb zone"). The top bar is read-only status; destructive/rare actions never sit under the resting thumb. |
| **Read it in <3 seconds** | On opening, a player must instantly understand **(a) what's bottlenecking the line** and **(b) what the next goal is**. The slowest station glows; the next goal shows as a single pinned chip. |
| **Cozy, never stressful** | No timers that punish, no alarm-red, no nag walls. Idle means *the game waits for you kindly*. |
| **Juicy & tactile** | Every tap squashes, every number tweens, every reward arcs — consistent with the Satisfying Checklist (`10-art-direction.md §12`). |
| **Progressive disclosure** | Show the garage and one button first; reveal systems (Lab, Trends, Social, Capsules) only as they unlock. |

**Reachability map (portrait):**

```
┌─────────────────────────┐
│   TOP BAR (read-only)    │  ← status only: currencies, trend pill
│                          │
│                          │
│      HARD-TO-REACH       │  ← rare/safe-only controls (settings)
│                          │
│ . . . . . . . . . . . . .│
│       EASY REACH         │  ← FABs (Squish it!, Collect)
│       (THUMB ZONE)       │
│   [ BOTTOM NAV BAR ]     │  ← primary navigation
└─────────────────────────┘
```

---

## 2. Screen Inventory & Information Architecture

### 2.1 Navigation Map (ASCII)

```
                          ┌──────────────────────────┐
                          │   APP LAUNCH / SPLASH     │
                          │   (mascot "Squishy")      │
                          └────────────┬─────────────┘
                                       │
                          ┌────────────▼─────────────┐
                          │   WELCOME-BACK MODAL      │  (if returning w/ offline earnings)
                          │   offline $ + squishy pile│
                          └────────────┬─────────────┘
                                       │
        ┌──────────────────────────────▼──────────────────────────────┐
        │                  FACTORY  (HOME / default)                    │
        │      live line · bottleneck glow · upgrade buttons · FABs     │
        └──┬─────────────┬───────────────┬──────────────┬─────────────┬─┘
           │             │               │              │             │
   ┌───────▼──┐  ┌───────▼─────┐  ┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼──────┐
   │ FACTORY  │  │ SQUISHYPEDIA│  │  SQUISH LAB │ │   SHOP    │ │   SOCIAL   │
   │  (tab)   │  │   (tab)     │  │   (tab)     │ │   (tab)   │ │   (tab)    │
   └───┬──────┘  └──────┬──────┘  └──────┬──────┘ └─────┬─────┘ └─────┬──────┘
       │                │                │              │             │
   ┌───▼────────┐  ┌────▼─────┐    ┌─────▼──────┐  ┌────▼─────┐  ┌────▼─────────┐
   │ Station     │  │ Item     │    │ Skill node │  │ Coins    │  │ Squishygram  │
   │ upgrade     │  │ detail   │    │ detail /   │  │ Gems     │  │ feed + photo │
   │ sheet       │  │ (hero +  │    │ "Rebrand & │  │ Capsule  │  │ mode         │
   │             │  │  stats)  │    │  Go Viral" │  │ Machine  │  │              │
   │ Employee    │  │          │    │            │  │ Squish   │  │ Trend Radar  │
   │ roster /    │  │          │    │            │  │ Club     │  │ detail       │
   │ assignment  │  │          │    │            │  │          │  │              │
   └─────────────┘  └──────────┘    └────────────┘  └──────────┘  └──────────────┘

  GLOBAL OVERLAYS (reachable from anywhere): Settings · Trend Radar pill →
  Trend detail · Daily reward · Notifications/Quests · Confirm-purchase sheets.
```

### 2.2 Screen Inventory

| # | Screen | Entry | Purpose |
| --- | --- | --- | --- |
| 1 | **Splash / Loading** | App launch | Brand moment (mascot), preload. |
| 2 | **Welcome-Back** | Return after idle | Claim offline earnings; tap the squishy pile. |
| 3 | **Factory (Home)** | Default tab | The live production line; core loop. |
| 4 | **Station Upgrade Sheet** | Tap a station | Upgrade a machine; see bottleneck info. |
| 5 | **Employee Roster / Assignment** | Factory → Staff | Hire, view, assign animals to stations. |
| 6 | **Squishypedia** | Tab | Collection grid + item detail. |
| 7 | **Squish Lab** | Tab | Prestige skill tree + "Rebrand & Go Viral". |
| 8 | **Trend Radar** | Top pill / Social | Live trends, hype curve, focus a trend. |
| 9 | **Shop** | Tab | Coins/Gems offers, Capsule Machine, Squish Club. |
| 10 | **Capsule Machine** | Shop | Gacha opening flow. |
| 11 | **Squishygram** | Social tab | In-game social feed + photo mode. |
| 12 | **Settings / Accessibility** | Global | Audio sliders, accessibility, account. |

---

## 3. HUD Layout (Factory / Home)

Portrait wireframe of the default screen:

```
┌───────────────────────────────────────────────┐
│ 💰 12.4K   💎 38   📈 1,204        ⚙           │  ← TOP BAR (read-only status)
│ ┌───────────────────────────────────────────┐ │
│ │ 🔥 Trend Radar:  Frog Summer  ▲ rising  ›  │ │  ← TREND RADAR PILL (tap → detail)
│ └───────────────────────────────────────────┘ │
│                                                 │
│         ☀  (soft GI, cream background)          │
│      ┌────────────────────────────────────┐    │
│      │   ~30° ISOMETRIC FACTORY VIEW       │    │
│      │                                     │    │
│      │  [Foam]→[Shape]→[Paint]→[Scent]→    │    │  ← LIVE LINE (6 machines)
│      │   ▲ glowing = bottleneck (amber)    │    │
│      │     [Pkg]→[Ship]🚚  💰→→→ (coins arc)│    │
│      │   🐹 🐸 walking · emoting           │    │
│      └────────────────────────────────────┘    │
│                                                 │
│   ┌─────────────┐               ┌────────────┐  │
│   │  ⬆ Upgrade  │               │  🟣 Squish │  │  ← FLOATING ACTION BUTTONS
│   │  Line  +12% │               │    it!     │  │     (left: context upgrade)
│   └─────────────┘               └────────────┘  │     (right: "The Squish")
│                                                 │
│  📌 Next goal: reach 📈 2,000 to unlock Stage 3 │  ← PINNED NEXT-GOAL CHIP
│ ┌───────────────────────────────────────────┐ │
│ │ [🏭 Factory] [📖 Pedia] [🧪 Lab] [🛍 Shop] [📱 Social] │  ← BOTTOM NAV (5 tabs)
│ └───────────────────────────────────────────┘ │
└───────────────────────────────────────────────┘
```

**Top bar (read-only):** Coins 💰, Gems 💎, Followers 📈 — left to right, tabular Baloo 2 numbers that **tween** on change. A `+` on Gems opens Shop. Settings ⚙ top-right (out of thumb zone). Coins overflow uses idle-friendly suffixes (K, M, B, aa…).

**Trend Radar pill:** shows the **active trend name + state arrow** (▲ rising / ● peak / ▼ decay). Tap → Trend Radar detail. Glows coral on a hot trend.

**Bottom nav:** five tabs — **Factory · Squishypedia · Squish Lab · Shop · Social**. Active tab squashes + lifts with a soft shadow; badge dots for new content. Always reachable in the thumb zone.

**Floating action buttons (FABs):**
- **Left FAB — contextual Upgrade:** shows the best-value next upgrade (usually the bottleneck station) with its `%` gain; coral when affordable.
- **Right FAB — "Squish it!":** opens/triggers **"The Squish"** tap-to-deform minigame. Primary tactile button, always present on Home.
- A transient **Collect** FAB appears when offline/queued earnings are claimable.

---

## 4. Key Screen Wireframes

### 4.1 Factory — Station Upgrade Sheet

Tapping a station raises a bottom sheet (stays in thumb zone):

```
┌───────────────────────────────────────────────┐
│            (factory dimmed behind)              │
│ ┌───────────────────────────────────────────┐ │
│ │  🎨 Paint Station            Lv. 7          │ │
│ │  ───────────────────────────────────────── │ │
│ │  Output:   8.0 → 9.2 /s     ▲ +15%          │ │
│ │  Quality:  +6  (feeds qualityMult 1.8×)     │ │
│ │  Status:   ⚠ BOTTLENECK (slowest station)  │ │  ← amber, friendly
│ │                                             │ │
│ │  Assigned: 🐸 Frog Designer (Creative)      │ │
│ │            [ Reassign ▸ ]                    │ │
│ │  ───────────────────────────────────────── │ │
│ │  ┌───────────────┐   ┌───────────────────┐ │ │
│ │  │ ⬆ Upgrade      │   │ ⬆⬆ Max Affordable │ │ │
│ │  │   💰 4.2K       │   │    💰 31K (×9)     │ │ │
│ │  └───────────────┘   └───────────────────┘ │ │
│ └───────────────────────────────────────────┘ │
└───────────────────────────────────────────────┘
```

- The **bottleneck banner** explains *why* this matters ("upgrading this raises whole-line output").
- Buy-1 / Buy-Max(affordable) buttons; cost in the relevant currency; affordable = coral, unaffordable = desaturated Common.
- Upgrade triggers number tween + station squash + sparkle (see §5).

### 4.2 Employee Roster / Assignment

```
┌───────────────────────────────────────────────┐
│  ← Staff                         Hire 🪙        │
│ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐│
│ │ 🐹 Intern│ │🐸Design │ │🦦 Eng   │ │🐼 Mgr   ││  ← roster cards
│ │ ★ Fast   │ │ ★Creativ│ │ ★Effic  │ │ ★Lucky  ││     (trait shown)
│ │ Lv.3     │ │ Lv.5    │ │ Lv.2    │ │ Lv.4    ││
│ │ @Foam    │ │ @Paint  │ │ @Shape  │ │ unassgn ││
│ └─────────┘ └─────────┘ └─────────┘ └─────────┘│
│  ───────────────────────────────────────────── │
│  ASSIGN TO STATION (drag a card onto a slot):   │
│   [Foam]🐹  [Shape]🦦  [Paint]🐸  [Scent]∅      │
│   [Pkg]∅    [Ship]∅                             │
│  ───────────────────────────────────────────── │
│  Tip: Creative staff on Paint/Scent raise       │
│       Quality → higher qualityMult (→2.5×).     │
└───────────────────────────────────────────────┘
```

- **Drag-to-assign** (with snap + plush *plop* feedback) or tap → pick-slot menu for accessibility.
- Each card: species, trait star, level, current assignment. Trait→station synergy hinted inline.

### 4.3 Squishypedia (Collection)

Grid view → tap → hero detail.

```
┌───────────────────────────────────────────────┐         ┌───────────────────────────────────┐
│  📖 Squishypedia        142 / 300  ✦           │         │  ← Blobby the Blobfish             │
│  Filters: [All][Common][Unc][Rare][Epic][Leg]✦ │         │ ┌───────────────────────────────┐ │
│ ┌────┐┌────┐┌────┐┌────┐                        │         │ │   (hero 3D pose, rotatable)   │ │
│ │ 🩷 ││ 🐸 ││ ❓ ││ 🟦 │  ← owned vs ❓ silhouette│  tap →  │ │   ✦ RARE (sky frame)          │ │
│ │Leg ││Unc ││ ?? ││Rare│                        │ ───────►│ └───────────────────────────────┘ │
│ └────┘└────┘└────┘└────┘                        │         │  Rarity: Rare ◆◆◆ (sky)            │
│ ┌────┐┌────┐┌────┐┌────┐                        │         │  Quality best: 92/100              │
│ │ 🟪 ││ 🥚 ││ 🌀 ││ 🩷 │                        │         │  Trend bonus: Oceancore +20%       │
│ │Epic││ ?? ││Myth││Comm│                        │         │  Sell value: 💰 340 (×1.9 qual)    │
│ └────┘└────┘└────┘└────┘                        │         │  [ 📸 Squishygram ]  [ ⭐ Favorite ]│
│  (locked = ❓ silhouette + rarity frame only)    │         └───────────────────────────────────┘
└───────────────────────────────────────────────┘
```

- Cells show a **rarity-colored frame + pattern** (not color alone — see §7). Unowned = `❓` silhouette so collection gaps are enticing, not blank.
- Detail: rotatable hero pose, rarity (color **+** pip count **+** label), best quality recorded, trend synergy, sell value, and a **📸 Squishygram** shortcut to photo mode.

### 4.4 Squish Lab (Prestige Skill Tree)

```
┌───────────────────────────────────────────────┐
│  🧪 Squish Lab            🧠 SK: 4   ✦          │
│                                                 │
│        ( ⭐ )                                    │
│       /  |  \                                   │
│   (💰+) (📈+) (🔥+)        ← branch roots        │
│     |     |     |                               │
│   (○)   (●)   (○)         ● = owned  ○ = locked │
│     |     |                                     │
│   (○)   (●)──(○)          (lavender nodes,      │
│     |                       soft glow lines)    │
│   (🔒)  reach 🧠 6 to unlock                     │
│  ───────────────────────────────────────────── │
│  Node: "Viral Coins" — Coin gain +25% per rank  │
│         Cost: 🧠 1   Rank 2/5                    │
│         [ Learn (🧠 1) ]                         │
│  ───────────────────────────────────────────── │
│  ┌───────────────────────────────────────────┐ │
│  │   🌀  REBRAND & GO VIRAL                    │ │  ← prestige CTA
│  │   Reset → earn 🧠 +6 SK  ·  +18% permanent  │ │
│  │   [ Go Viral ]                              │ │
│  └───────────────────────────────────────────┘ │
└───────────────────────────────────────────────┘
```

- Pan/zoom tree of lavender nodes; owned nodes glow, locked nodes show their gate. Branches map to Coins / Followers / Trends archetypes.
- Bottom: **"Rebrand & Go Viral"** prestige action with a clear preview of SK earned + permanent bonus, behind a friendly confirm (with confetti payoff per `10-art-direction.md §9`).

### 4.5 Trend Radar

```
┌───────────────────────────────────────────────┐
│  🔥 Trend Radar                                 │
│   hype                                          │
│    ▲            ╭─●─╮  ← PEAK                    │
│    │          ╭╯    ╰╮                           │
│    │  rising ╭╯      ╰╮ decay                    │
│    │       ╭╯         ╰─╮                        │
│    └───────┴───────────┴────────►  time         │
│                                                 │
│  ACTIVE:  🐸 Frog Summer    ▲ rising  (2d left) │
│           Bonus: Frog & Mint squishies +35%     │
│           [ Focus production ▸ ]                │
│  ───────────────────────────────────────────── │
│  UPCOMING:  🌊 Oceancore Month   in 1d          │
│             🧈 Butter Craze       in 4d          │
│  Reward currency: 🔥 Trend Tokens               │
└───────────────────────────────────────────────┘
```

- A literal **rise → peak → decay hype curve** with the current position marked. The state also mirrors into the HUD Trend pill.
- "Focus production" nudges the line toward trend-matching squishies; matching sales pay **🔥 Trend Tokens** + bonus.

### 4.6 Shop

```
┌───────────────────────────────────────────────┐
│  🛍 Shop                                        │
│  [ 💎 Gems ] [ 🥚 Capsules ] [ 💛 Squish Club ] │  ← segmented
│  ───────────────────────────────────────────── │
│  💎 GEM PACKS                                    │
│  ┌────────┐┌────────┐┌────────┐┌────────┐       │
│  │ 80 💎  ││ 500 💎 ││1200 💎 ││6500 💎 │       │
│  │ $0.99  ││ $4.99⭐ ││ $9.99  ││$49.99  │       │  ⭐ = best value tag
│  └────────┘└────────┘└────────┘└────────┘       │
│  ───────────────────────────────────────────── │
│  🥚 CAPSULE MACHINE       [ Open 1 · 50💎 ]      │
│                           [ Open 10 · 450💎 ]    │
│  💛 SQUISH CLUB (VIP)   2× offline · daily 💎     │
│                           [ Subscribe ]          │
└───────────────────────────────────────────────┘
```

- Soft, non-aggressive monetization: best-value tag, no countdown pressure walls. Premium surfaces use the lavender premium gradient.
- **Confirm-purchase sheet** for all IAP; restore-purchases in Settings.

### 4.7 Welcome-Back (Offline Earnings)

```
┌───────────────────────────────────────────────┐
│            ✦  Welcome back!  ✦                  │
│        (mascot "Squishy" waving 🩷)             │
│                                                 │
│   While you were away (4h 12m) your team made:  │
│                                                 │
│              💰  +18,420                         │
│              📈  +312 Followers                  │
│                                                 │
│     ┌───────────────────────────────────────┐  │
│     │  🩷🐸🟦🟪🩵  a PILE of squishies!  🟨🩷  │  │  ← tappable pile
│     │   (tap to pop them for bonus coins!)   │  │     each tap = squish + coin
│     └───────────────────────────────────────┘  │
│                                                 │
│            [  Collect & Continue  ]             │
│        (💛 Squish Club members earn 2×)         │
└───────────────────────────────────────────────┘
```

- Offline earnings summary with tweening totals. The **tappable squishy pile** turns claiming into a mini "The Squish" moment (each pop = squash + coin arc + ASMR), rewarding engagement without forcing it.

### 4.8 Capsule Machine (Gacha)

```
┌───────────────────────────────────────────────┐
│  🥚 Capsule Machine                             │
│        ┌───────────────┐                        │
│        │   ╭─────────╮  │   ← big rounded        │
│        │   │  🥚🥚🥚  │  │     glass machine      │
│        │   │ 🥚🥚🥚🥚 │  │     full of pastel     │
│        │   ╰────┬────╯  │     capsules           │
│        │      [crank]   │                        │
│        └───────────────┘                        │
│   Odds:  Com 60% · Unc 25% · Rare 10% ·          │
│          Epic 4% · Leg 0.9% · Mythic 0.1% ✦      │  ← odds always visible
│   ┌──────────────┐   ┌────────────────────────┐ │
│   │ Open 1 · 50💎 │   │ Open 10 · 450💎 (1 Rare+│ │
│   └──────────────┘   │           guaranteed)   │ │
│                      └────────────────────────┘ │
└───────────────────────────────────────────────┘
```

- **Reveal flow:** crank → capsule drops & wobbles → cracks open → rarity-scaled celebration (Common = soft pop; Mythic = full-screen holographic confetti per `10-art-direction.md §3.2/§9`).
- **Published odds always visible** (compliance + trust). Pity rule on 10-pulls (≥1 Rare+).

### 4.9 Squishygram (Social Feed + Photo Mode)

```
┌───────────────────────────────────────────────┐         ┌───────────────────────────────────┐
│  📱 Squishygram          🔥 Trend Radar ›       │         │  📸 Photo Mode                     │
│ ┌───────────────────────────────────────────┐ │         │ ┌───────────────────────────────┐ │
│ │ @SquishCo · just shipped 100 Blobfish! 🐟  │ │         │ │  (pose your squishy + staff,   │ │
│ │ [ photo of squishy on cream backdrop ]     │ │  📸 →   │ │   pick backdrop, sticker, FX)  │ │
│ │ ❤ 1.2K   💬 84    + 120 📈                  │ │ ──────► │ │  [bg][sticker][frame][trend🔥] │ │
│ └───────────────────────────────────────────┘ │         │ └───────────────────────────────┘ │
│ ┌───────────────────────────────────────────┐ │         │  [ Post → +📈 Followers ]          │
│ │ 🦊 Fox Marketer reposted Frog Summer 🔥     │ │         │  [ Save / Share clip ]             │
│ └───────────────────────────────────────────┘ │         └───────────────────────────────────┘
│  [ + Create Post / 📸 Photo Mode ]              │
└───────────────────────────────────────────────┘
```

- The feed is the **Followers 📈 meta loop** surface: posting trend-matched squishies grows followers (social multiplier + unlock gates).
- **Photo Mode:** stage squishies + employees, choose backdrop/sticker/frame/trend overlay, post for Followers, save/share externally (shareable ASMR-adjacent content, ties to `18-audio-design.md`).

---

## 5. Core Interaction & Feedback Patterns

Every pattern below is **visual + audio + haptic** (tri-modal), consistent with the Satisfying Checklist.

| Pattern | Behavior |
| --- | --- |
| **Button squash** | Press → squash to ~92% (`motion.tap`), release → spring pop to 108% → settle. Soft shadow compresses on press. |
| **Number tween** | Currency & stat changes **count up** over 400–600 ms (`motion.number`), tabular figures, with a small `+Δ` flyup. Never snap. |
| **Coin arc** | Sales/collects spawn coins that arc to the 💰 counter and pop on arrival (`10-art-direction.md §9`). |
| **Toast** | Lightweight bottom toast for events ("New squishy! ✦", "Trend rising 🔥"); `motion.toast`, auto-dismiss 2.2 s, tappable to act. |
| **Celebration** | Tiered: minor (sparkle + chime), major (badge pop + confetti), epic (full-screen — prestige, Mythic). Escalation mirrors reward size. |
| **Batch-sell juice** | Selling a batch fires a *cascade*: rapid stagger of coin arcs + rising pitch coin-pops + a satisfying "ka-ching" crescendo at the Shipping Dock; counter tweens to the new total. Volume of feedback scales with batch size (capped). |
| **"The Squish"** | Tap-to-deform with juicy spring (`10-art-direction.md §10.1`): wobble + ASMR squish + haptic + combo counter on streaks. |
| **Affordance states** | Affordable = coral & lifted; unaffordable = desaturated Common, gentle shake (no harsh red) if tapped; locked = `❓`/lock + gate text. |
| **Bottleneck cue** | Slowest station glows amber + small "slow" pip; tapping it deep-links to its upgrade sheet. |
| **Empty states** | Mascot "Squishy" + friendly copy ("Your Squishypedia is hungry — go ship something! 🩷"). |

---

## 6. Onboarding / FTUE — First 90 Seconds

Beat-by-beat, guided by the mascot **"Squishy"**, gated and forgiving (no fail states). One action highlighted at a time; everything else dimmed.

| Time | Beat | What the player does / sees |
| --- | --- | --- |
| **0:00–0:08** | **Cold open** | Splash → straight into **The Garage** (Stage 1). Warm light, one **Foam Mixer**, cozy clutter. Mascot waves: *"Welcome! Let's make our first squishy. 🩷"* |
| **0:08–0:20** | **First squishy** | Highlighted tap on the Foam Mixer → a blob plops out and **jiggles**. Big squash + ASMR squish + haptic. Mascot: *"Soooo squishy!"* |
| **0:20–0:35** | **Run the line** | The blob auto-plops down the line (Shape→Paint→Scent→Pkg→Ship). Each station does its signature anim/VFX. Player just watches the satisfying first run. |
| **0:35–0:50** | **First sale** | Box ships → **coin arc + "ka-ching"** → 💰 counter tweens up. Mascot: *"We made our first sale! Ship it! 🚚"* Coins celebrated. |
| **0:50–1:05** | **First upgrade** | Left FAB pulses: *"Upgrade the line!"* Tap → number jumps, output visibly faster, more squishies flow. Reinforces the core loop (make → sell → upgrade). |
| **1:05–1:20** | **"The Squish" tease** | Right FAB pulses **"Squish it!"** → first hands-on tap-to-deform. Combo sparkles. Mascot: *"Squish for bonus coins anytime!"* |
| **1:20–1:35** | **Trend tease** | Trend Radar pill slides in glowing: *"🔥 Frog Summer is trending — frog squishies sell big!"* Tap shows the hype curve (light touch; full system unlocks soon). |
| **1:35–1:30+** | **Self-directed** | Pinned **next-goal chip** appears ("📈 reach 50 Followers → unlock Stage 2"). Tutorial hand-holding ends; nav tabs reveal progressively as features unlock. |

**FTUE principles:** never block the back-button-equivalent harshly, allow skipping after the first sale, persist progress, and **introduce one currency/system at a time** (Coins → Followers → Trends → SK/Lab → Capsules/Social) to avoid overload.

---

## 7. Accessibility

| Area | Implementation |
| --- | --- |
| **Colorblind-safe rarity** | Rarity is encoded by **color + label text + pip count + frame pattern**: Common (no pips, plain frame), Uncommon (1 pip, dotted), Rare (2 pips, dashed), Epic (3 pips, double-line), Legendary (4 pips + ✦ + shimmer), Mythic (5 pips + 🌈 + animated frame). Never color alone. |
| **Dynamic font scaling** | Respects OS text-size; UI reflows (tables → stacked rows, labels wrap). Min tap target 48×48 dp regardless of scale. |
| **Reduced-motion** | Toggle scales motion tokens to ~40% and disables ambient idle loops, holographic spin, screen-shake, and confetti density (`10-art-direction.md §10.2`). Game stays fully playable & pleasant. |
| **Left / right-hand mode** | Mirror FAB and key-action placement; bottom nav stays centered. Setting in Accessibility. |
| **Haptics** | Tap (light), upgrade (medium), big reward/Mythic (success pattern), error (single soft tick, never buzzy alarm). Fully toggleable; paired with audio (`18-audio-design.md`). |
| **One-hand reachability** | All required actions in the bottom thumb zone (§1); nothing essential under the status bar. |
| **Audio independence** | No information conveyed by sound alone — every cue has a visual twin (toasts, badges, counters). Separate Music/SFX sliders + master mute. |
| **Localization-ready** | No baked text in art; strings externalized; layouts use flexible containers that tolerate +40% string length (German/French) and CJK line-breaking. RTL mirroring supported. Numbers use locale separators. |
| **Readable contrast** | Ink `#6B6473` on Cream `#FFF8F0` meets WCAG AA for body; never rely on pastel-on-pastel for critical text (add Ink or a soft Ink scrim). |
| **Cognitive load** | Progressive disclosure (§1, §6); one pinned goal at a time; no twitch/timing-fail mechanics. |

---

## 8. HUD / UX Juice Standards

These mirror `10-art-direction.md §12` and bind the UI to the art bible. Every shippable UI element must satisfy:

- [ ] **Tri-modal feedback** on every interaction — visual squash **+** sound **+** haptic.
- [ ] **Buttons squash & pop** (`motion.tap`); affordable states are coral & lifted.
- [ ] **Counters tween** (`motion.number`) with a `+Δ` flyup; never snap.
- [ ] **Rewards arc** to their destination and pop on arrival.
- [ ] **Bottleneck & next-goal readable in <3s** — glowing station + pinned goal chip.
- [ ] **Celebrations escalate** with reward size (sparkle → confetti → full-screen).
- [ ] **Toasts are gentle & dismissible**; no modal nag walls; no alarm-red.
- [ ] **Everything stays in the thumb zone**; targets ≥48 dp; reachable one-handed.
- [ ] **Reduced-motion & colorblind paths** verified for every new screen.
- [ ] **Palette & type locked** to `10-art-direction.md §3 / §11.1`.
- [ ] **It feels squeezable** — even the UI should feel soft and tactile.

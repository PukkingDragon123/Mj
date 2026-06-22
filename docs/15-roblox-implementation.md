# 15 · Roblox Implementation

> Build guide for the **Roblox edition** of **Squishy.co** — a cozy 3D isometric idle tycoon about building a viral squishy-toy company. This document covers the Luau tech stack, server-authoritative architecture, persistence, the idle simulation, stylized rendering, kawaii-animal employee NPCs, ethical monetization, anti-exploit, virality, and ops.
>
> **Sibling edition:** see `16-mobile-implementation.md`. The two editions **share design canon but not code** — Roblox is the social/UGC-first edition; Mobile is the premium-fidelity edition.

---

## 15.1 · Platform Philosophy & Edition Differences

Squishy.co on Roblox prioritizes **discoverability, social play, and UGC** over raw fidelity. The Roblox renderer, the 64-bit-unsafe Luau number type, and the shared-server model push several deliberate simplifications.

| Area | Mobile (premium) | Roblox (this doc) | Why |
|---|---|---|---|
| Rendering | URP toon + custom soft shaders | MeshPart + `SurfaceAppearance` PBR-lite | No custom shader pipeline on Roblox |
| Squish deform | Blendshapes + spring physics | Bone jiggle + scale tween | No per-vertex shader control |
| Big numbers | `double` / BreakInfinity | mantissa+exponent module (Luau `number` is f64, unsafe > 2^53) | Identical math, different storage |
| Economy authority | Client sim + server validation | **Fully server-authoritative** | Roblox client is fully untrusted |
| Monetization | StoreKit / Play Billing | `MarketplaceService` (Passes + Dev Products) | Platform billing |
| Ads | Opt-in rewarded (AppLovin MAX) | **None** (Roblox policy + audience) | Roblox forbids 3rd-party ads |
| Offline cap | up to 24h (Gem-extendable) | up to 24h (Game Pass + Gems) | Same design, same formula |
| Live trends | Remote config push | `MessagingService` + DataStore config | No app-store gate either way |

**Shared canon (do not contradict):** Currencies are Coins 💰 (earned only), Squish Gems 💎 (only real-money currency), Followers 📈 (never purchasable), Squish Knowledge 🧠 / SK (prestige, never purchasable), Trend Tokens 🔥, Mystery Capsules 🥚. Production is a **conveyor LINE of 6 machines**: Foam Mixer → Shape Press → Paint Station → Scent Machine → Packaging Machine → Shipping Dock.

---

## 15.2 · Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | **Luau** (strict mode `--!strict`) | Typed; catches the f64 footguns early |
| IDE | **Roblox Studio** + VS Code | Studio for play-test, VS Code for authoring |
| Sync | **Rojo 7** + Git | Filesystem ↔ Studio; source of truth is Git, not the `.rbxl` |
| Project build | Rojo `default.project.json` | Maps `src/` → DataModel services |
| Data store | **ProfileService** | Session-locking, autosave, reconciliation (primary recommendation) |
| Data store (alt) | DataStore2 | Acceptable fallback; ProfileService preferred for session locks |
| Framework | **Knit** (services + controllers) | Or a thin hand-rolled service loader; Matter (ECS) optional for NPC sim |
| Async | **Promise** (evaera) | Wrap DataStore + Marketplace calls |
| Events | **Signal** (sleitnick / GoodSignal) | Decouple services from RemoteEvents |
| Networking | **Net** or raw Remotes | Typed remote wrappers, rate-limit built in |
| Big numbers | Custom `BigNum` module | mantissa (f64) + exponent (int); see §15.4 |
| Tween/juice | `TweenService`, `Spring` module | Client-side visual prediction only |
| Tests | **TestEZ** + Lune (headless Luau) | Sim core runs headless in CI |

**Rojo project layout (Git → Studio):**

```
squishy-roblox/
├── default.project.json
├── aftman.toml                 # Rojo, Wally, Lune, StyLua pinned versions
├── wally.toml                  # ProfileService, Knit, Promise, Signal, Net
├── src/
│   ├── ServerScriptService/
│   │   └── Server/
│   │       ├── init.server.luau        # boots Knit, requires all services
│   │       └── Services/
│   │           ├── DataService.luau
│   │           ├── EconomyService.luau
│   │           ├── FactoryService.luau
│   │           ├── EmployeeService.luau
│   │           ├── TrendService.luau
│   │           ├── MonetizationService.luau
│   │           ├── PrestigeService.luau
│   │           ├── NotificationService.luau
│   │           └── AntiExploitService.luau
│   ├── ReplicatedStorage/
│   │   └── Shared/
│   │       ├── BigNum.luau             # mantissa+exponent math
│   │       ├── Formulas.luau           # SINGLE source of all canon formulas
│   │       ├── Config/                 # squishies, employees, stages, trends
│   │       ├── Remotes.luau            # typed remote definitions
│   │       └── Packages/               # Wally deps
│   └── StarterPlayer/
│       └── StarterPlayerScripts/
│           └── Client/
│               ├── init.client.luau
│               └── Controllers/
│                   ├── CameraController.luau     # locks ~30° iso
│                   ├── FactoryRenderController.luau
│                   ├── JuiceController.luau       # predictive squash/stretch
│                   ├── UIController.luau
│                   └── TheSquishController.luau   # tap-to-deform minigame
```

> **Rule:** `Formulas.luau` and `BigNum.luau` live in `ReplicatedStorage/Shared` so client and server compute *identically*, but **only the server's result is authoritative**. The client uses them purely to predict visuals.

---

## 15.3 · Architecture — Server-Authoritative Economy

Every Coin, Gem, Follower, SK point, upgrade, and purchase is **owned and validated by the server**. The client renders, predicts juice, and sends *intent* ("I want to buy Foam Mixer upgrade"); it never reports balances.

```
                        ┌──────────────────────────────────────────┐
                        │              SERVER (trusted)             │
                        │                                            │
  RemoteEvent (intent)  │   ┌──────────────┐   ┌────────────────┐   │
 ───────────────────────┼──▶│ AntiExploit  │──▶│  EconomyService │  │
  BuyUpgrade / Collect   │   │  (rate-limit,│   │ (validates cost │  │
  PrestigeRequest        │   │   delta check)│  │  vs balance,    │  │
                        │   └──────────────┘   │  mutates profile)│  │
                        │           │           └───────┬────────┘   │
                        │           ▼                    │            │
                        │   ┌──────────────┐    ┌────────▼────────┐   │
                        │   │ FactoryService│◀──│  DataService    │   │
                        │   │ (line rate,   │   │ (ProfileService │   │
                        │   │  bottleneck,  │   │  session lock)  │   │
                        │   │  quality)     │   └────────┬────────┘   │
                        │   └──────┬───────┘             │            │
                        │   ┌──────▼───────┐   ┌─────────▼────────┐   │
                        │   │EmployeeService│  │MonetizationService│  │
                        │   │ TrendService  │  │ (ProcessReceipt) │   │
                        │   │ PrestigeService│ └──────────────────┘   │
                        │   └──────────────┘                          │
                        └───────────────┬────────────────────────────┘
                                        │ RemoteEvent (authoritative state)
                                        ▼
                        ┌──────────────────────────────────────────┐
                        │              CLIENT (untrusted)            │
                        │  Controllers: Camera · FactoryRender ·     │
                        │  Juice · UI · TheSquish                    │
                        │  → predicts squash/stretch, reconciles to  │
                        │    server state on next replicate          │
                        └──────────────────────────────────────────┘
```

### Service responsibilities

| Service | Owns | Talks to |
|---|---|---|
| **DataService** | ProfileService lifecycle, profile shape, autosave, migration | all (read/write profile) |
| **EconomyService** | Currency mutation, upgrade-cost validation, the canonical `coins = …` formula | Factory, Monetization, Prestige |
| **FactoryService** | 6-machine line, throughput, bottleneck, quality, employee buffs | Economy, Employee |
| **EmployeeService** | Hiring, traits, station assignment, NPC buff math | Factory |
| **TrendService** | Trend Radar rotation, `trendMult`, Trend Tokens, cross-server sync via `MessagingService` | Economy, Factory |
| **PrestigeService** | "Rebrand & Go Viral", SK gain, Squish Lab skill tree, `globalMult` | Economy, Data |
| **MonetizationService** | Game Passes, Dev Products, `ProcessReceipt`, Premium payouts | Economy, Data |
| **NotificationService** | In-game toasts, capsule-ready, offline-cap-full, badge awards | client UI, Badge |
| **AntiExploitService** | Remote rate-limit, delta sanity, anti-dupe, anti-speedhack | all remotes (gatekeeper) |

### Remote design (typed, validated)

| Remote | Type | Direction | Validation |
|---|---|---|---|
| `BuyMachineUpgrade` | RemoteEvent | C→S | machine id ∈ 6 line slots; cost ≤ balance |
| `HireEmployee` | RemoteFunction | C→S→C | employee unlocked; Coins/Gems sufficient |
| `AssignEmployee` | RemoteEvent | C→S | NPC owned; station valid |
| `CollectOffline` | RemoteFunction | C→S→C | once per session; server computes amount |
| `RequestPrestige` | RemoteFunction | C→S→C | LifetimeCoins ≥ threshold |
| `PurchaseProduct` | (MarketplaceService) | platform | `ProcessReceipt` only |
| `StateSync` | RemoteEvent | S→C | server pushes authoritative deltas |
| `TrendUpdate` | RemoteEvent | S→C (all) | server broadcasts active trend |
| `DoTheSquish` | RemoteEvent | C→S | rate-limited; grants tiny capped reward |

> RemoteFunctions are used **only** server-bound where the client must await a result (purchase/prestige confirmations). High-frequency state goes one-way S→C via `StateSync` to avoid yielding the server on client calls.

---

## 15.4 · Big-Number Handling

Idle values blow past `2^53 ≈ 9.0e15`, where Luau's f64 `number` loses integer precision. **Never store late-game currency as a plain number.** Use a mantissa+exponent representation.

```luau
-- ReplicatedStorage/Shared/BigNum.luau  (sketch)
export type Big = { m: number, e: number }   -- value = m * 10^e, 1 ≤ |m| < 10 (normalized)

local BigNum = {}

function BigNum.new(m: number, e: number): Big
    return BigNum.normalize({ m = m, e = e })
end

function BigNum.add(a: Big, b: Big): Big ... end   -- align exponents, then add mantissas
function BigNum.mul(a: Big, b: Big): Big           -- m = a.m*b.m, e = a.e+b.e, normalize
    return BigNum.normalize({ m = a.m * b.m, e = a.e + b.e })
end
function BigNum.pow(a: Big, p: number): Big ... end -- for 1.12^n, 1.10^level
function BigNum.gte(a: Big, b: Big): boolean ... end
function BigNum.toShort(a: Big): string ... end     -- "1.24K", "8.7M", "3.1aa"
```

**Storage in the profile:** persist as `{ m = <number>, e = <number> }` tuples (DataStore-safe JSON). Small values (Gems, SK, slot counts) that never approach 2^53 stay as plain integers.

| Quantity | Representation | Rationale |
|---|---|---|
| Coins, LifetimeCoins | `Big` (m+e) | grows unbounded |
| Squish Gems | integer | hard-capped by spend, never huge |
| Followers | `Big` (can reach 1e9+) | drives `followerMult` |
| SK, SK_spent | integer | small (`floor(12×…)`) |
| Trend Tokens | integer | event-scale |
| Upgrade levels | integer | exponent in formula, not the value |

---

## 15.5 · Data Persistence (ProfileService)

### Session locking & lifecycle

```
Player joins
  └─▶ ProfileStore:LoadProfileAsync(key, "ForceLoad")   -- session lock acquired
        ├─ Reconcile() against template (adds new keys safely)
        ├─ ListenToRelease() → :Kick() if hijacked by another server
        ├─ run Migration ladder (see below)
        └─ build in-memory state (BigNum decode)
Player leaves / server closes
  └─▶ profile:Release()  -- final save + unlock
BindToClose
  └─▶ Release all active profiles before shutdown
```

- **Autosave:** ProfileService autosaves every ~30 s internally; we additionally call `:Save()` opportunistically after *significant* events (purchase, prestige) — never on every Coin tick.
- **Backups:** DataStore is versioned by Roblox; keep the **last 3 profile snapshots** in a `profileHistory` ring (pre-prestige, pre-migration, pre-large-purchase) for support rollbacks.
- **Key:** `Player_{userId}`.

### Profile schema (template)

```
ProfileTemplate = {
  schemaVersion = 7,
  createdAt     = <os.time>,
  lastSeenAt    = <os.time>,            -- for offline delta

  currencies = {
    coins        = { m = 0,  e = 0 },   -- Big
    gems         = 0,                    -- int (only real-money currency)
    followers    = { m = 0,  e = 0 },   -- Big
    sk           = 0,                    -- Squish Knowledge (prestige)
    skSpent      = 0,                    -- drives globalMult
    trendTokens  = 0,
    capsules     = 0,                    -- Mystery Capsules 🥚
  },

  factory = {
    stage = 1,                           -- 1..7 (Garage → Global Distribution Network)
    line  = {                            -- 6 machines, ordered
      foamMixer       = { level = 1, qualityInvest = 0 },
      shapePress      = { level = 1, qualityInvest = 0 },
      paintStation    = { level = 1, qualityInvest = 0 },
      scentMachine    = { level = 1, qualityInvest = 0 },
      packagingMachine= { level = 1, qualityInvest = 0 },
      shippingDock    = { level = 1, qualityInvest = 0 },
    },
    quality = 0,                         -- 0..100 → qualityMult 1.0..2.5
    extraLineSlots = 0,                  -- Game Pass grants
  },

  employees = {                          -- kawaii animals
    -- [uuid] = { species="Otter", trait="Lucky", station="paintStation", level=3 }
  },

  prestige = {
    rebrands = 0,
    skillTree = { },                     -- Squish Lab node -> rank
  },

  collection = {                         -- Squishypedia (100+)
    discovered = { },                    -- [squishyId] = true
  },

  monetization = {
    ownedPasses   = { },                 -- [passId] = true
    vipSquishClub = false,
    squishPassTier= 0,
    purchaseHistory = { },               -- receipt ids for idempotency
  },

  social = {
    likesGiven = 0,
    badges = { },
    invitesRewarded = { },               -- [invitedUserId] = true (anti-dupe)
  },

  meta = {
    offlineCapHours = 2,                 -- 2h base → up to 24h via Pass/Gems
    settings = { reducedMotion=false, music=true, asmr=true },
  },
}
```

### Versioning & migration

A linear migration ladder runs after `Reconcile()`:

```luau
local migrations = {
  [2] = function(p) p.collection = p.collection or { discovered = {} } end,
  [3] = function(p) p.currencies.trendTokens = p.currencies.trendTokens or 0 end,
  ...
  [7] = function(p) -- coins moved from plain number to BigNum
    if type(p.currencies.coins) == "number" then
      p.currencies.coins = BigNum.fromNumber(p.currencies.coins)
    end
  end,
}
while p.schemaVersion < CURRENT_VERSION do
  migrations[p.schemaVersion + 1](p)
  p.schemaVersion += 1
end
```

> Migrations are **forward-only and idempotent**. Never delete a key in the same patch that stops writing it — keep it one version for safe rollback.

---

## 15.6 · The Idle Simulation on Roblox

### Server tick

- **Economy tick: 1 Hz** (`task.wait(1)` accumulator, drift-corrected against `os.clock()`). Currency accrues per whole second server-side; the client interpolates the visual counter at 60fps.
- **Line/quality recompute:** event-driven (on upgrade / hire / trend change), not per tick.
- **NPC sim:** see §15.8 (separate, lower-frequency).

Per tick, for the active line (and each extra slot):

```
throughput_machine = baseRate × 1.10^level × empBonus
lineRate           = min(throughput over the 6 machines)      -- bottleneck
qualityMult        = 1.0 + (quality/100) × 1.5                -- 1.0 .. 2.5
coinsThisTick      = squishyValue × lineRate × trendMult × followerMult × qualityMult × dt
followerMult       = 1 + sqrt(Followers / 50000)
```

All multiplies route through `BigNum`. `globalMult = 1 + 0.02 × SK_spent` is applied as a final factor.

### Offline earnings on join

```
elapsed   = os.time() - profile.lastSeenAt          -- server clock, trusted
capped    = math.clamp(elapsed, 0, offlineCapSeconds) -- 2h→8h→24h per unlocks
offline   = lineRate × 0.50 × capped                -- 50% rate, canon
                × trendMult_at_logout × followerMult × qualityMult
```

- The server computes this on `CollectOffline`; the client only displays the Welcome-Back popup. `lastSeenAt` is written on `:Release()` and on autosave.
- **Anti-speedhack:** `elapsed` derives from `os.time()` (server), never the client. A negative or absurd delta (e.g., > 30 days) is clamped to 0 and flagged.

---

## 15.7 · Rendering the Factory (Pastel Kawaii, ~30° Iso)

> Goal: *everything looks soft and squeezable.* 60fps on mid-tier mobile-Roblox devices.

### Assets & materials

| Element | Technique |
|---|---|
| Squishies & machines | **MeshParts** + **`SurfaceAppearance`** (Albedo / Normal / Metalness / Roughness maps) for PBR-lite stylized look |
| Soft feel | High roughness, low metalness, subtle subsurface-fake via bright albedo + soft normals; rounded bevels in the mesh |
| Conveyor belt motion | **Beam-driven texture scroll** (`Beam.TextureSpeed`) for the belt; product squishies move via **CFrame lerp** along waypoints |
| Squishy jiggle | **Bones + a spring solver** (procedural) or, for cheap items, a non-uniform **scale tween** (`TweenService`) on squash/stretch |
| Pickups / coins | Pooled instances, scale-pop tween |

### Camera (locked isometric)

```luau
-- CameraController: fixed ~30° pitch, orthographic feel via narrow FOV + distance
camera.CameraType = Enum.CameraType.Scriptable
local PITCH = math.rad(30)
local YAW   = math.rad(45)
-- position camera on a fixed offset orbit; clamp zoom; no free-look
camera.FieldOfView = 20   -- long lens flattens perspective → iso look
```

The player **cannot free-rotate**; limited pan within the factory bounds and clamped zoom only.

### Lighting & post (pastel tuning)

| Setting | Value / intent |
|---|---|
| `Lighting.Technology` | **Future** (soft shadows, area lights) |
| Shadows | Soft, low-contrast; `GlobalShadows = true`, gentle `Brightness` |
| **Bloom** | Moderate threshold, soft intensity — makes pastels glow |
| **DepthOfField** | Mild far-blur to pop the line into focus |
| ColorCorrection | Slightly raised black point, gentle saturation bump toward pastel |
| Atmosphere | Light, high-density haze for softness |

### Streaming, budget & LOD

- **`StreamingEnabled = true`** with a tight `StreamingTargetRadius`; world-map Stages stream in/out (Stage 7 Global Distribution Network is large).
- **LOD:** swap high-poly squishies for impostor/low-poly meshes beyond N studs; cull off-camera belt items (they're behind the fixed iso frame anyway).
- **Instance pooling:** belt squishies, coin pops, and emote bubbles draw from object pools — never `Instance.new` per item.

---

## 15.8 · Employees as NPCs (Kawaii Animals)

Species: **Hamster, Frog, Otter, Panda, Fox, Capybara**. Traits: **Fast Worker, Lucky, Creative, Efficient, Trend Hunter**. They **walk the floor, emote, and buff stations**.

| Concern | Approach |
|---|---|
| Rig | **Humanoid-light** (R15-style but trimmed: no climbing/swimming states); small custom animal rig |
| Navigation | **Simple waypoint nav** between assigned station and idle spots (cheap). `PathfindingService` reserved for Stage 6–7 large floors only |
| Buffs | `empBonus` applied **server-side** in `FactoryService`; NPC visuals are cosmetic confirmation |
| Emotes | Pre-baked animations (wave, sparkle, sleepy) triggered on idle/level-up |
| Performance | **Cap active animations** (e.g., ≤ 12 animating NPCs visible); pool & freeze off-camera NPCs; throttle nav updates to ~5 Hz |

**Trait → buff mapping (server math):**

| Trait | Effect |
|---|---|
| Fast Worker | +throughput at assigned machine (raises that machine's `1.10^level` effective factor) |
| Lucky | + capsule / rare-squishy drop chance |
| Creative | + quality contribution at station |
| Efficient | reduces upgrade cost growth slightly at station |
| Trend Hunter | + Trend Token gain while a trend is active |

---

## 15.9 · Monetization on Roblox (Ethical)

> **Hard rules (shared canon):** Gems buy **time & cosmetics, never power**. No gameplay squishy is paywalled. **Followers and SK are never purchasable.** Roblox edition uses **no third-party ads**.

### Gems ↔ Robux

Squish Gems 💎 are the **only real-money currency**. On Roblox they are obtained via **consumable Developer Products** priced in Robux. Gems then buy time-skips, capsules, and cosmetics in-game.

| Robux product | Grants |
|---|---|
| Pocketful of Gems | small Gem pack |
| Bag of Gems | medium Gem pack (+bonus) |
| Crate of Gems | large Gem pack (best value) |

### Game Passes (one-time, permanent — convenience only)

| Game Pass | Effect | Ethical check |
|---|---|---|
| **Auto-Collect** | Auto-gathers shipped squishies (QoL) | convenience, not power |
| **×2 Coins** | Doubles Coin *rate* | accelerates time, ceilings unchanged |
| **VIP Squish Club** | Daily Gems, cosmetic flair, exclusive emotes | cosmetic + time |
| **Extra Line Slot** | Unlock an additional production line slot | content access, also earnable in-game |
| **+Offline Time** | Raises offline cap (e.g., 8h → 24h tier) | time, capped by formula |

### Developer Products (consumable, repeatable)

| Dev Product | Grants |
|---|---|
| Gem packs (S/M/L) | Gems |
| **Time-Skip** (1h / 4h / 8h) | Instantly credits offline-rate earnings for that span |
| **Capsule Bundle** | Mystery Capsules 🥚 (gacha pulls) |
| **Squish Pass** purchase/tier | Premium battle-pass track (cosmetic + Gem rewards) |

### MarketplaceService flow + `ProcessReceipt` idempotency

```luau
-- MonetizationService
MarketplaceService.ProcessReceipt = function(info)
    local profile = DataService:Get(info.PlayerId)
    if not profile then
        return Enum.ProductPurchaseDecision.NotProcessedYet  -- retry later
    end

    -- IDEMPOTENCY: receipt may be delivered more than once
    if profile.monetization.purchaseHistory[info.PurchaseId] then
        return Enum.ProductPurchaseDecision.PurchaseGranted   -- already granted
    end

    local ok = Products.grant(profile, info.ProductId)        -- mutate balances
    if not ok then
        return Enum.ProductPurchaseDecision.NotProcessedYet
    end

    profile.monetization.purchaseHistory[info.PurchaseId] = true
    profile:Save()                                            -- persist BEFORE granting confirmed
    return Enum.ProductPurchaseDecision.PurchaseGranted
end
```

- **Game Passes** are checked with `MarketplaceService:UserOwnsGamePassAsync` on join + on `PromptGamePassPurchaseFinished`; effects are flags in `profile.monetization.ownedPasses`.
- **Premium Payouts:** engagement-based payout for Roblox Premium members; surface a subtle "Premium" badge but **grant no gameplay power** beyond what the design already gives.
- **UGC:** limited-quantity **squishy plush accessories** (avatar hats/holdables) sold as UGC — purely cosmetic, on-theme.

### Compliance

Conform to **Roblox Community Standards & Monetization policies**: no gambling framing of capsules (show odds), no misleading "free Robux", correct **experience age guidelines / content maturity** rating, and Gems described as in-experience currency. Capsule odds disclosed in-UI.

---

## 15.10 · Anti-Exploit / Security

> **Never trust the client.** The client sends *intent*; the server owns *truth*.

| Threat | Mitigation |
|---|---|
| Forged currency | Client never sends balances; `EconomyService` is sole mutator |
| Upgrade without funds | Server recomputes `cost(n)=base×1.12^n`, compares to server-held balance |
| Remote spam | **Rate-limit** per remote per player (token bucket in `AntiExploitService`) |
| Impossible earnings | **Delta sanity check:** `coinsThisTick` ≤ `maxPlausible(stage, line, buffs)`; reject + flag outliers |
| Offline speedhack | `elapsed` from `os.time()` only; clamp to cap; reject negative/absurd |
| Duplication | Single ProfileService session lock; grants happen exactly once (receipt + invite anti-dupe sets) |
| Replay of purchases | `ProcessReceipt` keyed on `PurchaseId` (idempotent, see §15.9) |
| `DoTheSquish` farming | Per-tap rate-limit + tiny capped reward; server validates cadence |
| Remote arg tampering | `--!strict` typed remotes + explicit `assert` on every payload field |

**Flagging:** repeated invalid deltas/rate violations increment a server-side suspicion score → soft action (ignore inputs) then report; we **never** hard-ban on a single anomaly (false-positive safe).

---

## 15.11 · Social & Virality (Roblox-native)

| Feature | Implementation |
|---|---|
| **Group-join reward** | Check `Player:IsInGroup(groupId)` → one-time Gem/capsule grant |
| **Like / shoutout board** | In-experience leaderboard of top "viral" factories (by Followers); like button gives social juice, not power |
| **Badges** | **BadgeService** — first Rebrand, Squishypedia milestones, Stage unlocks, first viral Trend hit |
| **Server-invite reward** | **SocialService** `PromptInviteRequested` / `InvitePrompt` → reward inviter when a new friend joins (anti-dupe set per invited user) |
| **Share place** | Surface the share-place link / `ShareDialog`; reward first successful join from a share |
| **Trend Radar sync** | `MessagingService` broadcasts the active live Trend so all servers share the same `trendMult` window |

All social rewards respect the canon: they grant **Gems, capsules, cosmetics, or Followers via gameplay** — never SK, never direct power.

---

## 15.12 · Performance Budgets & Ops

### Targets (mid-tier mobile-Roblox device)

| Metric | Budget |
|---|---|
| Frame rate | **60 fps** target, 30 fps floor on low-end |
| Visible parts/instances | ≤ ~8,000 rendered (StreamingEnabled keeps total bounded) |
| Active animating NPCs | ≤ 12 on screen |
| Belt squishies (pooled) | ≤ ~60 visible per line |
| Server scripts | Lean: one Knit boot, services as ModuleScripts (avoid many `Script` instances) |
| Server memory / player | Profile kept compact; BigNum tuples, no giant arrays |
| Remote traffic | State sync batched ≤ ~10 Hz; no per-Coin replication |
| DataStore calls | Within Roblox budget — rely on ProfileService throttling; no manual hot-loops |

### Update / publish cadence

| Cadence | What |
|---|---|
| Continuous (Git) | Feature branches → PR → merge; Rojo sync in Studio for QA |
| Weekly | Balancing tweaks via Config (DataStore-backed), live Trend rotation |
| Bi-weekly | Squish Pass seasons, new Squishypedia entries, UGC drops |
| Per release | Migration ladder bump if schema changes; smoke-test save load/migrate in TestEZ/Lune CI |

**Live config without republish:** Trend definitions, balancing constants, and event toggles live in a **DataStore-backed config** read on server start + `MessagingService` hot-reload — so most live-ops ship without a full place publish. New *meshes/animations* still require a place update.

---

## 15.13 · Summary

The Roblox edition is **server-authoritative, ProfileService-backed, BigNum-safe**, rendered with MeshParts + `SurfaceAppearance` under Future lighting for the pastel kawaii look, and locked to a ~30° isometric camera. Kawaii-animal employees walk the floor on lightweight rigs. Monetization is **ethical** (Gems = time + cosmetics; Followers/SK unpurchasable; no third-party ads), routed through `MarketplaceService` with idempotent `ProcessReceipt`. Anti-exploit is enforced everywhere via delta sanity checks, rate limits, and session locks. Virality leans on Badges, SocialService invites, and `MessagingService`-synced live Trends. Design is shared with the Mobile edition (`16-mobile-implementation.md`); **code is not.**

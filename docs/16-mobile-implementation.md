# 16 · Mobile Implementation

> Build guide for the **Mobile edition** (iOS / Android) of **Squishy.co** — a cozy 3D isometric idle tycoon about building a viral squishy-toy company. This is the **premium-fidelity edition**: custom toon-soft shaders, blendshape squish, full live-ops, and ethical IAP + opt-in rewarded ads.
>
> **Sibling edition:** see `15-roblox-implementation.md`. The two editions **share design canon but not code**.

---

## 16.1 · Edition Positioning

Mobile is where Squishy.co looks and feels its best: *everything soft and squeezable*, 60fps on mid-tier devices, satisfying squash-&-stretch + ASMR. We own the full rendering and audio pipeline, so visuals exceed the Roblox edition.

| Area | Roblox | Mobile (this doc) |
|---|---|---|
| Renderer | MeshPart + `SurfaceAppearance` | **Unity URP** + custom toon-soft shaders |
| Squish | Bone jiggle + scale tween | **Blendshapes + spring physics** |
| Economy authority | Fully server-side | **Deterministic local sim + server validation for IAP/timestamps** |
| Monetization | MarketplaceService | **StoreKit / Google Play Billing + opt-in rewarded ads** |
| Live-ops | DataStore config + MessagingService | **Remote config / CDN, A/B testing** |
| Distribution | Roblox platform | **App Store / Google Play (ASO matters)** |

**Shared canon (do not contradict):** Coins 💰 (earned only), Squish Gems 💎 (**only real-money currency**), Followers 📈 (never purchasable), Squish Knowledge 🧠 / SK (prestige, never purchasable), Trend Tokens 🔥, Mystery Capsules 🥚. Production is a **conveyor LINE of 6 machines**: Foam Mixer → Shape Press → Paint Station → Scent Machine → Packaging Machine → Shipping Dock. **Monetization is ethical: Gems buy time & cosmetics, never power; Followers/SK unpurchasable.**

---

## 16.2 · Engine Recommendation — Unity (URP)

**Recommendation: Unity 2022 LTS+ with the Universal Render Pipeline (URP).**

| Criterion | Unity (URP) ✅ | Godot 4 | Cocos Creator |
|---|---|---|---|
| Stylized 3D toon/soft shaders | Shader Graph + URP, mature | Good (GDShader), smaller ecosystem | 3D weaker, 2D-first |
| Idle/live-ops tooling | Huge: Remote Config, A/B, Analytics, Addressables | DIY backend | DIY |
| **Ad/IAP SDK ecosystem** | **Best-in-class** (AppLovin MAX, AdMob, Unity IAP, StoreKit/Play wrappers) | Limited official SDKs | Limited |
| Mobile perf tooling | SRP Batcher, GPU instancing, Profiler, Frame Debugger | Improving | OK |
| Talent availability | Very high | Growing | Niche |
| Cost | Per-seat/runtime tiers | **Free / MIT** | Free tiers |

**Why not the alternatives:**
- **Godot 4** — a *viable lower-cost alternative* (MIT license, capable 3D, no runtime fee). Trade-off: thinner first-party ads/IAP/live-ops SDKs, so more backend and SDK glue. Keep it as the fallback if licensing cost is decisive.
- **Cocos** — strong for 2D/casual but a weaker fit for stylized **3D** isometric with custom soft shading.

URP wins on the **3D + idle + live-ops + ad/IAP** intersection, which is exactly Squishy.co.

---

## 16.3 · Architecture — Deterministic Sim Core, Decoupled from Rendering

The economy is a **deterministic simulation core** with **zero rendering or engine dependencies**, so the *same code* runs:
1. in the live client (drives the visible factory),
2. **headless** for offline catch-up, and
3. **server-side** to validate IAP integrity and detect tampering.

```
┌──────────────────────────────────────────────────────────────┐
│                     PURE C# SIMULATION CORE                    │
│            (no UnityEngine refs → testable, headless)          │
│                                                                │
│   SimState ──▶ EconomySim ──▶ FactorySim ──▶ EmployeeSim       │
│      │            │              │                             │
│      │            ▼              ▼                             │
│      │        Formulas.cs    BottleneckCalc                    │
│      │        (canon)        (min throughput)                  │
│      ▼                                                         │
│   BigNum (BreakInfinity)   TrendSim   PrestigeSim              │
└───────────────┬───────────────────────────────────┬──────────┘
                │ Tick(dt) → state delta             │ same core
                ▼                                     ▼
┌───────────────────────────┐        ┌───────────────────────────┐
│   UNITY PRESENTATION LAYER │        │  HEADLESS / SERVER RUNNER  │
│  (URP render, UI, audio,   │        │  offline catch-up +        │
│   "The Squish", VFX)       │        │  IAP/timestamp validation  │
│  reads SimState, never     │        │                            │
│  mutates currency directly │        │                            │
└───────────────────────────┘        └───────────────────────────┘
```

### Big-number library

Idle values exceed `2^53 ≈ 9.0e15` (where `double`/`long` lose precision). Use **BreakInfinity.cs** (`BigDouble`, mantissa+exponent) — the de-facto idle-game standard — for Coins, Followers, and all products. Small bounded values (Gems, SK, slot counts) stay `int`/`long`.

```csharp
// Formulas.cs — single source of canon truth (mirrors design doc 08)
upgradeCost(n)  = baseCost * Pow(1.12, n);
throughput(lvl) = baseRate * Pow(1.10, lvl) * empBonus;
lineRate        = Min(throughputOf each of the 6 machines);   // bottleneck
qualityMult     = 1.0 + (quality / 100) * 1.5;                // 0..100 → 1.0..2.5
followerMult    = 1 + Sqrt(Followers / 50000);
trendMult       ∈ [3, 10];
coins           = squishyValue * qty * trendMult * followerMult * qualityMult;
globalMult      = 1 + 0.02 * SK_spent;
SK_gain         = Floor(12 * Pow(LifetimeCoins / 1e9, 0.5));
offline         = 0.50 * rate, capped 2h → 8h → 24h;
```

### Data-driven content

All content is **config, not code** — authored as **ScriptableObjects** locally and overridable via **Remote Config** so new squishies, employees, trends, and balance constants ship **without an app update**.

| Content | Asset | Remote-overridable |
|---|---|---|
| Squishies (100+ Squishypedia) | `SquishyDef` SO | ✅ add/retune live |
| Employees (6 species, 5 traits) | `EmployeeDef` SO | ✅ |
| Stages (Garage→Global Distribution Network) | `StageDef` SO | ✅ thresholds |
| Trends (Trend Radar) | `TrendDef` SO | ✅ rotate live |
| Balance constants | `BalanceConfig` SO | ✅ tune live |
| Capsule odds | `CapsuleTable` SO | ✅ (disclosed) |

> **Determinism rule:** the sim takes `dt` and a seeded RNG; given the same start state + same `dt` + same seed, client/headless/server produce identical results. No `Time.deltaTime` inside the core — the presentation layer feeds it.

---

## 16.4 · Offline Simulation & Anti-Clock-Cheat

On resume:

```
1. elapsed = serverNow() - lastSeenServerTimestamp     // server-trusted, NOT device clock
   (fallback: if offline, use device time but RECONCILE on next server contact)
2. capped  = clamp(elapsed, 0, offlineCapSeconds)      // 2h → 8h → 24h per unlocks
3. earnings = headlessSim.RunFor(capped, rate * 0.50)  // 50% rate, canon
4. show Welcome-Back screen: time away, coins earned, capsules, "Collect"
```

**Device-clock manipulation defense:**

| Trick | Defense |
|---|---|
| Jump clock forward | Cap by **server timestamp** delta; persist `lastSeenServerTimestamp` from last authenticated ping |
| Offline forever to dodge cap | Cap is the cap (24h max); excess time yields nothing |
| Roll clock back | `elapsed < 0` → treat as 0; never refund/duplicate |
| Pure offline (airplane) | Use monotonic + device time, but **clamp & reconcile** with server on reconnect; server can claw back impossible gains before they're spent |

The Welcome-Back screen is also a re-engagement moment (offer a rewarded-ad "double your offline coins" — opt-in only).

---

## 16.5 · Save System

```
┌──────────────────────────────────────────────────────────┐
│ LOCAL SAVE (authoritative for play, fast)                 │
│  • Serialized SimState (JSON/MessagePack)                 │
│  • AES-encrypted + obfuscated keys                        │
│  • CRC/HMAC checksum → tamper detection                   │
│  • Atomic write (temp file → rename) to avoid corruption  │
└───────────────┬──────────────────────────────────────────┘
                │  sync on app focus/background + interval
                ▼
┌──────────────────────────────────────────────────────────┐
│ CLOUD SAVE (optional, account-linked)                     │
│  • Triggered by account link (Apple / Google / guest→link)│
│  • Stores save blob + serverTimestamp + schemaVersion     │
│  • CONFLICT RESOLUTION: prefer higher (LifetimeCoins,     │
│    prestige count, serverTimestamp); on tie → newest;     │
│    on ambiguity → let player pick "This device / Cloud"   │
└──────────────────────────────────────────────────────────┘
```

### Save schema (mirrors the Roblox profile shape — shared design)

```
Save {
  schemaVersion: 7,
  serverTimestamp, lastSeenServerTimestamp,
  currencies { coins:BigDouble, gems:long, followers:BigDouble,
               sk:long, skSpent:long, trendTokens:long, capsules:long },
  factory {
    stage: 1..7,
    line { foamMixer, shapePress, paintStation,
           scentMachine, packagingMachine, shippingDock }  // {level, qualityInvest}
    quality: 0..100,
    extraLineSlots: int,
  },
  employees { [uuid]: {species, trait, station, level} },   // 6 species, 5 traits
  prestige  { rebrands, skillTree {node:rank} },            // Squish Lab
  collection{ discovered[squishyId] },                      // Squishypedia
  monetization { ownedEntitlements[], vipSquishClub, squishPassTier,
                 validatedReceipts[] },                     // idempotency
  social    { likesGiven, badges[] },
  meta      { offlineCapHours, settings{reducedMotion, colorblind, asmr, music} },
  integrity { hmac }                                        // anti-tamper
}
```

- **Migration/versioning:** linear, forward-only, idempotent migration ladder keyed on `schemaVersion` (e.g., `[7]`: convert plain `coins` → `BigDouble`). Identical ladder concept to the Roblox edition for design parity.

---

## 16.6 · Rendering & Performance (URP, Pastel Soft Look)

### Look

| Element | Technique |
|---|---|
| Squishy surfaces | **Custom toon-soft URP shader** (Shader Graph): wide soft ramp, fake subsurface tint, rim light → reads as squeezable |
| Squish deform | **Blendshapes** for hero squishies + **spring physics** for procedural jiggle; cheap items use shader vertex squash-&-stretch |
| Camera | Locked **~30° isometric**, narrow-FOV/near-ortho; no free rotation; clamped pan/zoom |
| Post (Volume) | **Soft shadows**, gentle **Bloom**, mild **AO**, subtle **DoF** far-blur; ColorGrading lifted blacks + pastel saturation |
| Belt | **GPU instancing / SRP Batcher** for the stream of identical squishies |

### Budgets (mid-tier: ~iPhone XR / mid Android like Galaxy A5x)

| Metric | Budget |
|---|---|
| Frame rate | **60 fps target**, never below 30 |
| Draw calls / frame | ≤ ~120 (SRP Batcher + instancing + atlasing) |
| Triangles / frame | ≤ ~300k |
| Textures | **Atlased**; ASTC compression; mip-mapped |
| Real-time lights | 1 key directional + baked/ambient; rest faked in shader |
| Memory (runtime) | ≤ ~600 MB on mid Android |
| Shadow casters | Bound + cascaded only near camera |

### Quality tiers & thermals

| Tier | Devices | Settings |
|---|---|---|
| **High** | recent flagships | full post, 60fps, dynamic shadows |
| **Mid** | iPhone XR / mid Android | reduced shadow res, lighter DoF, 60fps |
| **Low** | older/budget | post mostly off, baked shadows, 30fps cap |

- **Thermal/battery:** detect sustained high temp → step down a tier and/or cap to 30fps; cap background CPU (idle accrual is math, not rendering); pause rendering when backgrounded (sim continues as offline catch-up).

---

## 16.7 · Squishy Animation & "The Squish"

| Need | Solution |
|---|---|
| Idle jiggle on every squishy | Lightweight **spring-damper** on scale/blendshape weight; staggered phases so the floor feels alive |
| Production squash on press/pack | Blendshape pose blend keyed to machine cycle |
| **"The Squish"** tap-to-deform minigame | **Spring physics** deformation under finger; ASMR squish SFX layered by press depth; satisfying overshoot/settle; reward is small & capped (juice, not power) |
| Coin/capsule pops | Scale-pop + ease-out-back tween, pooled |

All deformation is GPU-friendly (blendshapes/shader), springs run on a fixed step decoupled from frame rate for consistent feel.

---

## 16.8 · Monetization SDKs (Ethical)

> **Hard rules:** Gems buy **time & cosmetics, never power**. No gameplay squishy paywalled. **Followers & SK unpurchasable.** Ads are **opt-in rewarded only** — no interstitials, no forced ads, none to minors.

### IAP

| Platform | SDK |
|---|---|
| iOS | **StoreKit 2** (via Unity IAP or direct) |
| Android | **Google Play Billing v6+** (via Unity IAP) |

| Product | Type | Grants |
|---|---|---|
| Gem packs (S/M/L/XL) | Consumable | Squish Gems 💎 (the only real-money currency) |
| **Squish Club** | **Auto-renewing subscription** | Daily Gems, cosmetic flair, QoL (e.g., auto-collect), exclusive emotes |
| **Squish Pass** | Non-consumable (seasonal) / consumable tier-ups | Premium battle-pass cosmetic + Gem track |
| Time-Skip (1h/4h/8h) | Consumable | Credits offline-rate earnings for that span |
| Capsule Bundle | Consumable | Mystery Capsules 🥚 |

**Receipt validation is server-side** (see §16.10): client purchase → send receipt to backend → backend verifies with Apple/Google → backend grants entitlement → client reflects. Subscriptions tracked via server-to-server **App Store Server Notifications / Google RTDN** for renew/expire/refund.

### Ads (opt-in rewarded only)

- **Mediation: AppLovin MAX** (or AdMob) — **rewarded video only**.
- Placements: "double offline coins", "free Capsule (daily, capped)", "speed boost for X min". Always player-initiated; closing early grants nothing; **never** gates content.
- **No behavioral ads to minors** (see §16.11) — minors get no ads or only non-personalized/contextual per policy.

---

## 16.9 · Push Notifications

| Type | Channel | Examples |
|---|---|---|
| **Local** (scheduled on device) | iOS `UNUserNotificationCenter` / Android `NotificationManager` | "Offline cap is full — come collect! 💰", "Capsule ready to open 🥚", "Trend ending soon 🔥" |
| **Remote** | **FCM** (Android + iOS) / **APNs** | Live events, new Trend on the Trend Radar, Squish Pass season start |

- **Permission priming:** show a soft in-game prompt (after first session value, e.g., first offline collect) explaining the benefit *before* the OS dialog — improves opt-in, reduces hard denials.
- **Quiet hours:** suppress local/remote sends during a user-configurable window (default night hours by device locale); respect OS Focus/DND.
- **Frequency cap:** at most a small number of nudges/day; honor unsubscribe.

---

## 16.10 · Live-Ops & Backend

A **lightweight backend** is the **currency authority for IAP integrity**, plus leaderboards, cloud save, remote config, and UGC moderation. The bulk of the game is offline-capable; the backend is the trust + delivery layer.

```
Client ──┬─▶ /config           (Remote Config: trends, events, balance, new squishies)
         ├─▶ /save/sync         (cloud save upload/download + conflict meta)
         ├─▶ /iap/validate      (StoreKit/Play receipt → verify → entitlement)
         ├─▶ /time              (authoritative server timestamp; anti-clock-cheat)
         ├─▶ /leaderboard       (Followers / viral score; read + submit, server-checked)
         ├─▶ /event             (live event state, A/B bucket assignment)
         └─▶ /ugc/submit + /ugc/report  (Squishygram media → moderation queue)

Server-to-server:
   Apple App Store Server Notifications ──▶ /webhooks/apple   (subs lifecycle)
   Google Real-Time Developer Notifications ─▶ /webhooks/google
```

| Capability | Detail |
|---|---|
| **Remote config / CDN** | Trends, events, balance constants, **new Squishypedia entries** ship **without an app update** (content as data, §16.3). New *art assets* delivered via **Addressables** over CDN. |
| **A/B testing** | Server assigns buckets; e.g., starting-gem grant, Welcome-Back offer, tutorial pacing; read in client via config. |
| **Leaderboards** | Followers-based "most viral" boards; submissions server-validated against plausible bounds. |
| **Cloud save** | Account-linked blob + conflict resolution (§16.5). |
| **UGC moderation** | **Squishygram** photos go to a moderation queue (automated image classification + report-driven human review) before public surfacing. |
| **IAP integrity** | All grants flow through server validation; reject replays via `validatedReceipts` idempotency set. |

---

## 16.11 · Analytics

Track the economy-doc telemetry set to steer balance and live-ops.

| Event | Why |
|---|---|
| `coins_per_sec` by **stage** | Detect pacing cliffs across the 7 stages |
| `time_to_first_prestige` | Core loop health; first "Rebrand & Go Viral" |
| **Bottleneck distribution** | Which of the 6 machines is the limiter (Foam Mixer…Shipping Dock) |
| `trend_participation` | % engaging with the active Trend Radar trend |
| `offline_claim_rate` | % who return and collect (notification/retention signal) |
| `gem_source` / `gem_sink` | Where Gems come from (IAP, rewarded ad, Squish Club) and go (time-skips, capsules, cosmetics) |
| `squishypedia_completion_%` | Collection engagement (100+ squishies) |
| `capsule_pulls` & rarity outcomes | Gacha health + odds verification |
| `ad_opt_in_rate`, `iap_conversion`, `arpdau` | Monetization (ethical: ad is opt-in) |

**Dashboards:** funnel (install → tutorial → first collect → first upgrade → first prestige → first purchase) and **retention** (D1/D7/D30) sliced by quality tier, stage, and A/B bucket. Pipe to a privacy-respecting analytics backend (e.g., self-hosted or vendor with consent gating).

---

## 16.12 · Compliance & Safety

> Audience is **cozy/kawaii → assume minors present.** Compliance is non-negotiable.

| Requirement | Implementation |
|---|---|
| **ATT (iOS)** | `AppTrackingTransparency` prompt; **no IDFA tracking** unless granted; default to non-personalized |
| **GDPR / CCPA** | Consent flow at first run (analytics + ads opt-in); data export & deletion endpoints; clear privacy policy |
| **COPPA / kids-safe** | **Age gate** (neutral DOB/age-screen). Under-age users: **no behavioral/personalized ads** (contextual only or none), no data sharing for ads, restricted social/UGC features |
| **Data minimization** | Collect only what's needed; pseudonymous IDs; short retention; no precise location |
| **Capsule odds** | **Disclosed in-UI** (no gambling framing) — required by stores and ethical canon |
| **Store age ratings** | Apple 4+ / Google "Everyone" target; questionnaires answered truthfully |

---

## 16.13 · Store Optimization (ASO)

| Field | Direction |
|---|---|
| **Title** | `Squishy.co: Idle Squishy Tycoon` |
| **Subtitle / short desc** | "Build a viral squishy-toy empire — cozy, soft & satisfying." |
| **Keyword themes** | idle tycoon, squishy, ASMR, cozy, factory, kawaii, satisfying, idle clicker, collection, cute |
| **Icon** | One hero squishy mid-squish on pastel — instantly conveys "soft & squeezable" |
| **Screenshots** | Show the **satisfying 6-machine line** in motion, cute employee animals, a juicy "The Squish", Squishypedia grid, big-number progression |
| **Preview video** | 15–20s: the conveyor line + squash-&-stretch + ASMR vibe (captioned for muted autoplay) |
| **Localization priority** | EN → JP, KR, ZH-Hans/Hant, DE, FR, ES, PT-BR, RU (kawaii/idle perform strongly in EN, East Asia, and LATAM) |

---

## 16.14 · Build/CI, Accessibility & Closing

### Build / CI pipeline

```
Git push ─▶ CI (Unity Cloud Build / GameCI on self-hosted runners)
            ├─ run EDIT-MODE + PLAY-MODE tests (sim core is pure C# → fast, headless)
            ├─ build iOS (Xcode) + Android (AAB)
            ├─ inject signing, version bump, symbol upload
            └─ deploy: TestFlight (iOS) / Play Internal track (Android)
                       → staged rollout → production
```

- The **deterministic sim core** is unit-tested headlessly in CI (no engine) — fast verification of all canon formulas + a golden offline-catch-up regression test.

### Accessibility

| Feature | Detail |
|---|---|
| **Font scaling** | Respect OS Dynamic Type / font scale; layouts reflow |
| **Colorblind cues** | Never color-only: currencies/rarities carry **icon + shape + label** (💰💎📈🧠🔥🥚) |
| **Reduced motion** | Toggle damps screen shake, big squash overshoot, particle density (also a thermal lever) |
| **One-hand portrait** | Primary play in **portrait**; key actions reachable in the lower thumb-zone; large tap targets for "The Squish" |
| Audio | ASMR/music independently toggleable; full experience without sound (captions on video, visual feedback for squish) |

### Closing

The Mobile edition is the **premium-fidelity** Squishy.co: a **deterministic, BigDouble-safe sim core** decoupled from a **URP toon-soft renderer**, blendshape + spring squish, **server-validated** offline and IAP, full **live-ops** (remote config, A/B, leaderboards, cloud save, UGC moderation), **ethical** monetization (Gems = time + cosmetics; opt-in rewarded ads; Followers/SK unpurchasable), and **kids-safe compliance** (ATT, GDPR/CCPA, COPPA). It shares all design canon with the Roblox edition (`15-roblox-implementation.md`) — **design, not code.**

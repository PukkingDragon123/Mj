# 08 · Economy & Balancing

> All shapes here are canon (see `00-design-bible.md §7`). Tuning constants below are **starting values** for a live-ops balancing pass and are expressed so a designer can drop them into a spreadsheet.

---

## 1. Currency Economy Map

```
            EARN                          SPEND
 ┌──────────────────────┐      ┌────────────────────────────┐
 │ Coins 💰  ◄─ sales    │ ───► │ machines, employees, lines │
 │ Followers 📈 ◄─ sales │ ───► │ (multiplier; gates unlocks)│
 │ Trend Tokens 🔥 ◄─trend│ ───► │ Trend Shop (rotating)      │
 │ Gems 💎 ◄─ IAP/rewards │ ───► │ time-skips, capsules, cosmetics│
 │ Capsules 🥚 ◄─ login   │ ───► │ Capsule Machine            │
 │ Squish Knowledge 🧠 ◄─ prestige │ ► │ Squish Lab skill tree │
 └──────────────────────┘      └────────────────────────────┘
```

**Faucet/sink balance principle:** Coins inflate hard (that's the point of idle) so sinks must scale with them — machine costs use geometric growth so the player is *always* one or two upgrades from "affordable." Gems are scarce and never gate progression, only accelerate it.

---

## 2. Production Math (the heart of the game)

### 2.1 Line throughput
Each station *s* has level `L_s` and throughput:
```
throughput(s) = baseRate_s × 1.10^(L_s) × employeeSpeedBonus_s
```
The **line rate** (squishies finished per second) is the bottleneck:
```
lineRate = min over s of throughput(s)
```
> Design intent: a player who over-levels the Foam Mixer but neglects the Shipping Dock sees no gain → they must read the **bottleneck highlight** (the slowest station glows) and balance. This is the core "factory management" decision every session.

### 2.2 Quality
```
quality = clamp( 30 + paintLevelBonus + scentLevelBonus + creativeEmployeeBonus , 0, 100 )
qualityMult = 1.0 + 1.5 × (quality / 100)          // 1.0 – 2.5×
```

### 2.3 Revenue per second
```
coins/sec     = lineRate × squishyValue × trendMult × followerMult × qualityMult
followers/sec  = lineRate × followerYield(rarity) × qualityMult × (trend ? 1.5 : 1)
```

### 2.4 Base squishy value bands (Common reference = 1)
| Rarity | baseValue band (coins) | followerYield (per unit) |
|---|---|---|
| Common | 1 – 5 | 0.02 |
| Uncommon | 8 – 30 | 0.06 |
| Rare | 40 – 150 | 0.18 |
| Epic | 220 – 900 | 0.6 |
| Legendary | 1,400 – 6,000 | 2.2 |
| Mythic | 12,000 – 60,000 | 9.0 |

(Per-squishy exact values live in `05-squishy-collection.md`; they sit inside these bands and follow the rarity multipliers in the bible.)

---

## 3. Cost Curves

### 3.1 Machine / station upgrades
```
cost(n) = baseCost_s × 1.12^n
```
| Station | baseCost (Coins) | Notes |
|---|---|---|
| Foam Mixer | 15 | cheapest, fast early ramp |
| Shape Press | 22 | |
| Paint Station | 35 | also raises quality |
| Scent Machine | 50 | also raises quality |
| Packaging Machine | 70 | |
| Shipping Dock | 100 | gates realized revenue |

> `1.12` keeps the "next upgrade" within ~1–2 idle minutes of reach for most of a run — the classic idle dopamine cadence. The Otter Engineer / *Efficient* trait reduces the effective exponent (e.g. ×0.97 multiplier on cost), which feels great.

### 3.2 New line unlock
```
lineCost(k) = 2,500 × 8^(k-1)        // line 2 = 20k, line 3 = 160k, line 4 = 1.28M ...
```
Gated additionally by **Stage** (you can't buy line 4 in the Garage).

### 3.3 Employee hire / level
```
hireCost(species, tier) = speciesBase × 1.9^(roster_of_species)
levelCost(emp, lvl)     = empBase × 1.15^lvl
```
Hiring a *second* hamster is cheap; a *fifth* otter is expensive → encourages a diverse roster.

### 3.4 Squishy blueprint unlock
Blueprints are unlocked by **Followers thresholds + Coins**, by **Trend Shop**, by **Capsules**, or by **Squish Lab nodes**:
```
blueprintCost(rarity) = baseValue(rarity) × 200      // Coins, when Coin-purchasable
followerGate(rarity)  = {Common:0, Uncommon:1k, Rare:25k, Epic:400k, Legendary:5M, Mythic: via Lab/Capsule only}
```

---

## 4. Followers (the multiplier meta)

```
followerMult = 1 + sqrt(Followers / 50,000)
```
| Followers | followerMult |
|---|---|
| 0 | 1.00× |
| 50,000 | 2.00× |
| 200,000 | 3.00× |
| 450,000 | 4.00× |
| 1,250,000 | 6.00× |
| 5,000,000 | 11.0× |

Square-root shape = early followers feel impactful, but it never trivializes the game. Followers also **gate blueprint unlocks** (table above) and **trend eligibility tiers** (bigger trends need more reach).

---

## 5. Trends (burst economy)

```
trendMult = 3 + 7 × hype(t)            // hype(t) ∈ [0,1] over the trend's life
```
- **Rise** (0→1) over first ~20% of trend window, **Peak** (=1) for ~40%, **Decay** (1→0) for final ~40%.
- Producing the trending squishy during **peak** = **×10 coins** and **×1.5 followers** and earns **Trend Tokens 🔥**:
```
trendTokens/sec = lineRate(trendingLine) × 0.1 × hype(t)
```
- **Trend Tokens** spend in the **Trend Shop** (rotating): exclusive limited squishies, employee outfits, capsule bundles, gem trickle. Tokens **expire 7 days after the trend ends** (gentle urgency, not punishing).
- The *Trend Hunter* trait / Fox Marketer reveals the **next** trend 12–24h early → prepared players pre-build the line.

> See `07-viral-trend-system.md` for the full trend roster and scheduling.

---

## 6. Idle / Offline Economy

```
offlineRate = 0.50 × activeLineRate           // 50% baseline
offlineCap  = 2h  → 8h (Lab) → 24h (Lab+IAP)
```
- On return, the **Welcome-Back** screen shows total earnings + a **tappable pile of squishies** to "collect" (juice; pile size scales with earnings, capped visually).
- **Rewarded ad / Gem** option: *"Double your offline earnings"* and *"+4h offline this session."*
- Offline still **advances trends** but produces trend bonuses only if your active line was set to the trending squishy when you left → rewards planning before logging off.

---

## 7. Prestige Economy ("Rebrand & Go Viral")

```
SK_gain = floor( 12 × (LifetimeCoinsThisRun / 1e9)^0.5 )
```
| Lifetime Coins this run | SK gained |
|---|---|
| 1 × 10⁹ | 12 |
| 1 × 10¹⁰ | 38 |
| 1 × 10¹¹ | 120 |
| 1 × 10¹² | 379 |
| 1 × 10¹³ | 1,200 |

- **Reset:** Coins, machine levels, line layout, spendable Followers count.
- **Persist:** Squishypedia (all unlocks), Squish Lab nodes, cosmetics, achievements, lifetime stats.
- **Global multiplier from spent SK:** `globalMult = 1 + 0.02 × totalSK_spent` (stacks with Lab nodes).
- First prestige is tuned to be reachable in **~45–90 min** of active play (or ~1 day idle) to teach the loop early. See `09-prestige-system.md`.

---

## 8. Worked Example (sanity check, early game)

A Stage-2 player, single line producing **Donut Squishy** (baseValue 2):
- lineRate = 4/sec, quality 50 → qualityMult 1.75, followers 50k → followerMult 2.0, off-trend → trendMult 1.

```
coins/sec = 4 × 2 × 1 × 2.0 × 1.75 = 28 coins/sec  (≈1,680/min)
```
Next Shipping Dock upgrade (say level 40): `100 × 1.12^40 ≈ 9,300 coins` → affordable in ~5.5 min of idle, ~2 min if they tap-boost. **Cadence check: ✅** (upgrade always feels "soon").

Now **Donut Craze** trend hits peak (trendMult 10):
```
coins/sec = 4 × 2 × 10 × 2.0 × 1.75 = 280 coins/sec
```
10× spike → the player *feels* the trend and rushes to maximize the donut line. **Trend payoff: ✅**

---

## 9. Economy Balancing Levers (for live ops)

| Lever | Pull to… | Risk |
|---|---|---|
| Cost exponent (1.12) | speed up / slow down session pace | too low → runaway; too high → grind |
| Offline rate (50%) & cap | reward absence more/less | too generous → no active play |
| `trendMult` ceiling (10) | make trends more/less swingy | too high → off-trend feels bad |
| `SK_gain` constant (12) | tune prestige frequency | too high → prestige spam |
| followerMult divisor (50k) | pace the meta multiplier | too small → early game trivialized |
| Capsule odds | collection pace | too generous → no chase |

**Telemetry to log per session:** coins/sec by stage, time-to-first-prestige, bottleneck station distribution, trend participation rate, offline-claim %, gem source/sink split, Squishypedia completion %.

---

## 10. Anti-Inflation & Fairness Rules

1. **Coins are never sold for money** — only multiplied by earned boosts. No "buy 10M coins" SKU.
2. **Followers & SK are unpurchasable** — protects leaderboards and prestige integrity.
3. **No stat squishy is paywalled** — every gameplay-affecting squishy is earnable free; Gems buy *time* and *cosmetics*, not power.
4. **Soft pity on capsules** — guaranteed Epic+ within N pulls (see `12-monetization.md`).
5. **Generous offline** keeps lapsed players returning to a reward, not a punishment.

# 09 · Prestige System — "Rebrand & Go Viral"

## Fantasy

Your tiny brand got *so big* that the smart move is to **sell the hype, rebrand, and start fresh** — but you keep everything you *learned*. Prestige in Squishy.co is framed as a triumphant glow-up, not a loss: a confetti-cannon "you went viral!" moment, a montage of your biggest squishies, and a pile of shiny **Squish Knowledge 🧠** to spend.

---

## When & Why to Prestige

The **Rebrand** button appears once the player can earn **≥ 12 SK** (i.e. ~1×10⁹ lifetime coins this run). A glowing tooltip shows the projected SK and the resulting permanent multiplier, so the decision is transparent.

```
SK_gain = floor( 12 × (LifetimeCoinsThisRun / 1e9)^0.5 )     // canon
globalMult = 1 + 0.02 × totalSK_spent                        // permanent
```

| Run lifetime coins | SK earned | Feels like |
|---|---|---|
| 1e9 | 12 | first prestige, ~45–90 min in |
| 1e10 | 38 | "I doubled my output" |
| 1e11 | 120 | comfortable mid-game cadence |
| 1e12 | 379 | optimized run |
| 1e13 | 1,200 | late-game whale-of-time run |

**What resets:** Coins, machine/station levels, line layout, spendable Followers, current trend buffs.
**What persists (forever):** Squishypedia, Squish Lab nodes, cosmetics, achievements, lifetime stats, friends, Squish Club perks.

> The first prestige is deliberately fast and over-rewarded (a juicy 12+ SK and an obvious +24% start) so **60%+ of D7 players experience it** and learn that resetting = getting stronger.

---

## The Squish Lab (Skill Tree)

SK is spent in the **Squish Lab**, a cozy pastel tech-tree screen (a frog scientist mascot, bubbling beakers). Five branches, each themed to a pillar. Nodes have tiers with rising SK cost: `nodeCost(tier) = base × 2.2^tier`.

```
                         ┌──────────────┐
                         │  SQUISH LAB  │
                         └──────┬───────┘
        ┌───────────┬───────────┼───────────┬───────────┐
        ▼           ▼           ▼           ▼           ▼
   ⚙ FACTORY   📈 BRAND     🧪 DESIGN    🐾 STAFF    🚀 LAUNCH
   (output)    (followers)  (collection) (employees) (idle/start)
```

### ⚙ Factory branch (raw output)
| Node | Effect | Max tier |
|---|---|---|
| Faster Belts | +5% line rate / tier | 10 |
| Bottleneck Buster | bottleneck penalty softened (min → soft-min) | 3 |
| Bulk Mixing | Foam Mixer produces in batches | 5 |
| Overclock | +global output, +power cost (synergy w/ Efficient) | 5 |

### 📈 Brand branch (followers & trends)
| Node | Effect | Max tier |
|---|---|---|
| Algorithm Boost | +8% follower gain / tier | 10 |
| Trend Sense | trend pre-warning +12h / tier | 2 |
| Hype Train | trendMult ceiling +1 / tier (10→13) | 3 |
| Token Saver | Trend Tokens expire +7 days later | 3 |

### 🧪 Design branch (collection & quality)
| Node | Effect | Max tier |
|---|---|---|
| Master Painter | base quality +5 / tier | 8 |
| Lucky Molds | +rare squishy variant odds | 5 |
| Blueprint Vault | unlock 1 exclusive Mythic blueprint / tier | 6 |
| Squishypedia Synergy | +1% global mult per 10 squishies collected | 5 |

### 🐾 Staff branch (employees)
| Node | Effect | Max tier |
|---|---|---|
| Open Hiring | +1 employee slot / tier | 6 |
| Mentorship | employees start at higher level | 5 |
| Manager Aura+ | Panda buff radius & strength up | 4 |
| Executive Retainer | keep 1 employee through prestige | 3 |

### 🚀 Launch branch (idle & head-start)
| Node | Effect | Max tier |
|---|---|---|
| Warm Start | begin each run with N coins/levels | 8 |
| Long Nap | offline cap +2h / tier (to 24h) | 8 |
| Night Shift | offline rate 50%→up to 90% | 8 |
| Fast Forward | first 5 min of each run run at 3× | 3 |

---

## Meta-Prestige (long-tail, post-launch)

For dedicated players who max the Squish Lab, a **second-tier prestige** unlocks at month-3 content:

**"Franchise"** — convert deep progress into **Golden Squish Stars ⭐**, a meta-currency that buys:
- Permanent passive trends (a personal mini-trend always active),
- Exclusive *Mythic* employee skins (e.g. astronaut Capybara),
- A "+1 simultaneous trend" slot,
- Cosmetic factory themes that persist across all resets.

This gives whales-of-time a horizon without ever selling power for money.

---

## Prestige UX & Juice

1. Tap **Rebrand & Go Viral** → confirmation shows **before/after** (current SK total, +new, new globalMult).
2. **Going Viral montage:** quick 4-second highlight reel of the run's top 3 squishies with view-counter ticking into the millions, confetti, a triumphant chime.
3. **SK rains down** into the Squish Lab counter (tap to speed up).
4. Land in a fresh Garage — but now everything ramps **visibly faster**; the player *feels* the multiplier within 30 seconds.
5. **Smart suggestion:** the Lab highlights the single best-value node to buy first, lowering decision friction for new players while leaving optimization for experts.

---

## Why This Retains

- **Clear ceiling-then-reset** rhythm gives every session a destination.
- **Persistent collection** means prestige never feels like erasure.
- **The Lab is a second game** of optimization for the Optimizer archetype.
- **Meta-prestige** ensures there's always a "next mountain" for the most engaged 1%.

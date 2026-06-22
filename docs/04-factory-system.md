# 04 · Factory System

> The factory is the **beating, squishy heart** of Squishy.co — the thing players watch, balance, and fall in love with. Everything here stays consistent with `00-design-bible.md` (canon) and the math in `08-economy-and-balancing.md`. This doc covers the conveyor-line model, all six machines, the conveyor system, multi-line factories, automation tiers, decoration, the signature "satisfying factory animation," and an ASCII floor-plan for **every one of the 7 stages**.

---

## 1. Overview — The Conveyor Line

A Squishy.co factory is a **single visible conveyor line** of six machine types, always in the same order. Foam blanks are born at one end, get squashed, painted, scented, wrapped, and rolled out the door as adorable finished squishies — sold with a satisfying *ka-ching*.

```
  ╭───────╮   ╭───────╮   ╭───────╮   ╭───────╮   ╭───────╮   ╭───────╮
  │ FOAM  │──▸│ SHAPE │──▸│ PAINT │──▸│ SCENT │──▸│ PACK  │──▸│ SHIP  │──▸ 💰
  │ MIXER │   │ PRESS │   │STATION│   │MACHINE│   │MACHINE│   │ DOCK  │
  ╰───────╯   ╰───────╯   ╰───────╯   ╰───────╯   ╰───────╯   ╰───────╯
   (mass)      (shape)     (color)    (quality)    (pack)      (sell)
     L1          L1          L1          L1          L1          L1
   ▸▸ conveyor belt carries jiggly squishies left → right ▸▸
```

Each station has:

- a **Level** that raises its **throughput** (units/sec), and
- (Paint + Scent only) a contribution to **Quality**.

Throughput per station, and the line rate, are canon:

```
throughput(s) = baseRate_s × 1.10^Level_s × employeeSpeedBonus_s
lineRate      = min over all six stations of throughput(s)        ← the BOTTLENECK
```

### 1.1 The Bottleneck Mechanic (core decision)

A conveyor line is only as fast as its **slowest** station. Pour every coin into the Foam Mixer and your Shipping Dock still dribbles out squishies one at a time — wasted upgrades. So the central, every-session factory-management decision is: **find the bottleneck, feed the bottleneck.**

```
 BALANCED LINE (no waste)                  BOTTLENECKED LINE (Scent is choking)
 FOAM SHAPE PAINT SCENT PACK SHIP          FOAM  SHAPE PAINT  SCENT*  PACK  SHIP
  9.0  9.2   8.8  9.1  9.0  8.9             14.0  13.1  12.0  ✦5.0✦   11.8  12.5
   ▮    ▮     ▮    ▮    ▮    ▮               ▮▮    ▮▮    ▮▮     ▮      ▮▮    ▮▮
  lineRate ≈ 8.8 /sec  (all bars even)     lineRate = 5.0 /sec (capped by Scent!)
                                            belts UPSTREAM back up ↑ — see §3.4
```

In the bottlenecked example the **Scent Machine** (`✦5.0✦`) is the slowest station, so the whole line only finishes **5.0 squishies/sec** even though five other machines could do ~12+. Every coin spent on Foam/Shape/Paint right now is wasted; the only upgrade that increases output is the Scent Machine.

### 1.2 How the UI Signals the Slowest Station

The bottleneck is **never hidden** — Squishy.co teaches factory thinking through pure visual feedback, no spreadsheets required:

| Signal | Behavior |
|---|---|
| **Glow ring** | The slowest station pulses a soft Coral `#FF8FA3` glow ring (gentle ~0.8s sine pulse). |
| **"Upgrade me!" bubble** | A kawaii speech bubble with the machine's face hops above it: *"I'm the slow one!"* |
| **Belt back-up** | Conveyor segments *before* the bottleneck visibly fill with a jiggly queue of squishies (see §3.4). |
| **Bars in the dock UI** | Tapping a line opens six little throughput bars; the shortest bar is tinted Coral. |
| **Idle starvation** | Belts *after* the bottleneck run partly empty — a clear "this part is waiting" read. |

> **Design intent (canon `08 §2.1`):** a player who over-levels one machine sees *no* gain and reads the glow to rebalance. This is the factory-management loop, expressed entirely in cozy visuals.

---

## 2. The Six Machines (Deep Dive)

Each machine block lists: fiction, what it visibly does to the squishy on the belt, Level effect, Quality contribution, `baseCost` (Coins, canon), best employee synergy, and signature SFX/animation. Upgrade cost everywhere is canon: `cost(n) = baseCost × 1.12^n`.

### 2.1 🥣 Foam Mixer — *the birthplace*

> Whirring pastel vats whip air into soft foam and pour a warm blank squishy onto the belt. This is where every squishy's life begins.

```
   ┌─────────────┐
   │   ◯  ◯  ◯   │   three bubbling vats (pink / mint / butter)
   │  ╲ │  │ ╱   │   whisk arms spin → a dollop drops
   │   ╲│  │╱    │   ▼
   │    ▼▼▼      │   ( blob ) ──▸ wobbles onto belt
   └─────────────┘
```

| Field | Value |
|---|---|
| **Visible action** | Whisks spin, a foam dollop *plops* onto the belt and **jiggles to rest** as a featureless rounded blank. |
| **Level effect** | +Throughput only (`1.10^Level`). The cheapest, fastest-ramping station — first thing new players level. |
| **Quality** | None directly. |
| **baseCost** | **15** Coins |
| **Best employee** | 🐹 **Hamster Intern** (cheap speed all-rounder) — also a great 🦦 Otter Engineer pick for throughput + −upgrade cost. |
| **Signature SFX** | Soft *whirr-whirr* whisk loop + a wet **"floomp"** as the blank lands. |
| **Animation beat** | Vat tilts, dollop falls, blank does a **squash-on-landing** then a 1.1× overshoot bounce. |

### 2.2 🔨 Shape Press — *the squish moment*

> A big soft stamp descends and presses the blank into a shape — bread loaf, donut, animal, whatever blueprint is loaded. The single most *satisfying* squash in the game.

```
        ▼ STAMP ▼
   ┌─────────────┐        press DOWN → blank SQUASHES flat (0.6×)
   │  ████████   │        ▔▔▔▔▔▔▔▔
   │  ╳ shape ╳  │   ▶    ( ﹏ )  ← squish!  then POP back to shape ( ◠ )
   │  ████████   │        ▁▁▁▁▁▁▁▁
   └─────────────┘
```

| Field | Value |
|---|---|
| **Visible action** | Stamp slams down, blank **squashes to ~0.6× height** with an outward jiggle, stamp lifts, squishy **springs into its shape** with squash-and-stretch overshoot. |
| **Level effect** | +Throughput (`1.10^Level`). |
| **Quality** | None directly (defines *shape*, not *quality*). |
| **baseCost** | **22** Coins |
| **Best employee** | 🦦 **Otter Engineer** (throughput / −upgrade cost) or 🐹 Hamster for cheap speed. |
| **Signature SFX** | A meaty **"ka-THUNK"** stamp + a rubbery **"boing"** as it pops back. The hero ASMR sound of the line. |
| **Animation beat** | 3-frame anticipation (stamp rises), hard contact + screen-shake-lite (1px), big elastic recovery. |

### 2.3 🎨 Paint Station — *the color* (Quality)

> Airbrush nozzles mist the squishy in its signature pastels. Where a plain blob becomes *adorable*. One of the two Quality machines.

```
   ┌─────────────┐      spray jets hiss → color mist coats squishy
   │  ⟿  ⟿  ⟿   │      ( ◠ ) ──▸ ( ◕‿◕ )  now pink-and-mint!
   │  ⟿ ((( ⟿   │      ░░ pastel overspray particles ░░
   │  ⟿  ⟿  ⟿   │
   └─────────────┘
```

| Field | Value |
|---|---|
| **Visible action** | Nozzles **hiss and sweep**, a pastel color mist sweeps across the squishy, drips of overspray particle off the sides; the squishy emerges fully colored. |
| **Level effect** | +Throughput (`1.10^Level`) **and** raises `paintLevelBonus` toward Quality. |
| **Quality** | **Primary source.** Contributes `paintLevelBonus` in `quality = clamp(30 + paintLevelBonus + scentLevelBonus + creativeEmployeeBonus, 0, 100)` (canon `08 §2.2`). |
| **baseCost** | **35** Coins |
| **Best employee** | 🐸 **Frog Designer** (quality / Paint Station specialist). *Creative* trait stacks extra Quality and unlocks design variants. |
| **Signature SFX** | Aerosol **"psssht-psssht"** spray puffs, faint compressor hum. |
| **Animation beat** | Nozzle sweep L→R, color **wipes on** via a mask reveal, tiny paint-drip particles, a happy face appears (`◕‿◕`). |

### 2.4 🌸 Scent Machine — *the magic* (Quality)

> A perfume diffuser puffs strawberry, lavender, or cotton-candy scent into the squishy and leaves it with a faint **shimmer**. The second Quality machine — and the one that makes squishies feel *premium*.

```
   ┌─────────────┐      scent puff ☁ + sparkle shimmer ✦
   │   ☁ ☁ ☁    │      ( ◕‿◕ ) ──▸ ( ◕‿◕ )✦  +shimmer overlay
   │  ░ puff ░   │      ✦ floating sparkle particles ✦
   │   ☁ ☁ ☁    │
   └─────────────┘
```

| Field | Value |
|---|---|
| **Visible action** | A soft **scent cloud puffs** over the squishy; a subtle **shimmer/specular sparkle shader** turns on and floating sparkle particles drift up. |
| **Level effect** | +Throughput (`1.10^Level`) **and** raises `scentLevelBonus` toward Quality. |
| **Quality** | **Primary source** alongside Paint. Contributes `scentLevelBonus` to the canon quality clamp. Together Paint + Scent + *Creative* employees push `quality` 30→100 → `qualityMult` **1.0–2.5×**. |
| **baseCost** | **50** Coins |
| **Best employee** | 🐸 **Frog Designer** (Creative) for quality, or 🐼 Panda Manager nearby for a buff aura. |
| **Signature SFX** | A gentle **"poof / spritz"** puff + a tiny crystalline **"shimmer-ting"** chime when sparkle turns on. |
| **Animation beat** | Cloud expands and dissipates, shimmer shader fades in over ~0.3s, 4–6 sparkle particles rise and twinkle out. |

### 2.5 📦 Packaging Machine — *the bow on top*

> Folding arms wrap the squishy in pastel film or tuck it into a little branded box, then a tape arm seals it with a satisfying *rip*. Ready to ship.

```
   ┌─────────────┐      box folds up ▢ around squishy, tape seals
   │  ⌐▢¬  ⌐▢¬   │      ( ◕‿◕ )✦ ──▸ [▢ boxed ▢] ──▸ ▸ to dock
   │  └─┘  └─┘   │      ✂ tape rip! ✂
   └─────────────┘
```

| Field | Value |
|---|---|
| **Visible action** | Flaps **fold up** around the squishy (the squishy gives a little wiggle as it's tucked in), a tape arm sweeps across with a **rip**, a printed label *thwaps* on. |
| **Level effect** | +Throughput (`1.10^Level`). |
| **Quality** | None directly. |
| **baseCost** | **70** Coins |
| **Best employee** | 🦦 **Otter Engineer** (throughput) or 🐼 Panda Manager (automation / buff aura). |
| **Signature SFX** | Cardboard **"fwump"** fold + a crisp **"zzzip — riiip"** tape tear + label *thwap*. |
| **Animation beat** | Four flaps rotate in sequence, squishy squashes slightly as box closes, tape arm sweep, label snaps on, box does a settle-bounce. |

### 2.6 🚚 Shipping Dock — *the payoff* (Sale)

> Finished, boxed squishies roll into a cheery delivery truck. When it's full, the truck honks and drives off — **ka-ching!** — and coins rain down. The station that *realizes* all your work as money.

```
   ┌──────────────────┐    boxes load into truck → truck drives off → 💰💰💰
   │  [▢][▢][▢] ╔════╗ │    ▸ ▸ ▸ [▢▢▢] ╔════╗
   │            ║TRUCK║▸│            ╚══◯◯╝  vroom! → 💰 ka-ching
   │            ╚══◯◯╝ │    coin shower + Follower pings 📈
   └──────────────────┘
```

| Field | Value |
|---|---|
| **Visible action** | Boxes **load onto the truck** one by one; when full (or on auto-collect) the truck **honks, bounces, and drives off-screen**; a shower of coins and Follower pings bursts up. |
| **Level effect** | +Throughput (`1.10^Level`). **Gates realized revenue** — if it's the bottleneck, finished squishies pile up unsold. |
| **Quality** | None (but it *applies* `qualityMult` to the sale). |
| **baseCost** | **100** Coins (most expensive — it's the money tap). |
| **Best employee** | 🦊 **Fox Marketer** (+Followers / +Trend multiplier at Shipping) — the canonical Shipping pick. 🦫 Capybara Executive late-game for the global multiplier. |
| **Signature SFX** | Truck **"beep-beep" honk**, a rolling **"vroom,"** and the iconic **"ka-CHING!"** cash register + coin-clatter shower. |
| **Animation beat** | Boxes hop into truck, truck squash-bounces on departure, big coin-fountain particle burst, floating `+coins` and `+followers` numbers rise and fade. |

### 2.7 The Sale Formula (where it all cashes out)

The Shipping Dock executes the canon sale (`00 §6`, `08 §2.3`):

```
coins = squishyValue × qty × trendMult × followerMult × qualityMult
```

So the line's *speed* (bottleneck `lineRate`) sets **qty/sec**, while Paint + Scent set **qualityMult (1.0–2.5×)**, and the Fox Marketer at the dock pumps **followerMult** and **trendMult**. Every machine matters; the dock is where they multiply together.

---

## 3. The Conveyor System

Belts are not just décor — they *show* the simulation. A player should be able to glance at the belts and instantly read where production is healthy and where it's stuck.

### 3.1 Belt Speed & Visible Jiggle

- Belt scroll speed is **tied to `lineRate`** — a fast line scrolls visibly faster (with a subtle motion-blur streak), an idle line crawls. This makes "going viral" *feel* fast.
- Every squishy on a belt has a **continuous idle jiggle** (a gentle 2–3° wobble + 0.97–1.03× squash breathing) so the whole line looks soft and alive, never rigid.
- Squishies **bump and nudge** each other when they queue, each bump triggering a tiny squash — pure ASMR.

### 3.2 Capacity / Buffer Between Stations

Each belt segment between two machines is a small **buffer** (a short FIFO queue). Buffers decouple machines so a momentary hitch doesn't instantly starve the next station.

```
 [MIXER] ──buffer(cap 4)──▸ [PRESS] ──buffer(cap 4)──▸ [PAINT] ── … 
            ◌ ◌ ◌ ◌                      ◌ ◌
        (room for 4 blanks)          (2 waiting)
```

| Buffer state | Meaning | Visual |
|---|---|---|
| **Empty** | Downstream is faster (starved) | Bare belt, slow scroll |
| **Partly full** | Healthy flow | A few squishies spaced out |
| **Full / overflowing** | Downstream is the **bottleneck** | Packed queue, squishies squish together |

Base buffer capacity is **4 per segment**; later stages and Squish Lab nodes can widen buffers (smoother flow, more forgiving balancing).

### 3.3 Branching & Merging Conveyors (later stages)

From **Stage 4 (Distribution Warehouse)** onward, belts can **branch** (one machine feeds two downstream) and **merge** (two feed one), enabling parallel sub-lines and shared mega-machines.

```
                      ╭─[PAINT A]─╮
   [MIXER]→[PRESS]────┤            ├───▸ [MERGE] → [SCENT] → [PACK] → [SHIP]
                      ╰─[PAINT B]─╯
            branch (split flow)        merge (recombine)
```

- **Branch:** a fast Shape Press feeds **two** Paint Stations so paint stops being the bottleneck — players literally *build around* a bottleneck.
- **Merge:** two parallel sub-lines recombine into one shared Shipping Dock.
- Junctions are little pastel **turntables / lifts** with their own satisfying click-rotate animation.

### 3.4 Belt Back-Up = Bottleneck Feedback (key)

This is the heart of §1's visual teaching. When a downstream station is the bottleneck:

```
   UPSTREAM of bottleneck (BACKED UP)        DOWNSTREAM of bottleneck (STARVED)
   ▸▸ ◌◌◌◌◌◌◌◌◌◌ ▸ [SLOW★]                    [SLOW★] ▸ ◌ . . . . ▸ [next]
      squishies queue, squish together,        belt mostly empty, station
      overflow bubble appears                  occasionally idles
```

- Belts **upstream** of the slow station fill to capacity; squishies **pile up, squash against each other**, and an overflow ❗ bubble appears.
- Belts **downstream** run **partly empty** because the slow station can't feed them fast enough.
- The slow station glows Coral (§1.2). The player reads "everything is jamming up *here*" without a single number — then upgrades that station and watches the jam melt away (deeply satisfying).

---

## 4. Multi-Line Factories

Multiple **lines** unlock with progression. Each line is an independent six-machine conveyor that can produce a **different squishy**. Canon cost:

```
lineCost(k) = 2,500 × 8^(k-1)     // line 2 = 20k, line 3 = 160k, line 4 = 1.28M …
```

(Also gated by **Stage** — you can't buy line 4 in the Garage. See `08 §3.2`, `03-progression-and-stages.md`.)

### 4.1 Different Squishies on Different Lines

```
 LINE 1 ▸ Bread Squishy   [FOAM]→[PRESS]→[PAINT]→[SCENT]→[PACK]→[SHIP] → 💰
 LINE 2 ▸ Donut Squishy   [FOAM]→[PRESS]→[PAINT]→[SCENT]→[PACK]→[SHIP] → 💰
 LINE 3 ▸ Frog Squishy 🔥  [FOAM]→[PRESS]→[PAINT]→[SCENT]→[PACK]→[SHIP] → 💰  (trend!)
```

- Each line has its **own blueprint, levels, employees, quality, and bottleneck**.
- Players diversify (steady earners) vs. specialize (one big quality line).

### 4.2 Dedicating a Line to the Current Trend

A core strategic play: when the **Trend Radar** shows an incoming trend (e.g. *Frog Summer*), the player **switches one line's blueprint to the trending squishy** to bank the **×3–×10 trendMult** and earn **Trend Tokens 🔥** (canon `08 §5`, `07-viral-trend-system.md`).

- A **"Dedicate to Trend"** one-tap button retools a line's blueprint instantly.
- The trending line gets a 🔥 banner and rides the hype curve; the Fox Marketer / *Trend Hunter* trait give 12–24h warning to pre-build.
- Offline still advances trends but only the line set to the trending squishy banks the bonus — rewards planning before logging off.

### 4.3 Copy-Settings Between Lines

To remove busywork at scale, players can **copy a line's configuration** to another:

| Copy action | What it does |
|---|---|
| **Copy Layout** | Duplicates machine levels (purchases the deltas, charging Coins). |
| **Copy Blueprint** | Sets the same squishy on the target line. |
| **Copy Employees** | Mirrors employee assignments (if duplicates are available in roster). |
| **Clone Line** | One-shot "make line 4 a copy of line 2," charging the difference. |

Unlocks with **automation tiers** (§5) — a Stage-6 Mega HQ player managing 6+ lines leans on Clone + auto-balance instead of hand-tuning each.

---

## 5. Automation Tiers

Automation removes tedium as the empire grows, walking the canon path **manual tap → auto-collect → auto-balance → full idle**. Tiers unlock by **Stage** and by **Squish Lab** nodes (canon `00 §9`, `09-prestige-system.md`).

```
 TIER 0  MANUAL        Tap the Shipping Dock to send the truck & collect coins.
   ▼                   Tap machines to buy upgrades. (Garage hands-on charm.)
 TIER 1  AUTO-COLLECT  Trucks ship & coins bank automatically; no tapping to sell.
   ▼                   ("Automation I")
 TIER 2  AUTO-BALANCE  The game AUTO-DISTRIBUTES your upgrade budget across a line
   ▼                   to chase the bottleneck — keeps stations even for you.
 TIER 3  FULL IDLE     Lines self-manage: auto-collect + auto-balance + auto-buy
                       within a budget + auto-retool to trends (toggleable).
```

| Tier | Name | What it automates | Unlocks at |
|---|---|---|---|
| **0** | Manual | Nothing (tap to sell, tap to upgrade) | The Garage (start) |
| **1** | Auto-Collect | Selling & coin collection (no more dock-tapping) | **Stage 3 — Indie Factory** ("Automation I") |
| **2** | Auto-Balance | Spreads an upgrade budget to **target the bottleneck** automatically; opt-in per line | **Stage 5 — Squishy Office Tower** ("Automation II") + Squish Lab *Auto-Balance* node |
| **3** | Full Idle | Auto-collect + auto-balance + auto-buy upgrades + optional auto-retool to current trend | **Stage 6 — Mega HQ** ("Automation III") + Squish Lab *Full Idle* node |

> **Pillar guardrail:** automation is **opt-in** and *reveals* the math (the auto-balancer shows which station it's feeding) so the satisfying factory stays watchable — we automate the chore, not the joy. The 🐼 Panda Manager species also grants automation perks on the floor.

---

## 6. Decoration & Customization

The factory is a space players **live in and screenshot**, so it's deeply customizable in cozy, kawaii ways. (Cosmetics only — never power. See `12-monetization.md`.)

### 6.1 Factory Themes

Whole-room palettes & props applied in one tap, all drawn from the canon palette:

| Theme | Palette accents | Vibe |
|---|---|---|
| **Cotton Candy** (default) | Squishy Pink `#FFC9DE`, Cotton Candy `#FFE0F0` | Soft pastel bakery |
| **Minty Fresh** | Mint `#BDF0D6`, Cream `#FFF8F0` | Clean & breezy |
| **Lavender Dreams** | Lavender `#D9C7FF`, Sky `#BFE6FF` | Dreamy twilight |
| **Butter & Peach** | Butter `#FFF3B0`, Peach `#FFD9B8` | Warm cottage |
| **Galaxy Night** (event) | Lavender + holographic | Sparkly night shift |

### 6.2 Machine Skins

Each of the six machines accepts cosmetic **skins** (e.g. *Pastel Classic, Wooden Cottage, Candy-Striped, Holographic, Mochi Plush*). Skins are earned via Capsules, Trend Shop, and the Squish Club — they re-texture the machine but never change throughput.

### 6.3 Placing Décor

A grid-snap **decor mode** lets players drop cozy props into open floor zones:

```
   🪴 plants   🎈 balloons   🖼 wall art   🟦 rugs   🛋 lounge sets
   🌟 string lights   🪟 windows   🧸 giant plush mascots   🪴 topiary
```

Props are purely visual (with a few that emit ambient sparkle/particles). Décor density contributes to a soft **"Coziness"** vanity score shown on the factory card.

### 6.4 Employee Break Areas (cozy)

Dedicated **Break Zones** where off-shift animal employees relax — a defining wholesome touch:

```
   ┌───────────── BREAK ZONE ─────────────┐
   │  ☕ café table   🛋 couch   🌿 plant   │
   │   🐹 sipping juice   🐸 napping   🦦   │
   │  🪟 sunny window     🧁 snack bar      │
   └────────────────────────────────────────┘
```

- Resting employees walk over, **emote** (hearts, zzz, ☕), and slowly recover a tiny **morale** bonus that softens their next-shift speed.
- Bigger/cuter break areas raise Coziness and unlock idle employee animations players love to watch.

---

## 7. Satisfying Factory Animation (Specification)

> **This is a flagship selling point.** Below is the full choreography of **one squishy traveling the whole line, blank → sale**, written so an animator/engineer can build it directly. All timings assume a comfortable demo pace; at high `lineRate` the same beats compress and overlap across many squishies (see §8). Every beat pairs a **squash-and-stretch motion**, a **particle hit**, and a **sound hit**. Reference palette/foley: `00 §12`.

### 7.1 Timeline (single squishy, ~6.0s hero pace)

```
 t(s)  STATION        MOTION (squash & stretch)         PARTICLES            SOUND
 ────  ─────────────  ───────────────────────────────   ──────────────────   ─────────────────
 0.0   FOAM MIXER     vat tilts; dollop falls            foam splash droplets  whisk whirr →
 0.3   ↳ landing      blank squashes 0.6× → 1.1× bounce  small splat puff     wet "floomp"
 0.5   belt →         blank jiggles, scrolls right       —                    soft belt hum
 1.0   SHAPE PRESS    stamp anticipation (rises 3f)      dust wisp on contact  —
 1.2   ↳ stamp hit    squash to 0.6× h, wide jiggle      impact ring puff      "ka-THUNK"
 1.4   ↳ pop          springs to shape, 1.15× overshoot  —                    rubbery "boing"
 1.7   belt →         shaped squishy jiggles onward      —                    belt hum
 2.2   PAINT STATION  nozzles sweep L→R                  pastel overspray mist "psssht-psssht"
 2.5   ↳ color reveal mask wipes color on; tiny bob      drip particles        (spray tail)
 2.9   belt →         colored squishy scrolls            —                    belt hum
 3.4   SCENT MACHINE  scent cloud puffs over it          ☁ cloud + ✦ sparkles "poof" + "ting"
 3.7   ↳ shimmer on   specular shimmer fades in; squash  rising sparkles       (chime tail)
 4.1   belt →         shimmering squishy scrolls         faint sparkle trail   belt hum
 4.6   PACKAGING      4 flaps fold in sequence           —                    cardboard "fwump"
 4.9   ↳ tape seal    squishy squashes as box closes     —                    "zzzip — riiip"
 5.1   ↳ label        label thwaps on; box settle-bounce paper puff            label "thwap"
 5.4   belt →         box scrolls to dock                —                    belt hum
 5.7   SHIPPING DOCK  box hops into truck                —                    box "plop"
 5.9   ↳ depart       truck squash-bounces, drives off   coin fountain + 📈    honk + "vroom"
 6.0   ↳ SALE 💰      coins rain; +numbers float & fade  coin clatter shower   "ka-CHING!"
```

### 7.2 Squash-&-Stretch Beats (the rhythm)

The line should read as a **musical rhythm of squishes** — three "hero squishes" anchor it:

1. **Plop** (Foam landing) — soft low squash, a gentle downbeat.
2. **STAMP** (Shape Press) — the hardest, most satisfying squash; the snare hit of the line.
3. **Pop / boing** (Press recovery) — the elastic release; the bounce that makes people smile.

Every motion uses **ease-out elastic** recovery (overshoot ~1.1–1.15× then settle). Nothing snaps linearly. Continuous belt-jiggle underlies the whole sequence so even "waiting" squishies feel alive.

### 7.3 Particle & VFX Bible (per beat)

| Beat | Particle | Color tokens | Notes |
|---|---|---|---|
| Foam landing | splat puff (6–8 droplets) | Cotton Candy `#FFE0F0` | low gravity, soft |
| Stamp contact | impact ring + dust wisp | Cream `#FFF8F0` | 1px screen-shake-lite |
| Paint reveal | overspray mist + drips | squishy's own paint colors | mist fades fast |
| Scent puff | cloud + rising sparkles ✦ | Lavender `#D9C7FF` + white | sparkles twinkle out |
| Shimmer | specular sheen overlay | white spec, soft bloom | persists on the squishy |
| Packaging | paper puff on label | Peach `#FFD9B8` | small |
| Sale | coin fountain + Follower pings | Butter `#FFF3B0` coins | biggest burst; bloom spike |

> Apply soft shadows, ambient occlusion, and gentle bloom throughout (canon art direction). The **sale burst** is the visual climax — punchiest bloom, most particles, loudest foley (the "ka-CHING!").

### 7.4 Audio Layering

- **Bed:** gentle lo-fi soundtrack + low factory ambience (belt hum) under everything.
- **Per-beat foley** (above) plays positionally at each machine.
- **Pitch variation:** ±2 semitones jitter per hit so a fast line sounds like a pleasant *pitter-patter*, never a machine-gun.
- **Ducking:** the **ka-CHING** briefly ducks the bed for punch. ASMR layers (foam squish, stamp, spray, puff, tape rip) are mixable in settings for sensory-sensitive players.

---

## 8. Performance & Scale (brief)

Belts can show **dozens of squishies at once per line**, and a Mega HQ may run many lines across floors, so:

- Squishies on belts are **GPU-instanced** (shared mesh, per-instance color/shape/shimmer params) — a belt of 30 squishies is ~1 draw call.
- **Visual count is decoupled from the sim:** internally `lineRate` is a number; the belt renders a *representative, capped* population (e.g. ~24–40 visible/line) and culls off-screen segments. Tens of thousands of "units/sec" never spawn tens of thousands of objects.
- Idle/offline production is pure math (no visible belts running while away); the **Welcome-Back** pile is a capped particle effect, not real instances.
- Particle bursts and foley are **pooled and rate-limited** at high `lineRate` (merge into combo bursts) so juice scales without frame cost.

> Engine-specific budgets, LOD tiers, and instancing details are deferred to `15-roblox-implementation.md` and `16-mobile-implementation.md`.

---

## 9. Factory Layouts — Floor-Plans for All 7 Stages

> Legend: `[FM]` Foam Mixer · `[SP]` Shape Press · `[PT]` Paint Station · `[SC]` Scent Machine · `[PK]` Packaging · `[SD]` Shipping Dock · `▸/▾/◂/▴` belt direction · `🐹🐸🦦🐼🦊🦫` employees on their paths · `🪴🛋☕🧸` décor/break zones · `▢` packed squishy. Plans visibly grow in scale and complexity stage to stage.

### 9.1 Stage 1 — The Garage *(single short line, cramped)*

```
 ┌──── THE GARAGE (1 line · 1 employee slot · manual) ────┐
 │  🪴                                               🪟    │
 │   [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸[SD]▸ 🚪                     │
 │        🐹  (the lone Hamster Intern shuffles the line) │
 │  🧰 oil cans   📦 cardboard stack          🛢            │
 └────────────────────────────────────────────────────────┘
   One tight line wall-to-wall. Tap [SD] to ship. Humble & charming.
```

### 9.2 Stage 2 — Starter Studio *(2nd line, decor, more slots)*

```
 ┌──────── STARTER STUDIO (2 lines · décor · more slots) ────────┐
 │  🪴            🖼 wall art            🪟 window         🌟      │
 │  L1: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸[SD]▸ 🚪                          │
 │          🐹            🐸                                       │
 │  L2: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸[SD]▸ 🚪                          │
 │          🦦                                                    │
 │  ┌─ break nook ─┐                            🛋 couch  🪴      │
 │  │ ☕ 🧁 (rest) │                                              │
 │  └──────────────┘                                              │
 └────────────────────────────────────────────────────────────────┘
   Two parallel lines + a first cozy break nook. Run two squishies.
```

### 9.3 Stage 3 — Indie Factory *(machine tiers, roster, Automation I)*

```
 ┌───────── INDIE FACTORY (3 lines · Automation I: auto-collect) ─────────┐
 │ 🪴🌿   🖼   🖼     string lights 🌟🌟🌟🌟              🪟🪟          │
 │ L1: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸[SD]▸▸▸╮                                   │
 │ L2: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸[SD]▸▸▸┤  shared loading bay 🚚🚪          │
 │ L3: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸[SD]▸▸▸╯                                   │
 │     🐹  🐸     🦦      🐼(roams, buff aura)        🦊(at docks)        │
 │ ┌──── BREAK LOUNGE ────┐                         🛋🛋  🧸 plush        │
 │ │ ☕ 🛋 🌿  🐹💤  🐸    │                                              │
 │ └──────────────────────┘                                              │
 └────────────────────────────────────────────────────────────────────────┘
   Three lines feed one loading bay. Trucks auto-ship. Real roster + roaming Manager.
```

### 9.4 Stage 4 — Distribution Warehouse *(4 lines, branching conveyors, bulk shipping)*

```
 ┌──────────── DISTRIBUTION WAREHOUSE (4 lines · branch/merge · bulk) ────────────┐
 │ 🪟🪟🪟        catwalk overhead ════════════════════════════════════ 🌟         │
 │ L1: [FM]▸[SP]──┬─[PT]─┐                                                         │
 │                └─[PT]─┴─▸[SC]▸[PK]▸╮                                            │
 │ L2: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸──────┤                                            │
 │ L3: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸──────┤═▸ BULK DOCK [SD][SD][SD] 🚚🚚🚚 🚪🚪      │
 │ L4: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸──────╯                                            │
 │   🐹🐹  🐸🐸   🦦🦦    🐼          🦊🦊(marketing desk)                        │
 │ ┌── BREAK CANTEEN ──┐         📦 pallet racks 📦📦📦      🪴🌿                  │
 │ │ ☕🍩 🛋🛋 🐸💤 🦦 │                                                          │
 │ └───────────────────┘                                                          │
 └──────────────────────────────────────────────────────────────────────────────┘
   L1 BRANCHES into two Paint Stations (kills the paint bottleneck), then all four
   lines MERGE into a bulk shipping dock with a fleet of trucks. First big scale-up.
```

### 9.5 Stage 5 — Squishy Office Tower *(departments, Followers boom, Automation II)*

```
 ┌──────── SQUISHY OFFICE TOWER · PRODUCTION FLOOR (Automation II: auto-balance) ────────┐
 │  🪟 floor-to-ceiling glass 🪟        🌃 city view        potted topiary 🪴🪴          │
 │  L1: [FM]▸[SP]▸[PT]⇄[PT]▸[SC]▸[PK]▸▸╮                                                  │
 │  L2: [FM]▸[SP]▸[PT]▸[SC]⇄[SC]▸[PK]▸▸┤                                                  │
 │  L3: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸──────┤═▸ DOCKS [SD][SD][SD][SD] 🚚🚚🚚🚚 🚪🚪          │
 │  L4: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸──────┤   (auto-balancer keeps stations even ⚖)          │
 │  L5: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸──────╯                                                  │
 │  ╔═ MARKETING DEPT ═╗   ╔═ DESIGN DEPT ═╗   ╔═ ENGINEERING ═╗                          │
 │  ║ 🦊🦊 +Followers   ║   ║ 🐸🐸 quality   ║   ║ 🦦🦦 −cost     ║                        │
 │  ╚═══════════════════╝   ╚════════════════╝   ╚════════════════╝     🐼 roams floor    │
 │  ┌──── ROOFTOP-STYLE LOUNGE ────┐    🛋🛋🛋  ☕ espresso bar  🧸🧸  🌿🌿              │
 │  │ ☕🍵 🛋 🐹💤 🐸 🦦💤 🦊      │                                                      │
 │  └───────────────────────────────┘                                                    │
 └────────────────────────────────────────────────────────────────────────────────────┘
   Five lines + dedicated DEPARTMENTS that house specialist employees. Auto-balance (⚖)
   distributes upgrades for you. Followers boom from the Marketing dept feeding the docks.
```

### 9.6 Stage 6 — Mega HQ *(multi-floor / stacked lines, executives, Automation III)*

```
 ┌─────────────────── MEGA HQ — MULTI-FLOOR CAMPUS (Automation III: full idle) ──────────────────┐
 │                                                                                                │
 │  ╔═══ FLOOR 3 · EXECUTIVE & TRENDS ═══════════════════════════════════════════════╗   ▲       │
 │  ║  🦫 Capybara Exec suite (global ×)    📡 Trend Radar wall    🦊 trend war-room   ║  ║║ elev. │
 │  ╚═══════════════════════════════════════════════════════════════════════════════╝  ║║       │
 │  ╔═══ FLOOR 2 · HIGH-QUALITY LINES ═══════════════════════════════════════════════╗  ║║       │
 │  ║  L6: [FM]▸[SP]▸[PT]⇄[PT]▸[SC]⇄[SC]▸[PK]▸▸╮                                       ║  ║║       │
 │  ║  L7: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸───────────┤═▸ DOCKS [SD][SD][SD][SD] 🚚🚚🚚🚚    ║  ║║       │
 │  ║  L8: [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸───────────╯     🐸🐸🐸 🐼   (full idle ✓)         ║  ▼       │
 │  ╚═══════════════════════════════════════════════════════════════════════════════╝          │
 │  ╔═══ FLOOR 1 · BULK PRODUCTION ══════════════════════════════════════════════════╗          │
 │  ║  L1..L5 stacked ▸▸▸ ═══════╗                                                     ║          │
 │  ║  [FM]▸[SP]▸[PT]▸[SC]▸[PK]▸▸╠═▸ MEGA BULK DOCK [SD]×6  🚚🚚🚚🚚🚚🚚 🚪🚪🚪       ║          │
 │  ║  🐹×6  🦦×4  🦊×3  🐼      ║   ┌── GRAND LOUNGE ──┐  🛋🛋🛋🛋 ☕🍵🧁 🧸🧸🌿🌿  ║          │
 │  ╚════════════════════════════╩═══│ 🐹💤🐸🦦💤🦊🦫 │═════════════════════════════╝          │
 │                                    └──────────────────┘                                        │
 └────────────────────────────────────────────────────────────────────────────────────────────┘
   THREE stacked floors linked by an elevator: bulk on F1, quality lines on F2, executives +
   Trend Radar on F3. 8+ lines run on FULL IDLE; the Capybara Exec's aura multiplies the campus.
```

### 9.7 Stage 7 — Global Distribution Network *(world map of factory nodes, regional trends, endgame)*

```
 ┌──────────────── GLOBAL DISTRIBUTION NETWORK — WORLD MAP (endgame) ────────────────┐
 │                                                                                    │
 │        ✈ ───────── ✈ ──────────── ✈                                                │
 │   🏭 N.AMERICA HQ          🏭 EUROPE HUB ✦trend            ✈                        │
 │   (Mega HQ campus)  ✈──────(Mega HQ)──────╮         🏭 ASIA MEGA-PLANT 🔥           │
 │        │ ╲                                 ╲ ✈──────(trend epicenter)              │
 │        ✈   ╲ ✈                              ╲          │                            │
 │        │     🏭 S.AMERICA PLANT      ✈        🏭 OCEANIA NODE                       │
 │        ╰──────────✈──────────────────────────────╯                                 │
 │   🏭 AFRICA HUB ✈─────────────────── ✈ ──────── 🏭 (new region: unlockable)         │
 │                                                                                    │
 │  ╔═ NETWORK CONSOLE ═══════════════════════════════════════════════════════════╗  │
 │  ║ 🦫 Global Exec board · regional trend timers ⏱ · ✦=on-trend 🔥=hot region   ║  │
 │  ║ route trucks ✈ between nodes · dedicate a NODE to a regional trend           ║  │
 │  ╚══════════════════════════════════════════════════════════════════════════════╝ │
 └────────────────────────────────────────────────────────────────────────────────────┘
   Each 🏭 node is itself a full Mega HQ factory. Zoom into any node to manage its floors,
   or stay on the map to ride REGIONAL trends, route logistics ✈, and chase global multipliers.
   This is the top of the scale ladder — a planet of squishy factories.
```

### 9.8 Scale Progression at a Glance

| Stage | Layout shape | Lines | Conveyor features | Automation | Cozy/decor |
|---|---|---|---|---|---|
| 1 The Garage | 1 short line | 1 | straight | Manual | oil cans, a plant |
| 2 Starter Studio | 2 parallel lines | 2 | straight | Manual | first break nook |
| 3 Indie Factory | 3 lines → 1 bay | 3 | shared loading bay | Auto-Collect | break lounge, plush |
| 4 Dist. Warehouse | 4 lines, branch+merge | 4 | **branch & merge**, bulk dock | Auto-Collect | canteen, pallet racks |
| 5 Office Tower | 5 lines + departments | 5 | parallel stations (⇄) | **Auto-Balance** | departments, rooftop lounge |
| 6 Mega HQ | **3 stacked floors** | 8+ | inter-floor elevator, mega dock | **Full Idle** | grand lounge, Trend wall |
| 7 Global Network | **world map of nodes** | many ×nodes | air-freight ✈ routing | Full Idle | regional themes, network console |

---

## 10. Cross-References

| Topic | See |
|---|---|
| Canon names, formulas, palette | `00-design-bible.md` |
| Production math, cost curves, worked examples | `08-economy-and-balancing.md` |
| The 7 stages in narrative detail & milestones | `03-progression-and-stages.md` |
| Employee species, traits, leveling, assignment | `06-employee-system.md` |
| Trends, hype curves, dedicating lines | `07-viral-trend-system.md` |
| Squish Lab nodes that unlock automation tiers | `09-prestige-system.md` |
| Visual style, modeling, VFX bible | `10-art-direction.md` |
| ASMR foley & music mixing | `18-audio-design.md` |
| Instancing, LOD, engine budgets | `15-roblox-implementation.md`, `16-mobile-implementation.md` |

> **One-line truth:** *the line is only as fast as its slowest machine — find the glow, feed the bottleneck, and watch your squishies jiggle their way to the truck.* 🚚💰

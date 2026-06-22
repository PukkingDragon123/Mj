# 10 · Art Direction

> **Squishy.co** — *Build the world's squishiest empire.*
> Cozy 3D isometric idle tycoon · Mobile (iOS/Android) primary + parallel Roblox edition · Fixed ~30° isometric camera.

This document is the **art bible**. It defines the visual target precisely enough to brief artists, match references, or drive procedural generation. Everything downstream — UI (`11-ui-ux-design.md`), audio mood (`18-audio-design.md`), and platform builds — should defer to the rules here for look-and-feel.

> ⚠️ **Reference-image note.** The original concept images uploaded in the pitch chat were **not accessible** in this build environment. This doc therefore *specifies* the visual target in words and exact values (palette hexes, shape rules, lighting, modeling) rather than pointing at images. Treat the written spec as the source of truth; reconcile any future reference art *against* this document.

---

## 1. Visual Thesis

**Everything looks soft and squeezable.** If a player could reach through the screen, every surface — toys, machines, furniture, buttons, even the UI — should *invite a squeeze*. There are no hard edges, no sharp corners, no harsh light. The world is made of marshmallow, felt, silicone, and warm afternoon sun.

Three words guide every art decision:

| Word | Meaning in practice |
| --- | --- |
| **Soft** | Rounded forms, subsurface light, no sharp speculars, plush materials, thick or no outlines. |
| **Satisfying** | Every object reads as *touchable*; motion has weight, squash, and spring. Tactility over realism. |
| **Cozy** | Warm cream light, gentle bloom, no danger/threat, cluttered-but-tidy spaces that feel lived-in. |

### Visual Pillars (mapped to game pillars)

1. **Cozy & Satisfying** → plush materials, warm GI, juicy squash-&-stretch on every interaction.
2. **Always Progressing** → readable production line; the factory visibly *fills up* and grows.
3. **Collect-them-all** → the Squishypedia is a toy-shelf fantasy; each squishy is a hero-posed collectible.
4. **Ride the Trends** → seasonal palettes + props re-skin the world for live trends without breaking the core look.
5. **Adorable Employees** → chibi animal staff are the emotional anchor; they must be instantly lovable.

---

## 2. Moodboard in Words

A sunlit toy studio at golden hour. Pastel macarons stacked on a felt shelf. A Squishmallow pile you want to faceplant into. The friendly low-poly warmth of an Animal Crossing interior. Bubble-tea pinks and mint-soda greens. Tiny animals in aprons padding across a clean floor, pausing to stretch and wave. Soft focus background, a single dust mote drifting through a sunbeam, a faint sparkle when something good happens.

**Named references (north stars):**

| Reference | What we borrow |
| --- | --- |
| **Squishmallows** | Material identity — matte plush, oversized rounded bodies, tiny simple faces, irresistible "hug-me" silhouettes. |
| **Animal Crossing** (New Horizons) | Cozy tone, friendly low-poly readability, warm lighting, gentle UI, wholesome anthropomorphic animals. |
| **Japanese kawaii** (Sanrio, *Pui Pui Molcar*, mochi/amezaiku confectionery) | Face language, pastel palette discipline, "cute over correct" proportions, ASMR-of-softness. |
| **Mobile idle tycoons** (*Idle Miner*, *AdVenture Capitalist*, *Cooking-style* idlers) | Legible progression UI, satisfying number juice, clear upgrade affordances, offline-earnings rituals. |
| **Cozy iso builders** (*Tiny Glade*, *Townscaper*) | Soft GI lighting, chunky lovable architecture, tactile placement feedback. |

**Anti-references (what we are NOT):** gritty, hyper-real, neon cyberpunk, dark/horror, sharp flat-corporate-flat-design, anything with visible violence or danger.

---

## 3. Color System

The palette is **warm pastel kawaii**: high value, low-to-medium saturation, no pure black, no pure white in large fields. Backgrounds are cream, ink is a warm gray, accents are candy.

### 3.1 Core Palette (canonical tokens)

| Token | Hex | Role / Usage |
| --- | --- | --- |
| **Squishy Pink** | `#FFC9DE` | Primary brand color; mascot, primary buttons, logo. |
| **Cotton Candy** | `#FFE0F0` | Light pink tint; panel fills, hover states, soft gradients. |
| **Coral** | `#FF8FA3` | Primary CTA / accent; "Squish it!" & "Go Viral" buttons, highlights. |
| **Mint** | `#BDF0D6` | Secondary accent; success, eco/nature trends, Uncommon rarity. |
| **Sky** | `#BFE6FF` | Tertiary accent; info, water/ocean trends, Rare rarity. |
| **Lavender** | `#D9C7FF` | Quaternary accent; Squish Lab / prestige, galaxy trends, Epic rarity. |
| **Butter** | `#FFF3B0` | Warm highlight; coins, rewards, sunlight, Legendary base. |
| **Peach** | `#FFD9B8` | Warm neutral; wood, cardboard, skin/fur warmth, secondary surfaces. |
| **Cream** | `#FFF8F0` | **Background** — the default canvas behind everything. |
| **Ink** | `#6B6473` | **Text & soft outlines** — warm gray, never `#000000`. |

**Tints & shades.** Derive lighter steps by mixing toward Cream, darker steps by mixing toward Ink (never toward pure black). Suggested ramp for any accent `C`: `C+40% Cream` (tint), `C` (base), `C+25% Ink` (shade). Shadows are *cool-violet tinted*, not gray.

### 3.2 Rarity Color Coding

| Rarity | Token / Hex | Treatment |
| --- | --- | --- |
| **Common** | `#EAE6F0` | Flat soft lilac-gray; no FX. |
| **Uncommon** | Mint `#BDF0D6` | Faint single-color glow. |
| **Rare** | Sky `#BFE6FF` | Soft glow + slow drift sparkle. |
| **Epic** | Lavender `#D9C7FF` | Glow + orbiting sparkles + gentle pulse. |
| **Legendary** | Gold `#FFE08A` | Warm shimmer sweep + gold sparkle burst on reveal. |
| **Mythic / Secret** | Holographic rainbow | **Animated** holographic shader (see §5.6) + rainbow sparkle + screen confetti on first acquire. |

Rarity is **never communicated by color alone** — see Accessibility in `11-ui-ux-design.md` (icon + label + frame pattern).

### 3.3 Semantic Colors

| Meaning | Color | Notes |
| --- | --- | --- |
| **Success / affordable / unlocked** | Mint `#BDF0D6` (text/icon on it: Ink) | Checkmarks, "can buy", positive deltas. |
| **Info / neutral highlight** | Sky `#BFE6FF` | Tooltips, new-content badges, tutorials. |
| **Warning / attention (gentle)** | Butter→amber `#FFD66B` | "Line idle", "station bottleneck", soft nudges. Never red-alarm. |
| **Premium / Gems** | Lavender→violet gradient | Squish Gems 💎, Squish Club, IAP surfaces. |
| **Locked / disabled** | Common `#EAE6F0` @ 60% | Desaturated, never harsh gray. |

> We deliberately **avoid alarm-red**. The harshest "negative" tone is a friendly amber. Nothing in a cozy game should feel like an error.

### 3.4 Gradients

- **Brand gradient:** Squishy Pink `#FFC9DE` → Coral `#FF8FA3` (135°). Used on logo wash & hero buttons.
- **Sky gradient (BG vignette):** Cotton Candy `#FFE0F0` (top) → Sky `#BFE6FF` (bottom), very low contrast.
- **Reward gradient:** Butter `#FFF3B0` → Peach `#FFD9B8` for coin/loot moments.
- **Premium gradient:** Lavender `#D9C7FF` → `#B79CFF` for Gems & Squish Club.
- **Mythic holographic:** animated rainbow sweep `#FFB3C8 → #FFE8A3 → #B6F2D2 → #BFE6FF → #D9C7FF → #FFB3C8` (loops, hue-rotates ~10s), with a thin specular glint that travels across the surface.

---

## 4. Shape Language & Form Rules

> **Rule of thumb:** if you can draw it with a straight line or a sharp corner, round it.

| Rule | Spec |
| --- | --- |
| **Rounded everything** | No 90° hard corners on any hero object. Min corner radius ≈ 12% of the object's shortest dimension. |
| **Generous UI radii** | Buttons `r = 24px`, cards `r = 32px`, panels `r = 40px` (at 1080-wide reference). Pills fully rounded. |
| **Outlines** | Either **thick soft outline** (Ink `#6B6473`, 2–4px, slightly rounded join, used on small toys/icons for readability) **or none** (large 3D forms rely on AO + rim light instead). Never thin hard black outlines. |
| **Squish proportions** | Wider-than-tall bias. Hero squishies ~1 : 0.85 (W:H). Faces sit in the lower-center; large cheek mass above the mouth. |
| **Bevels** | All edges chamfered/filleted; reads as "inflated", not "machined". |
| **Volume** | Objects look *air-filled or gel-filled* — gentle bulge on flat faces, no perfectly flat planes on hero assets. |
| **Negative space** | Compositions stay uncluttered; breathing room around hero objects so they read as "pet-able". |

**Proportion grid for squishies:** body 70%, head/face zone 30% but visually fused (no neck). Eyes spaced wide, low on the face, simple. Limbs are stubby and optional (many squishies are limbless blobs). Bottom is flat-ish so they "sit".

---

## 5. Squishy Design Rules (the product)

Squishies are the **hero collectible**. Every one must pass the **"3-meter hug test"**: from across a room, is the silhouette readable and is your first instinct to squeeze it?

### 5.1 Silhouette Readability
- Each squishy is recognizable as a pure black silhouette. One dominant shape + at most one secondary feature (ears, a hat, a fin).
- Distinct families (Blobfish, Frog, Mochi, Galaxy-cat, etc.) must differ at silhouette level, not just color.

### 5.2 Expressive Faces
- Face vocabulary: eyes (dot, sparkle-dot, `^ ^` happy, `> <` excited, sleepy half-lid), optional blush ovals (Coral @ 50%), small mouth (`w`, `o`, `‿`, `3`).
- Faces are **simple and warm** — kawaii minimalism. Resist detail; cuteness comes from proportion + blush + animation, not features.
- Default expression is content/sleepy; reacts to events (sells = happy, trend hit = star-eyes).

### 5.3 Material — Soft Subsurface
- **Shader target:** matte plush/silicone with **subsurface scattering (SSS)**. Light bleeds slightly through edges (rim glow in palette accent), giving the "filled with gel/foam" read.
- Low roughness variation, **no sharp speculars** — at most a single soft, broad highlight that smears (not a tight glossy dot).
- Micro-surface options: matte felt (fuzzy), smooth silicone (slightly waxy), glossy jelly (translucent). Each squishy picks one; default = matte plush.
- Fabric/seam detail is *implied* (a single stitched seam line) rather than realistic cloth.

### 5.4 Jiggle Physics
- Every squishy has **secondary jiggle**: idle breathing (scale ±2%, ~3s loop) and a wobble response when tapped, dropped, or sold.
- Jiggle uses a **spring** (slight overshoot, ~2 bounces, damped) — never a linear scale. See §11 motion standards.
- On the production line, squishies *plop* between stations with a bounce on landing.

### 5.5 Idle Micro-Animations
- Subtle, never distracting: breathing, occasional blink, rare full-body wiggle, a tiny sparkle on Rare+ items.
- Stagger phases across instances so a shelf of squishies doesn't pulse in unison.

### 5.6 Rarity Shaders
- **Common–Epic:** glow + sparkle per §3.2 (additive emissive in rarity color, subtle).
- **Legendary shimmer:** a soft gold **specular sweep** travels diagonally across the surface every ~4s; gold sparkle burst on reveal/acquire.
- **Mythic animated holographic shader:** iridescent thin-film effect — surface hue shifts with view angle and over time (the §3.4 holographic ramp), a traveling rainbow glint, gentle emissive bloom, and a one-time screen-wide confetti + sparkle celebration on first collection.

---

## 6. Animal Employee Design Rules (the staff)

Employees are kawaii animals who **walk the factory floor, work stations, and emote**. They are the soul of "cozy" — the player should feel affection for them.

### 6.1 Roster & Species Color Identity

| Employee | Species color | Silhouette cue | Personality read |
| --- | --- | --- | --- |
| 🐹 **Hamster Intern** | Peach `#FFD9B8` | Round, cheek pouches, tiny | Eager, jittery, fast little steps. |
| 🐸 **Frog Designer** | Mint `#BDF0D6` | Big eyes on top, wide mouth | Artsy, dreamy, paint-splattered apron. |
| 🦦 **Otter Engineer** | Peach-brown `#D9B89A` | Sleek, holds a tiny wrench | Practical, hands-on, tinkerer. |
| 🐼 **Panda Manager** | Cream `#FFF8F0` + Ink patches | Chunky, calm posture | Steady, organized, clipboard. |
| 🦊 **Fox Marketer** | Coral `#FF8FA3` | Pointy ears, fluffy tail | Charismatic, trend-savvy, phone in paw. |
| 🦫 **Capybara Executive** | Butter-tan `#E8C98A` | Big, unbothered, zen | Chill boss energy; often with a tiny yuzu on head. |

Each species' base body color is **reserved** — a Fox is always coral-family, a Frog always mint-family — so players ID staff at a glance, even when reskinned by cosmetics.

### 6.2 Proportions
- **Chibi:** head ≈ 1/2 total height. Stubby limbs, round bellies, no necks. Same "soft/squeezable" rules as squishies (they're plush too).
- Hands are mitten-simple; feet are rounded nubs.

### 6.3 Walk Cycles & Locomotion
- Bouncy waddle with squash on each footfall; speed scales with the **Fast Worker** trait. Hamster scurries (fast, small steps); Capybara ambles (slow, heavy bob).
- Pathfind along clean floor lanes between assigned stations; pause-and-work loop at station.

### 6.4 Emotes
- Core emote set (above-head bubble or full-body): 💤 idle/sleepy, ❤️ happy, ⭐ trend hit / great sale, 💡 idea (Creative), 😤 working hard (speed buff), 🎉 prestige.
- Emotes are **brief and earned** by game events; they reinforce feedback (see `11-ui-ux-design.md`).

### 6.5 Outfits / Cosmetics
- Slots: **hat**, **top/apron**, **accessory** (held item or back item). Cosmetics are unlocks (trend rewards, Capsule Machine, Squish Club).
- Cosmetics tint within the kawaii palette and **never** obscure the species silhouette/face. Trait may show as a small persistent pin/badge.

### 6.6 Traits (visual tells)

| Trait | Visual tell |
| --- | --- |
| **Fast Worker** | Faster walk + small motion-streak puff on footfalls. |
| **Lucky** | Occasional 🍀 sparkle; gold glint in eyes. |
| **Creative** | 💡 emote frequency up; paint/idea motes. |
| **Efficient** | Tidy "⚙ optimized" pin; smoother work loop. |
| **Trend Hunter** | Small 🔥 antenna/pin; reacts to Trend Radar. |

---

## 7. Environment Art — Per Stage

The world grows with the player across **7 stages**. Each keeps the core cozy-pastel look but shifts **scale, props, and lighting mood** to mark progression. The camera stays fixed ~30° iso throughout.

| # | Stage | Space & vibe | Signature props | Lighting mood |
| --- | --- | --- | --- | --- |
| 1 | **The Garage** | Cramped, charming home garage; cozy clutter. | Cardboard boxes, fairy lights, a beat-up workbench, a single foam mixer, a houseplant, posters. | Warm tungsten + one dusty window sunbeam; intimate, slightly dim. |
| 2 | **Starter Studio** | A small rented studio room; first "real" shop. | Pegboard tools, a rug, potted plants, mini shelf of first squishies. | Soft daylight from a side window; brighter, hopeful. |
| 3 | **Indie Factory** | Open floor with the full 6-station line laid out. | Conveyor belts, labeled bins, a break-corner with bean bags. | Even soft skylight; clean, productive. |
| 4 | **Distribution Warehouse** | Tall warehouse; logistics fantasy. | Pallet racks, forklifts (cute), shipping containers, "Ship it!" dock. | Cool high ceiling light + warm dock glow; airy. |
| 5 | **Squishy Office Tower** | Stylish office above the line; corporate-cozy. | Glass meeting pods, plushie decor, a Squishygram wall screen, plants everywhere. | Golden-hour windows + soft interior fill; aspirational. |
| 6 | **Mega HQ** (multi-floor) | Multi-floor HQ; vertical sections you scroll/zoom between. | Atrium with a giant mascot statue, floor-by-floor departments, neon-pastel signage. | Bright skylit atrium + per-floor accent lighting. |
| 7 | **Global Distribution Network** | Stylized **world map** of nodes/routes; the empire view. | Map pins, animated shipping routes, mini regional HQs, cloud parallax. | Soft day-cycle over a pastel globe; epic but gentle. |

**Universal environment rules:** lived-in but tidy (clutter is curated), abundant houseplants, soft rugs, rounded furniture, gentle parallax background, and a faint depth-of-field blur on the far background so the playable mid-ground pops.

### 7.1 The Production Line (visual spec)
Six machines in a left-to-right conveyor **LINE**, in order:

```
Foam Mixer → Shape Press → Paint Station → Scent Machine → Packaging Machine → Shipping Dock
   (whir)      (stamp)        (mist)          (puff)            (tape)            (ka-ching)
```

- Each machine is a chunky rounded appliance in palette colors, with a clear in/out point and a signature animation + VFX (see §10).
- **Bottleneck read:** the **slowest station glows** (gentle amber pulse + a small "slow" pip) so the player instantly sees what to upgrade. Faster stations show squishies *waiting* (a small queue plops up).
- **Quality 0–100** (driven by Paint + Scent + Creative staff) maps to a visible polish/sparkle on output and a `qualityMult` of `1.0×–2.5×`.

---

## 8. Lighting & Rendering Target

**Goal:** soft, sunlit, gently glowing — like a product photo of plush toys at golden hour.

| Element | Target |
| --- | --- |
| **Global illumination** | Soft, warm-biased GI (baked + light probes on mobile). No harsh direct shadows. |
| **Key light** | One warm soft directional ("afternoon sun"), low intensity, large penumbra. |
| **Fill / ambient** | Cool-violet sky fill so shadows tint lavender, not gray. |
| **Bloom** | Gentle, threshold-high bloom on highlights, sparkles, and emissive rarity FX. Subtle, never blown out. |
| **Ambient occlusion** | Soft AO in contact creases for the "plush, grounded" read (substitutes for outlines on big forms). |
| **Depth of field** | Subtle background bokeh/DoF; mid-ground (gameplay) crisp. |
| **Contact shadows** | Soft, blurred, slightly offset oval shadows under every object so nothing floats. |
| **Color grade** | Warm lift in shadows, slight cream tint in highlights, gentle S-curve; never crushed blacks, never clipped whites. |
| **Day cycle** | Optional slow ambient shift (esp. Stage 7); always stays warm/cozy, never night-dark. |

### 8.1 Camera
- **Fixed ~30° isometric** (true ortho or near-ortho), consistent across all stages.
- **Slight parallax** on background layers and gentle micro-drift/sway for life (≤1° lazy orbit, optional).
- Smooth pinch-zoom & pan within bounds; framing always keeps the active line readable in portrait.
- Tap-focus: tapping a station/employee can gently push the camera (small ease, never jarring).

---

## 9. VFX & Particles

Juice is mandatory — but **soft, pastel, and readable**, never busy.

| Effect | Look | Trigger |
| --- | --- | --- |
| **Coins arc** | Butter `#FFF3B0` gold coins with a soft trail, arc up and **fly to the coin counter**, pop on arrival. | Sale, collect, offline-earnings claim. |
| **Sparkles** | Small 4-point soft-bloom stars in rarity/accent color, gentle drift + twinkle. | Rare+ items, quality boosts, hover. |
| **Confetti (prestige)** | Pastel paper confetti + ribbon + a full-screen "Go Viral" sparkle burst. | "Rebrand & Go Viral" prestige. |
| **Scent puffs** | Soft pastel vapor clouds (Lavender/Mint), rise and dissipate, faint sparkle motes. | Scent Machine working. |
| **Paint mist** | Fine atomized color spray in the squishy's paint color, light overspray haze. | Paint Station working. |
| **Foam bubbles** | Translucent rising bubbles with subtle SSS. | Foam Mixer working. |
| **Stamp impact** | A quick squash ring + tiny dust puff. | Shape Press stamping. |
| **Tape/seal** | A zip streak + a little "✓ sealed" pop. | Packaging Machine. |
| **Ship-off** | Box slides off dock with a speed puff + "ka-ching" coin sparkle. | Shipping Dock. |
| **Trend pulse** | A radar ripple + 🔥 motes themed to the active trend. | Trend rises / peaks on Trend Radar. |
| **Level-up / unlock** | Soft radial shine + bouncing badge. | Stage up, station upgrade, new unlock. |

**Particle discipline:** capped counts (mobile budget), additive bloom kept subtle, all FX use palette colors, and nothing obscures the playfield for more than a beat.

---

## 10. Animation Principles

The 12 principles, filtered through **squash-&-stretch first**:

| Principle | Application |
| --- | --- |
| **Squash & stretch** | The signature. Everything deforms with volume preservation — bounces, taps, plops, button presses. |
| **Anticipation** | A tiny pre-squash before a jump/action; buttons dip before they pop. |
| **Follow-through & overlap** | Ears, tails, antennae, and jiggle settle *after* the body stops (spring lag). |
| **Slow in / slow out** | All tweens eased; nothing moves linearly except conveyor belts. |
| **Arcs** | Coins, hops, and thrown items travel in soft arcs. |
| **Secondary action** | Idle breathing, blinks, ambient sparkle, plant sway. |
| **Exaggeration** | Cuteness dialed up — big reactions to small wins. |
| **Appeal** | Above all: it must be *adorable*. |

### 10.1 "The Squish" (signature deform)
The tap-to-deform satisfying minigame. On press:
- **Press:** squash toward the finger (anisotropic, volume-preserving), with a soft inward dimple at the contact point.
- **Release:** **juicy spring** rebound — overshoot ~115%, 2–3 damped bounces, settle. Spring stiffness tuned for ~0.35s satisfying wobble.
- **Feedback combo:** wobble + soft ASMR squish SFX (`18-audio-design.md`) + haptic tick + a tiny sparkle and combo counter on streaks.

### 10.2 Motion / Tween Standards

| Token | Duration | Easing | Use |
| --- | --- | --- | --- |
| `motion.tap` | 90 ms down / 140 ms up | spring (overshoot 1.08) | Button & object press. |
| `motion.pop` | 220 ms | easeOutBack | Element appear / reward badge. |
| `motion.number` | 400–600 ms | easeOutCubic | Counter tween (count-up, never snap). |
| `motion.toast` | 180 in / 220 out, 2.2 s hold | easeOutBack / easeInCubic | Toasts & celebrations. |
| `motion.jiggle` | ~350 ms | damped spring (2–3 bounces) | Squishy wobble. |
| `motion.screen` | 280 ms | easeInOutCubic | Screen/panel transitions. |
| `motion.conveyor` | linear loop | linear | The only linear motion in the game. |

> **Reduced-motion mode** (see `11-ui-ux-design.md`) scales these to ~40% amplitude/duration and disables ambient idle loops, keeping the game fully playable and still pleasant.

---

## 11. Iconography & UI Art Style

- **Icons:** rounded, soft-outlined (Ink `#6B6473`, 2–3px) or filled-pastel; chunky and friendly; consistent 24/32/48px grid. Currency icons match canon: 💰 Coins (gold), 💎 Squish Gems (lavender crystal), 📈 Followers (mint/sky chart-heart), 🧠 Squish Knowledge / SK (soft brain, lavender), 🔥 Trend Tokens (coral flame), 🥚 Mystery Capsules (pastel capsule).
- **UI surfaces:** cream cards with `r=32px`, soft drop shadows (cool-violet, low opacity, blurred), subtle inner highlight at top for a "candy-coated" sheen.
- **Buttons:** filled candy gradients (brand/reward/premium per §3.4), pressed = squash per `motion.tap`, with a soft bottom shadow that compresses on press. Disabled = desaturated Common.
- **Depth:** layered with soft shadows, not hard borders. Z-order communicated by shadow softness + scale.

### 11.1 Typography System

Rounded geometric sans only — **Baloo 2 / Nunito / Quicksand**.

| Role | Font | Weight | Size (1080-ref) | Notes |
| --- | --- | --- | --- | --- |
| **Display / logo / big numbers** | Baloo 2 | ExtraBold / Bold | 48–72 px | Rounded, chunky, friendly; currency totals. |
| **Headings** | Baloo 2 | SemiBold | 28–40 px | Screen titles, section heads. |
| **Body / labels** | Nunito | SemiBold / Regular | 16–22 px | Descriptions, item text. |
| **UI controls / captions** | Quicksand | Medium | 13–18 px | Buttons, tabs, small labels, tooltips. |
| **Numbers in motion** | Baloo 2 | Bold (tabular) | contextual | Tabular figures so tweening counters don't jitter. |

- Text color = Ink `#6B6473` on light surfaces; never pure black. Light text uses Cream `#FFF8F0`.
- Generous letter-spacing on caps labels; comfortable line-height (~1.35). Localization-ready (see `11-ui-ux-design.md`).

### 11.2 Brand Mascot
**"Squishy"** — the company mascot: a rounded **Squishy Pink `#FFC9DE`** blob with simple sparkle eyes, blush ovals, and a little `w` smile. Lives in the logo, loading screens, empty states, and as a giant statue in the Mega HQ atrium (Stage 6). Always on-model per §4–5 rules. Used for FTUE guidance and celebratory moments.

---

## 12. The Satisfying Checklist

Every shippable interaction must pass this list (shared discipline with UI & audio docs):

- [ ] **Every interaction has feedback** — visual (squash/sparkle) **+** audio **+** haptic.
- [ ] **Buttons squash** on press and pop on release (`motion.tap`).
- [ ] **Numbers tween** (count-up), never snap.
- [ ] **Objects have weight** — landings bounce, drops squash, nothing moves linearly (except belts).
- [ ] **Rewards arc to their destination** (coins → counter) and pop on arrival.
- [ ] **The bottleneck is obvious** — slowest station glows; next goal readable in <3s.
- [ ] **Soft, pastel, palette-locked FX** — juicy but never noisy or off-brand.
- [ ] **Idle world is alive** — breathing, blinks, walking staff, ambient motes.
- [ ] **Celebrations escalate** — small win = sparkle; big win (prestige/Mythic) = full-screen confetti.
- [ ] **Nothing feels harsh** — no alarm-red, no hard edges, no jarring cuts; reduced-motion still pleasant.
- [ ] **It looks squeezable** — would you want to reach in and squish it? If not, it's not done.

---

## 13. Per-Platform Fidelity (brief)

> Full pipelines live in the platform docs; this is the art-side summary only.

| Aspect | **Mobile (premium target)** | **Roblox edition (constrained)** |
| --- | --- | --- |
| **Modeling** | Smooth subdivided meshes, true SSS plush shaders, soft GI, bloom, AO, DoF. | Part/MeshPart + union budget; bake softness into textures; SurfaceAppearance for plush look. |
| **Lighting** | Baked GI + probes + post FX stack. | Roblox lighting (Future/ShadowMap) + Atmosphere + Bloom/DoF effects, tuned warm-pastel. |
| **Shaders** | Custom SSS + animated holographic Mythic shader. | Approximate via texture + emissive + scrolling UV / animated decals for holo. |
| **Particles / FX** | Full particle stack within mobile budget. | `ParticleEmitter` equivalents; simplify counts; reuse palette. |
| **UI** | Native UI toolkit, full motion tokens. | `ScreenGui`/`Frame` with `UICorner` (match radii), tweened via `TweenService`. |
| **Identity rule** | — | **Both platforms must keep the same palette, shapes, and "soft & squeezable" silhouette**; Roblox may reduce fidelity but never break the look. |

Defer texel budgets, poly counts, LODs, and material graphs to the respective platform/tech-art documents. The non-negotiable across both: **the palette (§3), shape language (§4), and the Satisfying Checklist (§12).**

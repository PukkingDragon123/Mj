# 18 · Audio Design

> **Squishy.co** — *Build the world's squishiest empire.*
> Cozy 3D isometric idle tycoon · Mobile (iOS/Android) primary + parallel Roblox edition.

Audio is a **core pillar of "satisfying"**, not a garnish. The squishy-toy fantasy is inherently **ASMR**: foam squishes, scent puffs, tape rips, gentle ka-chings. This document defines music direction, the SFX/ASMR catalog, mix strategy, haptics pairing, accessibility, and implementation. It aligns with the Satisfying Checklist (`10-art-direction.md §12`) and the feedback patterns in `11-ui-ux-design.md §5`.

**Audio thesis:** *every sound should feel soft, rounded, and tactile* — the sonic equivalent of the "soft & squeezable" visual rule. No harsh transients, no alarm tones, no fatigue. The game should be a pleasure to leave running in the background, and individual moments (especially "The Squish") should be **screen-record-shareable** ASMR clips.

---

## 1. Music Direction

**Genre:** cozy **lo-fi × kawaii** — warm Rhodes/electric piano, soft pads, plucky marimba/glockenspiel, light brushed/boom-bap or shaker percussion, mellow sub-bass, vinyl crackle, gentle ukulele/kalimba accents. Major/lydian, relaxed tempo, no tension. Think "study-with-me lo-fi" meets Animal Crossing.

| Parameter | Target |
| --- | --- |
| **Tempo** | 72–96 BPM, gentle groove; never urgent. |
| **Key / mood** | Major / lydian, warm, hopeful, low tension. |
| **Instrumentation** | Rhodes, soft synth pads, marimba/glockenspiel, ukulele/kalimba, brushed drums/shaker, sub-bass, vinyl crackle texture. |
| **Loudness** | Music bed mastered quiet (~ -16 LUFS integrated) so SFX/ASMR sit on top clearly. |
| **Loopability** | Seamless loops, no obvious seams; long enough (2–4 min/loop) to avoid repetition fatigue. |

### 1.1 Adaptive Layered Stems

The score is **horizontally + vertically adaptive**. A single base bed grows in layers as the player progresses through the 7 stages, so the music *visibly rewards growth* without hard track-switches.

```
 STAGE →   1 Garage   2 Studio   3 Indie   4 Whse   5 Tower   6 MegaHQ   7 Global
 ─────────────────────────────────────────────────────────────────────────────
 Stem A  [ Rhodes + crackle ]──────────────────────────────────────────────────►  (always)
 Stem B          [ + soft pad / ukulele ]──────────────────────────────────────►
 Stem C                   [ + marimba/glockenspiel melody ]─────────────────────►
 Stem D                            [ + brushed drums + shaker groove ]───────────►
 Stem E                                       [ + sub-bass + counter-melody ]────►
 Stem F                                                  [ + lush strings/choir pad, fuller mix ]►
```

- **Vertical adaptation:** stems fade in/out on stage-up (smooth ~2 s crossfade), on a beat boundary, so progression *feels* musical and momentous.
- **Trend layer:** the active trend can swap a "color" stem (e.g., Oceancore = watery marimba/chimes; Galaxy Night = dreamy synth shimmer) without breaking the bed.
- **Idle vs active:** when the player is actively tapping/managing, a subtle groove/percussion layer can lift; when idle, the bed mellows. Always gentle.

### 1.2 Stingers & Cues

| Cue | Description | Trigger |
| --- | --- | --- |
| **Trend stinger** | Bright, sparkly 2–3 s motif (chimes + uplift), themed to the trend, that drops *in key & in time* over the bed. | Trend rises/peaks on Trend Radar. |
| **Prestige fanfare** | Warm, triumphant but cozy "level-complete" flourish (rising marimba + choir "ah" + sparkle) for **"Rebrand & Go Viral"**; pairs with full-screen confetti. | Prestige confirmed. |
| **Stage-up sting** | Short uplifting chord + sparkle as a new stem layer enters. | Advance to next of 7 stages. |
| **Unlock jingle** | Tiny 1 s positive motif for new station / squishy / feature. | First unlock of a thing. |
| **Daily / welcome-back** | Soft "good to see you" chime under the mascot wave. | Welcome-Back modal. |

### 1.3 Mute-Friendly

The game is **fully enjoyable on mute** (many players play silently). Audio *enhances* but never *gates* information — every audio cue has a visual twin (`11-ui-ux-design.md §7`). Music and SFX have **independent sliders** + a master mute (§3, §4). Respects OS silent switch and ducks fully for other apps' audio/calls.

---

## 2. SFX & ASMR Catalog

All SFX are **soft, rounded, and tactile** — recorded/synthesized foley with a plush character. No clicks, no beeps, no harsh transients. Each gets subtle pitch/volume **randomization** (±2 semitones, ±2 dB) to avoid machine-gun repetition, and an **ascending pitch ladder** on rapid repeats (combos, batch sells) for a satisfying crescendo.

### 2.1 Production Line — Per Machine (ASMR core)

The 6 stations each own a signature ASMR loop/one-shot, synced to their animation & VFX (`10-art-direction.md §7.1, §9`):

| # | Station | Sound (ASMR character) | Type |
| --- | --- | --- | --- |
| 1 | **Foam Mixer** | Wet airy **squish + foamy bubbling/whir**, soft sloshing | Loop while working + plop one-shot per unit |
| 2 | **Shape Press** | Pillowy **"k-thump" stamp** — soft pneumatic press + cushioned impact | One-shot per stamp |
| 3 | **Paint Station** | Gentle aerosol **spray "psshh"**, soft and short, faint mist tail | Loop/one-shot per pass |
| 4 | **Scent Machine** | Airy **"poof" puff** + tiny sparkle shimmer, cozy aromatic *whoomf* | One-shot per puff |
| 5 | **Packaging Machine** | Satisfying **tape "zzzip" rip** + soft box-fold crinkle + "✓" seal click (soft) | One-shot per package |
| 6 | **Shipping Dock** | Warm **"ka-ching!"** + box whoosh sliding off + cheerful truck *toot* | One-shot per shipment |

- Loops are **layered by line speed** — faster stations = denser, slightly higher-pitched loop, reinforcing the bottleneck read sonically (slowest = sparser/lower).
- Station loops are spatialized lightly (pan by on-screen position) and sit *below* music until the player focuses a station.

### 2.2 Interactions & UI

| Interaction | Sound | Notes |
| --- | --- | --- |
| **Tap (generic)** | Soft rounded "boop" / muted pluck | Light, low-fatigue; pairs with light haptic. |
| **Button press/release** | Squish-down + spring "pop" up | Matches `motion.tap` squash. |
| **Upgrade purchase** | Rising "level-up" pluck + sparkle ding | Pairs with number tween + medium haptic. |
| **Collect / coin** | Soft coin "ting"; **ascending ladder** on multiples | Crescendos on batch (caps to avoid harsh). |
| **Batch sell** | Cascade of coin tings → "ka-ching" crescendo at dock | Volume/density scales with batch size (capped). `11-ui-ux §5`. |
| **"The Squish" deform** | **Signature wet squish + spring boing**, combo pitch-up | The hero ASMR sound; shareable; success haptic on combo. |
| **Capsule open** | Crank ratchet → capsule wobble rattle → **crack** → rarity reveal flourish | Reveal flourish scales by rarity (see below). |
| **Trend pill / radar** | Soft radar "ping" + shimmer | Gentle, themed to trend. |
| **Tab / nav switch** | Light "swish" + soft tab boop | Quick, unobtrusive. |
| **Toast appear** | Tiny chime | Matches `motion.toast`. |
| **Error / unaffordable** | **Soft "bonk"/muted wobble** (never a buzzer) | Friendly, paired with gentle shake + soft haptic tick. |
| **Employee emote** | Tiny species-flavored chirp (sparingly) | Hamster squeak, frog "ribbit", etc.; rare, cute. |

### 2.3 Rarity Reveal Flourishes (Capsule / new squishy)

Reveal audio **escalates with rarity**, mirroring the visual celebration (`10-art-direction.md §3.2`):

| Rarity | Reveal sound |
| --- | --- |
| **Common** | Soft single pop. |
| **Uncommon** | Pop + small chime. |
| **Rare** | Chime + short sparkle arpeggio. |
| **Epic** | Sparkle arpeggio + soft "wow" swell. |
| **Legendary** | Gold shimmer sweep + rising fanfare + crowd "ooh". |
| **Mythic / Secret** | Full **holographic chime cascade + choir "ah" + confetti whoosh** (the biggest non-prestige moment). |

### 2.4 Ambience

Per-stage ambient beds (low, looping, cozy) under the music: Garage = faint room tone + distant birds + occasional gentle rain option; Studio/Indie = soft room hum + light machinery; Warehouse = airy space + soft forklift beeps (cute, soft); Tower/MegaHQ = gentle office ambience + plush activity; Global = soft wind + airy "world" pad. Ambience is subtle and always optional/duckable.

---

## 3. Mix Priorities & Ducking

A clear priority order keeps the mix readable and never harsh:

```
PRIORITY (high → low)
 1. Reward / celebration stingers  (prestige, Mythic, big payoffs)
 2. "The Squish" + direct tap feedback   ← player's own touch always audible
 3. UI feedback (upgrade, collect, error)
 4. Production line ASMR (focused station louder)
 5. Music bed
 6. Ambience
```

| Rule | Behavior |
| --- | --- |
| **Reward ducking** | On celebration/prestige stingers, duck music & line SFX ~ -6 dB for ~0.8 s so the payoff lands clean, then restore. |
| **Focus ducking** | Tapping/focusing a station lifts that station's loop and slightly ducks others + music. |
| **Tap priority** | Direct touch sounds (tap, "The Squish") are never masked — they sit above the bed always. |
| **Batch limiter** | Coin/sell cascades pass through a soft limiter + voice cap so big batches crescendo pleasantly instead of clipping. |
| **Voice management** | Cap concurrent SFX voices (mobile: ~24–32); steal oldest/lowest-priority; coalesce identical sounds within a short window. |
| **Loudness** | Music ~ -16 LUFS bed; peaks managed by a gentle master limiter (no hard clipping, no fatigue). |
| **No alarms** | Nothing in the spec is a harsh buzzer/alarm; the harshest negative is a soft "bonk". |

---

## 4. Haptics Pairing

Audio and haptics fire together for tri-modal feedback (`11-ui-ux-design.md §5, §7`). All haptics are toggleable.

| Event | Haptic | Paired audio |
| --- | --- | --- |
| Generic tap | Light tick | Soft boop |
| Button press | Light tick (down + up) | Squish/pop |
| Upgrade / purchase | Medium impact | Level-up pluck |
| Collect / coin | Light ticks (laddered) | Coin tings |
| **"The Squish"** | Soft impact + combo build | Wet squish + boing |
| Big reward / Mythic / prestige | Success pattern (rolling) | Fanfare / holographic cascade |
| Error / unaffordable | Single soft tick (never buzzy) | Soft "bonk" |

Haptics use OS soft impact styles (iOS `UIImpactFeedbackGenerator` soft/light, Android `VibrationEffect` low-amplitude). Never a long buzz; matches the "nothing feels harsh" rule. (Roblox haptics: gamepad/`HapticService` where available; gracefully absent on touch web.)

---

## 5. Accessibility

| Area | Implementation |
| --- | --- |
| **Independent sliders** | Separate **Music** and **SFX** volume sliders + a **Master mute**, in Settings (`11-ui-ux-design.md §2/§7`). Persisted. |
| **Audio independence** | No information conveyed by sound alone — every audio cue has a visual twin (toast, badge, counter, glow). Fully playable on mute. |
| **Subtitles / cue captions** | Optional "sound captions" toggle surfaces *important* non-musical cues as brief on-screen text/icon (e.g., "✓ Shipped — ka-ching", "🔥 Trend rising", "✦ Mythic!"). Aimed at deaf/HoH players; off by default. |
| **Reduced audio / sensory** | A "calm audio" option lowers ambience and disables pitch-laddered cascades' top end for noise-sensitive players; pairs with reduced-motion. |
| **Haptics toggle** | Fully on/off (default on, light); independent of audio. |
| **OS respect** | Honors silent switch, ducks for calls/other media, pauses on background, resumes gently. |

---

## 6. Implementation Notes

### 6.1 Engines

| Platform | Approach |
| --- | --- |
| **Mobile (Unity primary)** | **FMOD or Wwise** middleware preferred for adaptive layered stems, parameter-driven mixing, ducking, and voice management; **Unity built-in Audio Mixer** as a lighter fallback (mixer groups + snapshots for ducking). Adaptive music driven by a `stageLayer` / `trendLayer` / `activity` parameter set. |
| **Roblox edition** | `SoundService` + **`SoundGroups`** mirroring the mix bus structure (Music / SFX / UI / Ambience / Reward), with per-group `Volume`. Adaptive layers = parallel looped `Sound` objects crossfaded via `TweenService`. Stingers via one-shot `Sound`. No middleware — keep it lean. |

### 6.2 Mix Bus Structure (both platforms mirror this)

```
            ┌──────────── MASTER (limiter, master mute) ───────────┐
            │            │            │            │               │
        [ MUSIC ]   [ LINE SFX ]  [ UI SFX ]  [ AMBIENCE ]   [ REWARD/STINGER ]
        sliders      (ducked by    (ducked     (low, opt.)    (ducks others -6dB,
        (player)      reward &      slightly                   highest priority)
                      focus)        by reward)
```

- `Music` and `SFX` user sliders map to bus volumes; UI/Line/Ambience/Reward all parent under the SFX-side for the single "SFX" slider, with internal balance fixed by design.
- Ducking = sidechain/snapshot triggered by the Reward bus and by station-focus events.

### 6.3 File / Format Budget

| Asset class | Format (mobile) | Notes |
| --- | --- | --- |
| **Music stems** | Compressed (Vorbis/AAC ~128–160 kbps), streamed | 6 stems × loop; stream from disk, don't fully decompress in RAM. |
| **Stingers / fanfares** | Compressed, preloaded | Short; load in memory for zero-latency. |
| **SFX / ASMR one-shots & loops** | Short → uncompressed/ADPCM in memory; longer loops compressed | Low latency for taps & "The Squish". |
| **Ambience** | Compressed, streamed | Long loops. |
| **Total audio budget** | **≈ 25–40 MB** packaged (mobile); Roblox uploads as individual assets | Keep tight for download size; reuse/randomize over adding more files. |
| **Sample rate** | 44.1 kHz, mono for most SFX (stereo for music/ambience) | Mono SFX saves space and pans fine in the iso view. |

### 6.4 Authoring & Naming

- Naming convention: `sfx_line_<station>_<state>`, `sfx_ui_<action>`, `mus_stem_<letter>`, `sting_<event>`, `amb_<stage>`. Consistent across both platforms for parity.
- Build SFX from a small **plush foley palette** (foam, silicone, cloth, soft mallet, chimes) so the whole game sounds like one cohesive material.
- All loops authored seamless; all one-shots trimmed to zero-latency starts.

### 6.5 Reinforcing "Satisfying" & Shareable ASMR

- The **ASMR identity** (squishes, puffs, tape rips, ka-chings) is a deliberate marketing asset: "The Squish" and the production line are tuned to sound **great in a screen recording** for Squishygram / TikTok-style shares (`11-ui-ux-design.md §4.9`).
- Hero shareable moments: **"The Squish"** combo cascade, a satisfying **batch-sell ka-ching crescendo**, **capsule Mythic reveal**, and the **prestige fanfare**. These are mixed to be the loudest, cleanest, most "post-worthy" sounds in the game.
- Every interaction having a soft, rounded, tweened-and-pitched audio response is what makes the game *feel* satisfying — audio is the third leg (with visual juice and haptics) of the tri-modal feedback that defines Squishy.co's cozy, tactile soul.

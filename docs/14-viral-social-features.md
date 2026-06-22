# 14 · Viral & Social Features

> *"Every squishy is a little video waiting to happen. #squishyco"*

---

## 14.1 · Thesis: Squishy.co Is Viral-Native

Squishy.co isn't a game with a "share button" bolted on — it is **designed from the squish up to be filmed, shared, and spread.** The core fantasy (building a *viral* squishy-toy company) is mirrored by the game's own growth engine: the things that are fun to do are also the things that are irresistible to post.

Two virality surfaces, one philosophy:

| Surface | How it spreads |
|---|---|
| 📱 **Mobile (TikTok / Shorts / Reels)** | Juicy, ASMR-satisfying clips of "The Squish", conveyor lines, and Mythic pulls — one-tap recordable, auto-watermarked `#squishyco`. |
| 🟦 **Roblox** | Social-graph spread: group joins, shoutout boards, server invites, badges (technical detail in `15-roblox-implementation.md`). |

The art direction — pastel kawaii, springy physics, chunky readable shapes — is a deliberate **shareability multiplier**: it reads instantly on a small screen, loops cleanly, and is endlessly screenshot-cute.

---

## 14.2 · "The Squish" — The Hero Shareable Moment

"The Squish" is the tap-to-deform minigame, and it is engineered to be **the** clip people post.

### Why it's juicy

| Ingredient | Detail |
|---|---|
| 🫧 **Spring physics** | Squishies deform, wobble, and bounce back with satisfying, slightly-overshooting springs. |
| 🔊 **ASMR audio** | Layered squish/pop/squeak SFX tuned for headphones; soft, oddly-satisfying mixing. |
| ✨ **Particle payoff** | Sparkles, hearts, and pastel poofs on big squishes; rarity-tinted FX. |
| 👆 **Tap & hold** | Tap to bop, hold to deform deeply and release for a springy snap-back. |
| 🌈 **Combo feedback** | Rhythmic squish combos build a "satisfy meter" with escalating sparkle. |

### One-Tap "Record & Share"

A floating 🎬 button during "The Squish":

1. Tap → captures a **clean, UI-minimal** clip (HUD auto-hidden, just the squishy + FX).
2. Auto-applies a tasteful **`#squishyco` watermark** (corner, non-intrusive).
3. Offers **Share** to native sheet (TikTok / Shorts / Reels / save to camera roll).
4. Optional cute end-card with the player's factory name ("Made at Mochi's Squishies 💕").

> Goal: the gap between *"that felt amazing"* and *"that's posted"* is **one tap**.

---

## 14.3 · Squishygram 📸 — In-Game Social Feed & Photo Mode

Squishygram is the in-game social network: part **photo studio**, part **feed**, part soft Follower economy.

### Photo Mode (studio)

- 🏭 **Pose & decorate** your factory and squishy display shelves; arrange your kawaii employees (Hamster, Frog, Otter, Panda, Fox, Capybara).
- 🎨 **Filters & stickers** (pastel grades, trend stickers, frames) — many earned via events/Capsules.
- 📐 Free-cam, depth-of-field, tilt, and zoom for that isometric-diorama look.

### The Feed

| Feature | Detail |
|---|---|
| ❤️ **In-game Likes** | Posts earn Likes from friends & the community. |
| 📈 **Likes → Follower trickle** | Likes convert to a small, capped 📈 Follower trickle (social meta — **Followers remain unpurchasable**, protecting leaderboards). |
| 👥 **Follow friends** | See friends' factories & posts; mutual follows unlock visiting (§14.8). |
| 🌟 **Weekly Featured Posts** | Editorial/algorithmic spotlight of the cutest builds; featured players get a badge + Capsules. |
| 🏷️ **Trend tie-in** | Posting on-trend (e.g. an Oceancore diorama during Oceancore Month) boosts visibility. |

> Squishygram turns *self-expression* (cosmetics from `12-monetization.md`) into *reach*, which loops back into both retention and external sharing.

---

## 14.4 · Satisfying-By-Design Capture

Beyond "The Squish," the whole game is framed as recordable.

| Recordable moment | Why it's clip-worthy |
|---|---|
| 🏭 **Full conveyor line** | The complete "one squishy: start → mold → squish → box → sale 💰" sequence is choreographed to be a satisfying loop — perfect for time-lapse posts. |
| ✨ **Mythic / Secret pulls** | Capsule Machine Mythic pulls get a dramatic holographic reveal, framed for reaction clips ("I PULLED THE SECRET ONE"). |
| 🌍 **Stage-up reveals** | Advancing a Stage (Garage → … → Global Distribution Network) plays a celebratory transformation. |
| 🔄 **Rebrand & Go Viral** | The prestige animation is a spectacle worth posting. |

### Built-in Clip / Replay Exporter

- ⏪ **"Save last 15s"** button — the game continuously buffers the last 15 seconds of gameplay; one tap exports it.
- 🧼 Exports are **clean** (HUD-minimized) and watermarked `#squishyco`.
- 🖼️ Also supports still **screenshots** with auto-framing.
- Works for any moment: a big sale streak, a lucky pull, a finished diorama.

---

## 14.5 · The Trend System as Meta-Virality

The Trend Radar is the bridge between the game and **real internet culture**.

- 🪞 **In-game trends echo real ones.** Blobfish Week, Butter Craze, Mochi Madness, Frog Summer — these *feel* like the actual internet, so the game reads as "plugged in."
- 📡 **Live-ops mapping.** When a squishy/cute trend pops off on real TikTok, live-ops can spin up a matching **Trend Race** (48h) in-game — the game reacts to culture in near-real-time.
- 🔁 **Two-way loop.** Real trend → in-game event → players post their on-trend factories → those posts feed the real trend → `#squishyco` rides the wave.

> This makes Squishy.co feel *alive and current*, and gives creators a constant, timely reason to make content. (Calendar mechanics in `13-live-events-and-retention.md`.)

---

## 14.6 · UGC Squishy Designer

Players become creators by designing their own squishies.

### Designer

| Axis | Options |
|---|---|
| 🔷 **Shape** | Blob, animal, food, geometric, mochi, plush — morphable base meshes. |
| 🎨 **Color / gradient** | Full pastel palette, two-tone gradients, holographic finish. |
| 😊 **Face** | Kawaii eyes, blush, mouth presets + placement. |
| 🌀 **Pattern** | Stars, dots, swirls, trend stickers, decals. |

*Designs are **cosmetic** display squishies — they express style, not power, keeping the fairness rules intact.*

### Share & Discover

- 🔗 **Share Code** — every design generates a short import code (e.g. `SQSH-7K2P-MOCHI`).
- 📥 **Import & Rate** — others paste the code to load it and give ⭐ ratings.
- 🏆 **Community Featured / Canonized** — top-rated, brand-safe designs can be spotlighted weekly and, occasionally, **canonized** into official rotation (designer credited + rewarded with Gems/Capsules + a creator badge).

> ⚠️ **Moderation:** all UGC (designs, names, codes, Squishygram posts) passes automated text/image filters + report tooling. Canonization is human-reviewed. Roblox UGC additionally follows platform moderation (see `15-roblox-implementation.md`).

---

## 14.7 · Referral / Invite System

| Mechanic | Detail |
|---|---|
| 🔗 **Share code** | Each player has a unique invite code/link. |
| 🎁 **Mutual reward** | New player joins via code → **both** get rewards (*example: inviter 200 💎 + 3 🥚, invitee 150 💎 + Starter Capsule*). |
| 🪜 **Milestones** | Invite 1 / 3 / 5 / 10 friends → escalating cosmetics, Gems, and an exclusive "Squish Influencer" cosmetic set. |
| 🛡️ **Anti-abuse** | Rewards gated on the invitee reaching a light play milestone (e.g. Stage 2) to deter fraud; rewards are cosmetics/Gems/Capsules only (never Followers/SK). |

---

## 14.8 · Friends, Visiting, Gifting & Co-op

The cozy social layer that makes the world feel inhabited.

| Feature | Detail |
|---|---|
| 👥 **Friends** | Add via code, Squishygram follow, or platform friends. |
| 🏠 **Visit factories** | Tour a friend's decorated factory & shelves; leave a 💕 or sticker; daily visit reward. |
| 🎁 **Gifting** | Send friends 🥚 Capsules and 💰 Coins (free, daily-capped, wholesome). **No power-gifting** — keeps balance clean. |
| 🌍 **Co-op Community Goals** | Friends + the wider server contribute to shared targets for server-wide unlocks (ties into `13`). |
| 🏆 **Async leaderboards** | Compete on sales / Followers (friends & global). Followers & SK unpurchasable → boards stay honest. |

---

## 14.9 · Roblox-Specific Virality

Roblox spreads through its social graph; Squishy.co leans in. *(Features listed here; technical implementation deferred to `15-roblox-implementation.md`.)*

| Feature | What it does |
|---|---|
| 👥 **Group join rewards** | Join the official Roblox group → in-game cosmetic + Capsules. |
| 📣 **Shoutout / Like boards** | In-experience boards rewarding likes/favorites of the experience. |
| 🔁 **Server-invite rewards** | Invite friends to your server → both rewarded. |
| 🏅 **Badges** | Roblox badges for milestones (first squishy, first Mythic, Stage-ups) — shareable on profiles. |
| 📤 **"Share this server"** | Native server-share prompts at celebratory moments. |
| 👕 **Avatar cosmetics** | Squishy-themed avatar items (UGC, brand-safe) extend the brand across Roblox. |

---

## 14.10 · Creator / Influencer Program

Turning players and creators into a sustainable acquisition channel.

| Pillar | Detail |
|---|---|
| 🎟️ **Creator Codes** | Approved creators get a code; supporters who use it grant the creator a (non-power) reward share; users get a small bonus (Gems/Capsules). |
| 🌟 **In-game Creator Spotlight** | A rotating "Featured Creator" diorama + Squishygram highlight inside the game. |
| 🎒 **Asset / Clip Kit** | Downloadable kit: logos, `#squishyco` overlays, B-roll of "The Squish" & conveyor lines, brand-safe music, thumbnail templates — lowers the effort to make great content. |
| 🏷️ **Hashtag strategy** | `#squishyco` is the canonical tag (auto-watermarked on all in-app captures); seasonal sub-tags (e.g. `#FrogSummer`) tie creator content to live events. |
| 🤝 **Brand-safe always** | All creator features respect the Everyone/9+ rating and ethical positioning. |

### Why the art direction maximizes shareability

- 🎨 **Reads on a tiny screen:** chunky pastel shapes, high contrast, clear silhouettes.
- 🔁 **Loops cleanly:** springy physics and conveyor cycles make perfect seamless clips.
- 😍 **Screenshot-cute everywhere:** every frame is wallpaper-worthy → organic image sharing.
- 🧠 **Meme-aware:** lightly playful tone invites captions, duets, and remixes.

---

## 14.11 · The Virality Flywheel (Summary)

```
            ┌──────────────────────────────────────────┐
            ▼                                          │
   Play "The Squish" / build a cute factory            │
            │                                          │
            ▼                                          │
   One-tap Record & Share  ──►  Post to TikTok/Shorts  │
            │                         │                │
            ▼                         ▼                │
   Squishygram likes → 📈      #squishyco reaches      │
   Follower trickle            new players             │
            │                         │                │
            ▼                         ▼                │
   Referral / Creator Code  ──►  New players join  ────┘
            │
            ▼
   Trends echo real culture → always timely → repeat
```

Every loop is **free user acquisition** powered by *delight*, reinforcing the ethical monetization model: we grow by being shareable and fair, not by being predatory.

---

*See also: `12-monetization.md` (cosmetics = self-expression = shareable), `13-live-events-and-retention.md` (trends & events as content fuel), `15-roblox-implementation.md` (Roblox virality & UGC technical detail).*

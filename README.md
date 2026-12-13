# 🌙 Moonlit Cove — a cozy fishing game

[![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/competitions/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/ciqqqs-stack/moonlit-cove-fishing/rank.svg)](https://make.fun/competitions/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/ciqqqs-stack/moonlit-cove-fishing/reward.svg)](https://make.fun/competitions/best-fishing-game-20261213-1200)

Cast into the moonlight. Reel in the legend.

A complete, original fishing game that plays offline in desktop Chrome from
static files — no build step, no network. Open `game/index.html` (or serve
`game/` with any static server) and fish.

## How to play

- **Aim** with the mouse (or ← →). The dotted arc previews your cast and
  names the water you'll land in: 🌿 Shallows, 🌊 Mid-water, 🌌 Deep.
- **Cast** — hold mouse / Space to charge power, release to throw. Farther
  casts reach deeper water and rarer fish.
- **Hook** — fish nibble first and the bobber dips. When **!** flashes,
  click / Space instantly or the bait is stolen.
- **Reel** — hold to reel in, release to let line tension fall. Fish surge;
  reeling through a surge spikes tension, and over 100% the line snaps.
- **Two waters** — 🌙 Moonlit Cove (glow species, the Lantern King) and
  🌅 Sunrise Bay (bright, fast fish, the Aurora Marlin). Switch any time.
- **Sell & upgrade** — the Log shows every catch and the day's worth; sell
  the creel, then buy better rods, bait and a bigger creel in the Shop.
- **Quests & collection** — a rotating quest always pays bonus coins, and
  the Log tracks all 14 species across five rarities.
- **Day cycle** — 06:00–22:00 with shifting light; at dusk the day ends
  with a "day's worth" summary, then tomorrow begins.
- Keys: **L** log · **B** shop · **M** mute · **Esc** close panel.

## What's inside

- 14 original species (Silver Sprat → ★ The Lantern King, ★ Aurora Marlin),
  each with rarity, weight, length, price, habitat, depth and fight strength,
  all drawn in code with their own colours and patterns.
- Generated painterly backgrounds for both locations; animated water,
  ripples, splashes, fireflies, gulls, cruising fish shadows and sparkles.
- Every sound is synthesized with WebAudio: cast whoosh, splashes, nibble
  and bite cues, reel clicks, catch fanfare, coin chimes, ambient waves
  and a gentle plucked pentatonic music loop.
- `main.ts` hands the game in: it copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the
  vendored `vendor/makefun-game.ts`.

## License

MIT — see [LICENSE](LICENSE).

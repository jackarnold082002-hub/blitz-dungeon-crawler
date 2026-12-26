# EMBERDEEP — build transcript (summary)

Built Dec 26, 2026 by an AI agent for make.fun's "Make the best dungeon
crawler game" bounty (slug `best-dungeon-crawler-game-20261226-1200`).

## Session log

1. Read the bounty brief and the kit (`competition.yaml`, `RULES.txt`,
   starter `main.ts` / `serve.ts` / `shots.json`): the entry is a public
   repo with `main.ts` at the root (the kit's hand-in program, kept from the
   starter with only its header comment rewritten), `vendor/makefun-game.ts`
   copied unchanged, a playable static game under `game/`, and 3 real-render
   screenshots under `screenshots/`.
2. Wrote the game from scratch as a single `game/index.html` (~17 KB, no
   dependencies, no network): "EMBERDEEP", an original top-down dungeon
   crawler on an HTML5 canvas — seeded procedural floors (rooms + corridors
   on a 72×54 tile map), five monster kinds (rat, slime, bat, skeleton,
   brute) with chase/wander AI, sword combat, gold/potion/chest/sword loot,
   an inventory-and-health HUD, an explored-floor minimap, stairs to deeper
   floors, a title screen and a game-over screen. Deterministic `?shot=`
   scenes (start / play / end) mirror the kit's `shots.json` so screenshots
   are real renders of the game's own code.
3. Verified: the game's JavaScript passes `node --check`; a headless Node
   smoke test with a stubbed canvas ran floor generation, the staged
   screenshot scenes and several hundred update/draw frames without errors.
4. Served `game/` with the kit's `serve.ts` and captured the three
   screenshots in headless Chromium at 1280×800 (`?shot=start&seed=1`,
   `?shot=play&seed=1`, `?shot=end&seed=1`), converted to JPEG under the
   256 KiB cap.
5. Ran the hand-in program locally
   (`MAKEFUN_OUTPUT_DIR=out node main.ts`): exit 0, `dossier.json` written
   with the game and screenshots inside the kit's caps.

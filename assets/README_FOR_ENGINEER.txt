ZIG PLAY — ENGINEER ASSET DELIVERY
===================================

This folder follows the exact filenames and format requirements in the three uploaded CSV asset lists.

FILES
Background:
- bg_sky.png — 800x600 sunset sky layer
- bg_city_far.png — 800x600 transparent distant skyline layer
- bg_city_near.png — 800x600 transparent foreground/neon ruin layer

Character and gameplay:
- player.png — transparent player sprite, rendered from the previously supplied runner SVG
- coin.png — 64x64 transparent gold ZIG-style coin
- spikes.png — transparent spike hazard
- saw_blade.png — transparent 128x128 saw/gear hazard
- platform_tile.png — 128x64 metallic tile

UI and effects:
- ui_coin_icon.png — 32x32 coin icon
- ui_giftbox.png — transparent gift-box icon
- ghost_runner.png — player sprite at 20% opacity
- particle_dust.png — 16x16 dust particle
- particle_shard.png — 8x8 blue/orange break shard

IMPORTANT
- This delivery matches the uploaded CSV filenames and intended roles.
- Assets are reconstructed pixel-art interpretations guided by the supplied game screenshot and the CSV descriptions; they are not exact original source files extracted from the game.
- The coin mark is a ZIG-inspired approximation. Replace/approve against the official production logo before release.
- For crisp rendering, use nearest-neighbour texture filtering.
- bg_city_far.png and bg_city_near.png are separate transparent parallax layers; stack them over bg_sky.png.

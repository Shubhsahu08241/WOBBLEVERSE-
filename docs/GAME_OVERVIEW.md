# Wobbleverse — Core Game Overview

## Project status
Planning only. Wobbleverse is a provisional working title, not yet owner-approved. Do not create game code or final art until the owner explicitly asks.

## Core vision
An original, funny multiplayer party game with rounded, slightly chubby 3D cartoon characters, polished colorful environments, expressive animations, playful physics, and easy-to-understand competitive modes.

## Platforms
- Android
- PC

## Main modes
1. Knockout
2. Imposter

The earlier floating-island resource / BedWars-style mode is not part of the current plan.

## Knockout mode
- Minimum 2 and maximum 10 players per room.
- Room admin chooses player count and number of rounds.
- Players share an arena, with floating-island layouts among the planned map styles.
- Funny items spawn around the map; players pick them up and use them to knock opponents off.
- A player who gets knocked out is eliminated for that round. Players may pick up a knocked-out opponent and throw them off the arena as a funny finishing interaction.
- Last player standing wins the round.
- Score/placement system records results across rounds.
- Multiple maps are planned.
- The admin/room creator controls room settings.
- Giant versions are handled by a chance modifier on normal items, not by separate Giant-only item entries.
- Aircraft replaces Rainbow Rocket: ride around the map, launch one missile, then aircraft automatically returns.

## Imposter mode
- Up to 15 players.
- Role categories: Innocent, Imposter, Neutral.
- Innocents complete tasks and identify the Imposter team.
- Innocents can win by completing all required tasks or by correctly identifying/eliminating the Imposter team through voting.
- Imposters try to eliminate the Innocent team while avoiding identification.
- Neutral roles have their own independent win objectives.
- A meeting can be called by pressing the button near the meeting table.
- A proposed 31-role catalogue is awaiting owner ratings. See `GAME_MODES/ROLE_VOTING_CATALOGUE.md`.

## Characters
- Many selectable characters, including free characters and unlockable characters.
- Rounded, slightly chubby, expressive 3D cartoon style.
- Pre-match selection uses the first user-provided reference screenshot as the visual direction.
- Locked characters should still be visible in the selection lineup.
- A separate character collection/library uses card-style presentation inspired by the second screenshot.
- Players can collect characters and view owned/unlocked characters in a character book.

## Animations and progression
- Players can choose unlocked victory animations/emotes.
- Special Imposter elimination animations can be collected and selected.
- XP, levels, character unlocks, outfits, emotes, and trophies are planned.
- Details of unlocks and rewards remain to be finalized.

## Monetization
- The owner has considered free and paid cosmetic content and optional purchase of in-game currency.
- Any future monetization must be fair, transparent, age-appropriate, and must not sell gameplay advantages or make paid random rewards misleading. Final economy is not designed yet.

## Art and quality direction
- High-quality 3D cartoon look, not realistic and not flat 2D.
- Rich but harmonious colors.
- Detailed props, materials, lighting, environments, and character animations.
- Android performance optimization is important alongside PC quality.

## Open decisions
- Final game title and logo.
- Final item list, effects, cooldowns, durations, spawn rates, and Giant chance.
- Final 31-role voting results and role balance.
- Exact map list, room settings, scoring, and progression economy.

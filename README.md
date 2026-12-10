# Wobbleverse

**Provisional working title** for an original funny multiplayer party game.

Wobbleverse is planned as a colorful, high-quality 3D cartoon party game with rounded, slightly chubby characters, expressive animations, playful physics, and two main modes.

## Platforms
- Android
- PC

## Main modes
1. **Knockout** — players share a floating-island / arena space, collect randomly spawning funny items, and try to knock opponents out of the arena. Last player standing wins.
2. **Imposter** — social deduction with Innocent, Imposter, and Neutral role teams/categories. Players complete tasks, identify the Imposter, and use meeting-table buttons to call meetings.

## Knockout mode — current decisions
- Minimum 2 players; maximum 10 players.
- Room admin chooses the player count and round count.
- Items spawn around the arena; players pick them up and use them.
- Knocked-out players can be picked up and thrown off the arena.
- Multiple maps/arena layouts are planned.
- A universal Giant chance system may make a normal weapon/item spawn as a Giant version; no separate Giant weapon catalogue.
- The aircraft item replaces Rainbow Rocket: players can ride it around the map and launch one missile; after launch, the aircraft automatically returns.
- Funny items catalogue and owner voting are in `docs/WEAPONS/FUNNY_ITEMS_CATALOGUE.md`.

## Imposter mode — current decisions
- Up to 15 players.
- Roles include Innocent, Imposter, and Neutral categories.
- Innocents can win by identifying/eliminating the Imposter team through voting or by completing all required tasks.
- Imposters aim to eliminate the Innocent team.
- Neutral roles have their own independent objectives.
- Players can press a meeting button near the meeting table to start a meeting.
- The owner will rate a proposed 31-role catalogue before roles are finalized. See `docs/GAME_MODES/ROLE_VOTING_CATALOGUE.md`.

## Characters and progression
- Rounded, cute, slightly chubby 3D cartoon characters.
- The first user-provided screenshot is the preferred pre-match character-selection lineup reference.
- Owned and locked characters appear in the same selection lineup; a separate collection/library uses character cards.
- Character collection book shows owned/unlocked characters.
- Players can select unlocked victory animations/emotes and special Imposter elimination animations.
- XP, character unlocks, outfits, emotes, and trophies are planned.
- No character designs or final logo have been approved/generated yet.

## Art direction
- Colorful but polished 3D cartoon presentation.
- Detailed materials, expressive faces, appealing small environmental details, and smooth animations.
- The second user-provided screenshot is inspiration for the collection-card/library presentation, not a separate character-selection screen.

## Project structure
- `docs/GAME_MODES/` — mode rules and role catalogue.
- `docs/CHARACTERS/` — character art direction and collection system.
- `docs/WEAPONS/` — funny item and weapon catalogue.
- `docs/PROGRESSION/` — XP, trophies, unlocks, and cosmetics.
- `docs/UI/` — lobby, selection, collection, and results screens.
- `docs/ROADMAP.md` — staged development plan.

## Status
Planning only. No game code or final game assets have been created. The title **Wobbleverse** remains provisional until the owner explicitly approves it. All proposed abilities, timings, and percentages marked as suggestions still need owner approval and gameplay testing.

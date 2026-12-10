# Wobbleverse

**Provisional working title** for an original funny multiplayer party game.

Wobbleverse is planned as a colorful, high-quality 3D cartoon party game with rounded, slightly chubby characters, expressive animations, playful physics, and two main modes.

## Platforms
- Android
- PC

## Main modes
1. **Knockout** — players share a floating-island / arena space, collect randomly spawning funny items, and try to knock opponents out of the arena. Last player standing wins.
2. **Imposter** — social deduction with Innocent/Crewmate, Imposter, and Neutral role categories. Players complete tasks, identify the Imposter, and use meeting-table buttons to call meetings.

## Knockout mode — current decisions
- Minimum 2 players; maximum 10 players.
- Room admin chooses the player count and round count.
- Items spawn around the arena; players pick them up and use them.
- Knocked-out players can be picked up and tossed off the arena as a cartoon interaction.
- Multiple maps/arena layouts are planned.
- A universal Giant chance system may make a normal item spawn as a Giant version; no separate Giant-only catalogue.
- The aircraft item replaces Rainbow Rocket: players can ride it around the map and launch one fictional cartoon projectile; after launch, the aircraft automatically returns.
- Existing funny-items catalogue: `docs/WEAPONS/FUNNY_ITEMS_CATALOGUE.md`.

## Imposter mode — current decisions
- Up to 15 players.
- Three categories: **CREWMATE / INNOCENT**, **IMPOSTER**, and **NEUTRAL**.
- Crewmates complete tasks and use information/meetings to identify the Imposter team.
- Imposters pursue their team objective and do not complete Crewmate tasks.
- Neutral roles have independent objectives and win conditions.
- Players can press a meeting button near the meeting table to start a meeting.
- The supplied image's 48 roles are documented separately in `docs/GAME_MODES/ROLES/`.
- Team counts: 24 Crewmate, 12 Imposter, 12 Neutral. All remain research candidates until owner voting.
- [Open the role research library](docs/GAME_MODES/ROLES/README.md).

## Characters and progression
- Rounded, cute, slightly chubby 3D cartoon characters.
- The first user-provided screenshot is the preferred pre-match character-selection lineup reference.
- Owned and locked characters appear in the same selection lineup; a separate collection/library uses character cards.
- Character collection book shows owned/unlocked characters.
- Players can select unlocked victory animations/emotes and special Imposter elimination animations.
- XP, character unlocks, outfits, emotes, and trophies are planned.
- No final logo has been approved or generated yet. See [repository logo concept](docs/BRANDING/REPOSITORY_LOGO_CONCEPT.md).

## Art direction
- Colorful but polished 3D cartoon presentation.
- Detailed materials, expressive faces, appealing small environmental details, and smooth animations.
- The second user-provided screenshot is inspiration for the collection-card/library presentation, not a separate character-selection screen.

## Project structure
- `docs/GAME_MODES/` — mode rules and role catalogue.
- `docs/GAME_MODES/ROLES/` — 48 role research pages grouped by category.
- `docs/CHARACTERS/` — character art direction and collection system.
- `docs/WEAPONS/` — existing funny-item catalogue (game-only concepts).
- `docs/PROGRESSION/` — XP, trophies, unlocks, and cosmetics.
- `docs/UI/` — lobby, selection, collection, and results screens.
- `docs/BRANDING/` — original repository logo concept.
- `docs/ROADMAP.md` — staged development plan.

## Status
Planning only. No game code or final game assets have been created. The title **Wobbleverse** remains provisional until the owner explicitly approves it. Role abilities, timings, percentages, and win conditions still need owner approval and gameplay testing.
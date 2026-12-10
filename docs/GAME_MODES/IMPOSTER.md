# Mode 2 — Imposter

## Core idea
A social-deduction mode where players receive a hidden category and role, complete tasks where applicable, observe events, discuss suspicions, and vote.

## Players
- Maximum players: 15.
- Exact minimum and category/role distribution are still to be decided.

## Three category system
The owner confirmed exactly three categories: **INNOCENT**, **IMPOSTOR**, and **NEUTRAL**.

### INNOCENT
- Includes the plain Innocent role and special Innocent roles.
- Plain Innocent has no special power and must complete tasks.
- Special Innocent roles have individual powers and follow the Innocent team's task/win objectives.
- Innocents win by completing all required tasks or correctly identifying/eliminating the Impostor side through voting.

### IMPOSTOR
- IMPOSTOR is a category, not a generic special role.
- Special roles inside this category have Impostor powers.
- Impostor-category players do not complete tasks.
- Their objective is to eliminate the Innocent side while avoiding identification.

### NEUTRAL
- NEUTRAL is a category, not a generic special role.
- Roles inside this category have independent objectives and win conditions.
- Neutral roles are neither Innocent nor Impostor.
- Task requirements depend on the individual Neutral role.
- Among Us has no Neutral role alignment in the Wikipedia role summary; Wobbleverse Neutral roles will be original and designed separately.

## Among Us role-count reference (Wikipedia, checked 10 December 2026)
- Crewmate-aligned: 9 role types total — standard Crewmate plus Engineer, Scientist, Guardian Angel, Noisemaker, Tracker, Detective, Judge, and Influencer.
- Impostor-aligned: 4 role types total — standard Impostor plus Shapeshifter, Phantom, and Viper. In Wobbleverse, standard Impostor is the category label, so the three special roles are listed beneath it.
- Neutral: 0 in Among Us.
- Guardian Angel and Influencer are ghost-related roles, not ordinary living roles assigned at the start.

See `ROLE_VOTING_CATALOGUE.md` for the complete source-mapped roster and counting explanation.

## Role reveal screen
At match start, every player sees:
1. "YOUR CATEGORY" and the category name.
2. "YOUR ROLE" and the assigned role name.
3. A short description of the role's power/objective.

Example: Category = INNOCENT; Role = DETECTIVE.
A plain player sees Category = INNOCENT; Role = INNOCENT, with a task-focused description.

## Win conditions
- Innocents win by completing all required tasks, or by correctly identifying/eliminating the Impostor side through voting.
- Impostors win by eliminating the Innocent side according to final match rules.
- Neutral roles win by completing their own role-specific objective.
- Exact tie, disconnect, and simultaneous-win rules remain undecided.

## Meetings
- A meeting table is present.
- A player can press the meeting button near the table to start a meeting.
- Discussion and voting rules, meeting limits, and cooldowns are not finalized.

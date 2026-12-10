# Mode 2 — Imposter

## Core idea
A social-deduction mode where players receive hidden roles, complete tasks, observe events, discuss suspicions, and vote.

## Players
- Maximum players: 15.
- Exact minimum and role distribution are still to be decided.
- Room settings and role availability need further design.

## Main role categories
- **Innocent:** completes tasks and tries to identify the Imposter team.
- **Imposter:** tries to eliminate the Innocent team while avoiding identification.
- **Neutral:** has a separate independent objective and may have a different win condition.

## Win conditions
- Innocents win by completing all required tasks, or by correctly identifying/eliminating the Imposter team through voting.
- Imposters win by eliminating the Innocent team according to the final match rules.
- Neutral roles win by completing their own role-specific objective.
- Exact tie, disconnect, and simultaneous-win rules remain undecided.

## Meetings
- A meeting table is present.
- A player can press the meeting button near the table to start a meeting.
- Discussion and voting rules, meeting limits, and cooldowns are not finalized.

## Roles
The owner asked for a 31-role proposal to rate with:
- 🟢 Keep
- 🟡 Modify
- 🔴 Remove

See `ROLE_VOTING_CATALOGUE.md`. No proposed role should be treated as approved until the owner votes.

## Design principles
- Keep roles understandable and distinct.
- Avoid overlapping abilities unless there is a clear balance reason.
- Special roles should be optional and configurable.
- Do not guarantee that every special role appears in every match.
- Role distribution should account for player count and fairness.

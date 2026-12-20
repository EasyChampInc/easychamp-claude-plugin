---
description: Enter or correct EasyChamp match scores for a matchday; each score is a proposal approved in EasyChamp
argument-hint: "[competition] [date or matchday] [scores]"
---

Enter results in EasyChamp with the `easychamp-manage` connector. Follow the `manage-leagues` skill and its `references/tools.md`. Request: $ARGUMENTS

1. **Find the competition.** `league_management_catalog` with no arguments, match the competition, then call it with that competition `scope` for funding. Ask if the name matches more than one.
2. **Find the fixtures.** `competition__fixtures__list` with `fromDate` and `toDate` around the matchday. In a competition these are UTC dates, and an evening kickoff west of UTC falls on the next UTC day. So set `fromDate` one day before the user's local matchday and `toDate` one day after, then keep only fixtures whose returned kickoff time falls on the matchday. Without dates it only searches from about a week ago, so always pass dates for older games. Follow `nextCursor` until you have every fixture of the day.
3. **Match each score to one fixture.** Pair the user's scores with fixtures by both team names. If a team name is ambiguous, a fixture is missing, or a score has no fixture, list it and ask. Never guess which side is home.
4. **Confirm the list.** Show a table: fixture, home team, away team, score to record, and the current score if one is already recorded (that makes it a correction). Ask the user to confirm before proposing.
5. **Propose each result.** For each fixture, call `competition__fixtures__read` to get its current version, then `competition__results__set` with `fixtureId`, `homeScore`, `awayScore` and `expectedRevision`. Collect every approval link.
6. **Hand over.** Give the user all approval links in one list. Nothing is saved until they approve each one in EasyChamp.
7. **Confirm.** When the user says they approved, call `league_management_proposal_status` for each run `id`. Report which results have a `succeeded` receipt and which do not. Offer to show the updated standings with `competition__standings__read`.

Scores only. Goal scorers, cards and lineups are out of scope for this plugin; the organizer enters them in the EasyChamp console. Do not mark a postponed or cancelled match as played.

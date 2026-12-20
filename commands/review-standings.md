---
description: Review an EasyChamp competition's standings and recent results, and flag fixtures that still need a score
argument-hint: "[competition]"
---

Review standings for an EasyChamp competition. This is read only: propose nothing unless the user asks. Follow the `manage-leagues` skill and its `references/tools.md`. Request: $ARGUMENTS

1. **Find the competition.** Use `league_management_catalog` on `easychamp-manage`. If only `easychamp-league-content` is connected, use `league_content_catalog` there. Pick the funding source from the catalog with the competition `scope`.
2. **Read the standings.** `competition__standings__read`. Follow `nextCursor` until every group is read. Keep the official places, points and qualification marks exactly as returned. Do not recompute the table.
3. **Read recent fixtures.** `competition__fixtures__list` for the last 14 days (`fromDate`, `toDate`). These are UTC dates in a competition, so set `toDate` one day after today and judge "kickoff has passed" from the returned kickoff times. Note matches whose kickoff has passed but have no score.
4. **Report.** For each group: a short table (place, team, played, points and the other columns the result gives), then two or three plain sentences on the top, the qualification places and the bottom. After the tables, list fixtures that look unscored, with date and teams.
5. **Offer next steps.** If fixtures are unscored, offer `/easychamp:enter-results`. If data is incomplete (`complete` is false, or a page was not read), say so.

Never claim a postponed, cancelled or unfinished match was played. If the standings and the fixtures disagree, report both as recorded and do not choose one.

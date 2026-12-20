---
description: Create an EasyChamp competition, add a stage and teams, and generate its round-robin schedule, each step approved in EasyChamp
argument-hint: "[league name] [competition name]"
---

Set up a new EasyChamp competition with the `easychamp-manage` connector. Follow the `manage-leagues` skill and its `references/tools.md`. Request: $ARGUMENTS

Work in this order. Each proposal waits for the organizer's approval in EasyChamp and a `succeeded` receipt from `league_management_proposal_status` before the next step.

1. **Find the league.** Call `league_management_catalog` with no arguments. Match the league the user named. If more than one matches, ask. Then call it with that league `scope` and pick the funding source (ask if there is more than one available).
2. **Collect the facts.** Call `competition__formats__read` on the league for the sport, allowed players per side and stage types. Ask the user for anything missing: competition name, players per side, start and end dates, team names, number of groups, first kickoff as local date and time, IANA timezone, days between rounds, minutes between kickoff slots.
3. **Propose the competition.** `competition__create` with `name`, `playersPerSide` and the dates. Show the approval link. After approval, read the receipt, then find the new competition with `league_management_catalog` or `competition__list`. If you cannot find it, ask the user for the competition link or name in EasyChamp; do not guess an ID.
4. **Propose the stage.** `competition__stages__create` with a League-type `typeId` from step 2 and the round count. Approve, then read its `stageId` and version with `competition__stages__list`.
5. **Teams.** Call `competition__teams__list`. For each missing team that is new to EasyChamp, propose `competition__teams__create`. To enter teams that already exist elsewhere in EasyChamp, tell the user this is a registration and is done in the EasyChamp console. Read `competition__teams__list` again after approval and use only the IDs it returns.
6. **Propose the schedule.** `competition__schedule__generate` with the `stageId`, the stage `expectedRevision` as a string, the groups of team IDs, `startLocal`, `timeZoneId`, `daysBetweenRounds` and `matchSpacingMinutes`. Before you send it, show the user a short summary: groups, team count, first kickoff and timezone. Remind them to check every fixture on the approval page. Schedule generation works only for an empty League stage in football or futsal.
7. **Report.** List what was approved and what is still waiting, with each open approval link.

Do not register existing teams, add players, take payments or publish the competition. Those are done in the EasyChamp console.

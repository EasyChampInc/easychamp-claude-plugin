# EasyChamp connector tools

Generated from the EasyChamp server. A tool name is the registry operation id with `.` replaced by `__`. The server lists only the tools a grant allows, so the live list can be shorter.

## Call shape

Every registry tool takes one object:

```json
{
  "scope": { "kind": "competition", "id": "<id from the catalog>" },
  "arguments": { },
  "fundingSource": { "kind": "pool", "id": "<id from fundingOptions>" }
}
```

- `scope.kind` is `league` or `competition`. `scope.eventId` is optional.
- `fundingSource.kind` is `personal` or `pool`. Copy `source` from an available entry in the catalog's `fundingOptions`.
- Proposal tools also accept `clientRequestId`, pattern `^[A-Za-z0-9_.:-]{8,120}$`. Leave it out for a normal call. The server then derives one from the grant, tool and arguments, so a repeat returns the same proposal.
- No other top-level keys are accepted.
- The result's `structuredContent` holds the data. Management errors carry `structuredContent.error` with `code` and `status`.

## Management connector (`easychamp-manage`, scope `league:manage`)

### Hand-written tools

| Tool | Arguments | Use |
|---|---|---|
| `league_management_catalog` | none, or `{"scope": {...}}` | Without scope: the leagues and competitions you organize (`scopes`, `scopeDetails` with labels). With scope: that context's `operations`, `operationVersions` and `fundingOptions`. |
| `league_management_proposal_status` | `{"runId": "<run id>"}` | Status of a proposal made in this connection, and its verified receipt once approved in EasyChamp. |

### Reads (12)

| Tool | Scope kind | `arguments` | Returns |
|---|---|---|---|
| `league__read` | league | `{}` | League identity and sport |
| `competition__list` | league | `cursor?` (digits), `limit` 1 to 100 (default 30) | Published competitions in the league |
| `competition__read` | league or competition | `id` | Competition details |
| `competition__settings__read` | competition | `{}` | Name, dates, publication, current version, description |
| `competition__formats__read` | league or competition | `{}` | Sport, allowed players per side, stage types |
| `competition__stages__list` | competition | `cursor?`, `limit` | Stages with format, round count and version |
| `competition__teams__list` | competition | `cursor?`, `limit`, `query?` | Teams registered in the competition |
| `competition__fixtures__list` | competition | `cursor?`, `limit` 1 to 100 (default 50), `query?` (opponent name), `fromDate?`, `toDate?` (`YYYY-MM-DD`, UTC dates in a competition) | Fixtures. Without dates it searches from about a week ago onward; pass `fromDate` for older games |
| `competition__fixtures__read` | competition | `id` (fixture id) | One fixture, its teams, score and current version |
| `competition__standings__read` | competition | `cursor?`, `limit` | Official standings, places, points, qualification |
| `competition__media__list` | competition | `fixtureId`, `kind` (`video`, `photos`, `banner`, `stream`, `social`, `source`) | Public media links for one match |
| `site__pages__read` | league | `pageId?`, `skip?`, `blockOffset?`, `theme?` | The league website's pages, drafts and style. Read only |

### Proposals (7)

Each returns a proposal run with `approvalUrl`. Nothing changes until the organizer approves it in EasyChamp.

| Tool | Scope kind | `arguments` | Notes |
|---|---|---|---|
| `competition__create` | league | `name` (1 to 160), `playersPerSide` (1 to 100, from `competition__formats__read`), `startDate?`, `endDate?` (`YYYY-MM-DD`) | Creates an empty private competition. Teams, stages and publication are separate |
| `competition__description__set` | competition | `description` (up to 4000 characters, the whole text), `expectedRevision` (from `competition__settings__read`) | Replaces the description. An empty string clears it |
| `competition__teams__create` | competition | `name` (1 to 160) | Creates a new empty team in the competition's sport. Registration and rosters are not part of it |
| `competition__stages__create` | competition | `name` (1 to 160), `typeId` (stage type from `competition__formats__read`), `roundCount` (1 to 5, default 1) | Creates an empty stage. Scheduling is separate |
| `competition__stages__update` | competition | `stageId`, `expectedRevision` (from `competition__stages__list`), `name?`, `roundCount?` (1 to 5, only while the stage has no matches) | At least one of `name` or `roundCount` |
| `competition__schedule__generate` | competition | `stageId`, `expectedRevision` (string of digits), `groups` (1 to 8, each `{name, teamIds}` with 2 to 16 team IDs from `competition__teams__list`), `startLocal` (`YYYY-MM-DDTHH:mm`, no offset), `timeZoneId` (IANA name), `daysBetweenRounds` (1 to 90), `matchSpacingMinutes` (5 to 720) | Round robin for an empty League stage, football or futsal only. At most 64 teams, each in one group. Never replaces existing fixtures. Ask for the local time and timezone; never infer a timezone from an offset |
| `competition__results__set` | league or competition (use competition) | `fixtureId`, `homeScore` (0 to 999), `awayScore` (0 to 999), `expectedRevision` (from `competition__fixtures__read`) | Records or corrects one final score |

### Left out on purpose

Reads: `competition__leaders__list`, `competition__players__list`, `competition__events__list`, `competition__lineups__read` (players, who may be minors), `competition__registrations__read`, `competition__teams__candidates` (registrations). Writes: team registration and replacement, rosters, lineups, match events, stage advance, kickoff changes, every website write, and everything about money.

## League content connector (`easychamp-league-content`, scope `league:read`)

Read only, for the contexts the user selected at consent. Tools:

- `league_content_catalog`: no arguments, or `{"scope": {...}}`. Lists the granted contexts, then one context's operations and funding.
- Up to 14 reads, depending on the grant: `league__read`, `competition__list`, `competition__read`, `competition__settings__read`, `competition__formats__read`, `competition__stages__list`, `competition__teams__list`, `competition__fixtures__list`, `competition__fixtures__read`, `competition__standings__read`, `competition__media__list`, `competition__leaders__list`, `competition__players__list`, `competition__events__list`.

This plugin does not use `competition__players__list` or build player records. Recorded leaders and match events may appear in a recap when the user asks for one; quote them as recorded.

## Error codes you may see

| Code | Meaning | What to do |
|---|---|---|
| `funding_unavailable` | No eligible personal or pool allowance | Stop; explain the paid requirement |
| `ai_disabled` | AI is turned off for this league or organization | Stop; the organizer changes it in EasyChamp |
| `management_scope_required` | Wrong scope shape: a squad, or a league scope with an `eventId` | Use a plain league or competition scope from the catalog |
| `management_scope_forbidden` | The user does not organize this league or competition | Pick one the catalog lists |
| `cohort_denied` | The management connection is not enabled | The management connector is not live for this account |
| `invalid_arguments` | Wrong tool name or keys | Re-read the catalog schema |
| `proposal_pending` | Proposal still being prepared | Repeat the same call |
| `invalid_token` | Connection ended | Reconnect |
| `rate_limited` | Too many calls, or the daily budget of 200 new proposals per organizer is spent | Wait 60 seconds and retry once. If a new proposal is refused again, stop: the budget resets at the next UTC day |

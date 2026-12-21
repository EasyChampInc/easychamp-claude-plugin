# EasyChamp for Claude

Manage the EasyChamp leagues you organize from a conversation with Claude. Claude reads your leagues, competitions, stages, teams, fixtures and standings. It can also prepare changes: a new competition, a stage, a new team, a round-robin schedule, a score, or a new competition description. Every change is a proposal. Nothing changes in EasyChamp until you open the approval link and approve it in the EasyChamp console.

Not covered: payments, team registrations, rosters, players, lineups and publishing your league website. Do those in the EasyChamp console.

## What is in the plugin

| Part | What it does |
|---|---|
| `easychamp-manage` connector | `https://easychamp.com/manage/mcp`, OAuth scope `league:manage`. Every league and competition you organize. 12 reads and 7 proposal tools. |
| `easychamp-league-content` connector | `https://easychamp.com/mcp`, OAuth scope `league:read`. Read only, for the leagues and competitions you pick when you connect. |
| `manage-leagues` skill | Teaches Claude when to read, how to propose, that every change needs your approval link, and what is out of scope. |
| `/easychamp:new-competition` | Create a competition, its stage and teams, and generate the schedule, one approval at a time. |
| `/easychamp:enter-results` | Enter or correct the scores of a matchday. |
| `/easychamp:review-standings` | Read the standings and list matches that still need a score. |

The plugin holds no keys or secrets. You sign in with your own EasyChamp account when you connect each connector.

## Requirements

- An EasyChamp organizer account. Platform administrator accounts are refused.
- A Personal AI subscription or an Organizer AI pool for the league. EasyChamp checks this on every read and proposal.

## Install

### Claude Code

```bash
claude plugin marketplace add EasyChampInc/easychamp-claude-plugin
claude plugin install easychamp@easychamp
```

Start a session and run `/mcp`. Pick `easychamp-manage`, choose to authenticate, and finish the EasyChamp sign-in in your browser. Do the same for `easychamp-league-content` if you want the read-only connector.

To try a clone for one session without installing: `claude --plugin-dir ./easychamp-claude-plugin`.

### Claude (web, desktop and mobile) and Cowork

1. Download this repository as a zip.
2. In Claude, open Customize > Plugins > Your plugins, choose Add > Upload plugin, and pick the zip. You can also use Add > Add marketplace with `https://github.com/EasyChampInc/easychamp-claude-plugin`.
3. Open the EasyChamp plugin and connect `easychamp-manage` under Connectors. EasyChamp opens its consent page. Sign in, approve, then use "Return to connected assistant".
4. Connect `easychamp-league-content` the same way if you want it. On its consent page, tick the leagues and competitions it may read.

## Use it

Ask in plain words, for example:

- "Which EasyChamp leagues do I run?"
- "Create the Spring 2027 competition in my Sunday league and schedule a double round robin for these eight teams."
- "Enter Saturday's results: Rovers 2 Lions 1, Eagles 0 Hawks 0."
- "Show the standings of the U12 cup and tell me which games still have no score."

Claude answers with each proposal's approval link. Open it, check the change in EasyChamp, and approve. Then tell Claude, and it checks the receipt.

## Data

The plugin sends your requests and the IDs Claude picks to EasyChamp at `easychamp.com`. EasyChamp returns league data from the leagues you organize, or from the ones you picked for the read-only connector. That data then sits in your Claude conversation. Copies already in a conversation cannot be recalled by EasyChamp. The plugin stores nothing itself.

A connection lasts at most one hour, and today it usually ends after about 15 minutes. When it ends, connect again. A proposal you already made stays readable after you reconnect, and repeating the same request returns the same proposal, not a second one. You can revoke a connection at any time in EasyChamp under AI assistant > Connected applications.

## Privacy and support

- Privacy: https://easychamp.com/privacy
- Terms: https://easychamp.com/terms
- Support: https://easychamp.com/support

## License

MIT. See [LICENSE](LICENSE).

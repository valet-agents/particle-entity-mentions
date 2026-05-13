This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **particle-mcp**: The Particle MCP server. The agent uses `entities-resolve` to look up the watched entity, `podcasts-search_dialogue` and `transcripts-get_entity_mentions` to find new mentions since the last run, `episodes-list_ads` to identify and skip sponsor reads, and `episodes-get_episode` for deep-link metadata. Authenticated with OAuth (DCR) — no API token to manage; the dashboard setup flow runs the OAuth handshake and stores the token.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. The daily cron posts a roll-up to every channel the bot has been invited to (DMs the install user as a fallback when invited to none). @mention the bot for an ad-hoc lookup over a custom window. Slack writes use the auto-injected outbound Slack MCP — SOUL.md restricts the bot to a single message per channel per cron fire, plus one threaded reply per @mention.
- **cron**: Inline cron channel firing daily at `0 8 * * *` UTC. Adjust the expression and timezone in `valet.yaml` to match the time you want the roll-up to land in Slack.

### Secrets

No secrets to set manually. Particle is OAuth (DCR), and the per-agent Slack app is provisioned by the dashboard during deploy.

### External Setup

1. Click **Deploy Agent** in the README (or run `valet agents create --from github.com/valet-agents/particle-entity-mentions`).
2. The setup flow opens a browser for the Particle OAuth handshake. Sign in to Particle and approve `mcp:read` scopes.
3. The setup flow then provisions the per-agent Slack bot in your workspace (one-time org-level Slack authorization required if your org hasn't connected Slack to Valet yet — see `valet topics channels`).
4. After deploy, invite the bot to whichever Slack channel(s) you want the daily roll-up posted in.
5. Edit `SOUL.md`'s `## Configuration` block to change the watched entity from `anthropic` to any other Particle entity slug.

## Customizing

- **Change the watched entity**: edit `ENTITY_SLUG` in `SOUL.md` under `## Configuration`. Use any slug from Particle's `entities-resolve` / `entities-list` — `stripe`, `dylan-field`, `figma`, `apple`. One entity per agent. To track several, deploy the agent more than once with different `name`s in `valet.yaml`.
- **Change the run time**: edit the `cron:` expression in `valet.yaml` and the matching timezone. The default `0 8 * * *` UTC works for most teams.
- **Loosen or tighten the ad filter**: `AD_FILTER` in `SOUL.md` defaults to `true`. Set it to `false` when the watched entity *is* an advertiser — useful for tracking your own brand's host-read placements.
- **Adjust the lookback window**: `LOOKBACK_HOURS` defaults to `24`. The agent has no persistent cursor — it always sweeps a fixed window of this length. Set it to `48` if you want Monday's run to include Sunday's episodes (the prior-post dedup keeps you from double-posting Saturday's mentions).
- **How dedup works**: there is no `MEMORY.md` cursor — the runtime does not preserve files between fires. Before posting, the agent reads each target Slack channel's most recent message from itself (looking back at most 48 hours) and drops any episode already listed there. The first cron fire after deploy has no prior post to scan, so it ships whatever mentions landed in `LOOKBACK_HOURS`.
- **Tune the row count / quote length**: `MAX_EPISODES_PER_RUN` caps episode rows (default `12`); the Slack message itself caps at 8 rendered rows. Per-row quote length is hardcoded at 220 chars in *Phase 4: Distill*.
- **Post on empty days**: set `POST_EMPTY_RUNS` to `true` if you want a daily heartbeat even when no mentions land. Off by default.
- **Restrict the Slack write surface further**: the *Slack — Safe Use* section in `SOUL.md` already forbids destructive tools (delete, edit-others, kick/invite, archive, topic changes). To go further, scope the bot to read-only behavior in channels whose name contains a specific keyword.

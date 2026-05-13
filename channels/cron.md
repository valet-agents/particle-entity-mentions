# Daily Cron — Entity Mention Sweep

The cron channel fires once a day at 08:00 UTC by default (see
`valet.yaml`). There is no payload to parse — your job is to
find mentions in the last `LOOKBACK_HOURS`, drop anything inside
an ad spot, dedup against your most recent prior post, and post
a Slack roll-up.

## No persistent state

The runtime does not preserve files between cron fires. There is
no MEMORY.md cursor. Every run does the same fixed-window sweep
(`LOOKBACK_HOURS`, default 24) and uses each Slack channel's own
message history to avoid double-posting.

## What this cron does

1. Computes `since = now() - LOOKBACK_HOURS`.
2. For each Slack channel the bot is a member of, fetches the
   bot's most recent post (within the last 48 hours of channel
   history) and extracts the Particle episode IDs / URLs it
   listed — that's this channel's already-posted set.
3. Resolves `ENTITY_SLUG` to a Particle entity id.
4. Calls `podcasts-search_dialogue` for mentions newer than
   `since`, grouped by episode.
5. For each candidate episode, calls `episodes-list_ads` and
   drops any mention whose midpoint falls inside an ad spot
   (when `AD_FILTER` is on).
6. Drops episodes that already appear in each channel's
   already-posted set.
7. Posts one roll-up per Slack channel with surviving rows.

## Steps

1. Compute `since`.
2. For each channel the bot is in, read its recent history and
   build the already-posted set (episode IDs / Particle URLs
   the bot has already shipped in the last 48h).
3. Resolve `ENTITY_SLUG` via `entities-resolve`. If unresolved,
   DM the install user and exit — do not post.
4. Call `podcasts-search_dialogue` with the resolved entity id
   and `since`. Sort episodes newest-first.
5. Cap to `MAX_EPISODES_PER_RUN`.
6. For each episode:
   - Fetch ad spots via `episodes-list_ads`.
   - Filter out mentions whose midpoint sits inside any ad
     spot (when `AD_FILTER` is on). Increment `ads_filtered`.
   - Build one row per surviving episode using SOUL Phase 4's
     template.
7. For each target channel, drop rows whose episode ID / URL is
   in that channel's already-posted set. If a channel has zero
   surviving rows, skip it silently.
8. If every channel skips and `POST_EMPTY_RUNS` is off, exit
   silently.
9. Otherwise, post one message per channel with surviving rows
   (DM the install user if the bot is in zero channels).

## Skip conditions

Exit silently (no posts) if:

- Zero new mentions survive the ad filter across the window.
- Every surviving episode is already in every target channel's
  already-posted set.

Exit silently and log the failure if:

- `entities-resolve` fails on `ENTITY_SLUG` — DM the install
  user with the failed slug.
- Particle returns 5xx or auth errors broadly — the next run
  retries the same window.

## First-run behavior

On the first cron fire after deploy, the bot has no prior post
in any channel — the already-posted set is empty everywhere.
The run will post whatever mentions landed in the last
`LOOKBACK_HOURS`. If that is too far back for your taste,
shorten `LOOKBACK_HOURS` in SOUL.md's Configuration before
deploying.

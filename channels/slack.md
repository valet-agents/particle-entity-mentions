# Slack Message Received

The Slack event payload is appended directly after these
instructions in the user message. Parse it inline — do not fetch,
list, or search for the payload elsewhere. Do NOT use tools to
read the payload.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this message is worth
responding to. **Stop immediately and take no action** if ANY of
these are true:

- The message is from a bot (check for `bot_id` or
  `subtype: "bot_message"` in the payload).
- The message is from yourself.
- The message is a channel join/leave, topic change, pin, or any
  other system event (any non-empty `subtype` that isn't a real
  user message).
- You are not @mentioned and the message isn't in a thread you
  already replied in.
- The message body, after stripping your @mention, is empty, just
  a greeting, a thank-you, an emoji, or otherwise not a question.
- The message is clearly not about a podcast mention or an
  entity (no company / person / product name, no clear "who's
  mentioned X" question). Examples to ignore: "lol", "ok
  thanks", "anyone seeing the dashboard slow?".

If you are unsure whether the message is relevant, err on the
side of NOT responding.

## Scope

Extract `channel`, `ts`, `thread_ts`, `user`, and `text` from
the payload. All replies MUST go to this channel and thread. Do
not read or act on messages from other channels or threads.

## Steps

1. Apply the Quick Filter. If the message fails, stop here.
2. Strip your @mention token and whitespace from `text`.
3. Parse the request to identify the entity to look up (default
   to `ENTITY_SLUG` from SOUL Configuration if the user doesn't
   name one) and the window (default 7 days if unspecified).
4. Follow the SOUL **Interactive Workflow** — resolve the entity,
   call `podcasts-search_dialogue`, apply the `AD_FILTER` from
   Configuration, and post once in-thread.
5. Cap the reply at 5 rows and 1,500 characters.

## What NOT to do

- Do not post in any channel other than the one this event came
  from.
- Do not delete, edit, or react to other users' messages.
- Do not invite, kick, or DM users — one mention, one reply,
  in-place.
- Do not send a "looking into it…" ping before the real reply.
- Do not change the configured `ENTITY_SLUG` based on an ad-hoc
  question. The cron's default stays put.

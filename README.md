<p align="center">
  <img src="https://mintcdn.com/particle-c40da4e2/i9nEIhB1W5dtahvW/logo/dark.svg?fit=max&auto=format&n=i9nEIhB1W5dtahvW&q=85&s=53bcea9f9026f0bf0083447adbc1d006" alt="Particle" height="64" />
</p>

# Particle Entity Mentions

Each morning the agent runs get_entity_mentions for an entity you choose, drops the ad reads on the floor, and posts the shows, hosts, and the 30 seconds around each mention to Slack. Defaults to tracking [Anthropic](https://particle.pro) — swap the entity in one line.

## Prerequisites
- A [Particle](https://particle.pro) account (one-click OAuth — no API token to manage)
- A Slack workspace where you can install the agent's bot and invite it to one or more channels

<table>
  <tr>
    <td><strong>CHANNELS</strong></td>
    <td><code>slack</code> · <code>cron</code> — daily at 08:00 UTC</td>
  </tr>
  <tr>
    <td><strong>CONNECTORS</strong></td>
    <td><code>particle-mcp</code></td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <br />
      <a href="https://valet.dev/deploy?from=github.com/valet-agents/particle-entity-mentions">
        <img src="https://raw.githubusercontent.com/valet-agents/particle-entity-mentions/main/.github/deploy-button.svg" alt="Deploy Agent →" height="40" />
      </a>
      <br /><br />
    </td>
  </tr>
</table>

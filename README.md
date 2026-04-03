# claude-action

Reusable GitHub Action to query Claude via [claude-gateway](https://github.com/Kiri23/claude-gateway).

Connects to Tailscale, sends a prompt or executes a named agent, returns the response.

## Usage

### Raw query

```yaml
- uses: Kiri23/claude-action@v1
  id: claude
  with:
    ts-oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
    ts-oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
    gateway-token: ${{ secrets.CLAUDE_GATEWAY_TOKEN }}
    prompt: "Review this diff and suggest improvements"
```

### Named agent

```yaml
- uses: Kiri23/claude-action@v1
  id: review
  with:
    ts-oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
    ts-oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
    gateway-token: ${{ secrets.CLAUDE_GATEWAY_TOKEN }}
    agent: reviewer
    prompt: |
      Review this code:
      function add(a, b) { return a - b }
```

### Use the response

```yaml
- run: echo "${{ steps.claude.outputs.output }}"
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ts-oauth-client-id` | Yes | | Tailscale OAuth client ID |
| `ts-oauth-secret` | Yes | | Tailscale OAuth secret |
| `gateway-token` | Yes | | Claude Gateway bearer token |
| `prompt` | Yes | | Prompt (raw query) or input (agent mode) |
| `agent` | No | | Agent name (e.g. `reviewer`, `content-pipeline`). Uses `/agent/:name` endpoint |
| `gateway-url` | No | `https://vps.tailc0560d.ts.net/claude` | Gateway URL |
| `max-turns` | No | `10` | Max agent turns (raw query only; agents use their own config) |
| `stream` | No | `false` | Use streaming endpoint |

## Outputs

| Output | Description |
|---|---|
| `output` | Claude's response text |
| `session-id` | Session ID (for resuming) |
| `cost-usd` | Query cost in USD |
| `success` | Whether query succeeded |
| `agent` | Agent name used (empty if raw query) |

## Available Agents

Query `GET /agents` on the gateway for the current list. As of v1:

- **reviewer** — Code review (bugs, security, style). Returns APPROVE/REQUEST_CHANGES/COMMENT.
- **content-pipeline** — Scores content by relevance, fetches and saves GO items to SecondBrain.

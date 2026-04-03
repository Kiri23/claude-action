# claude-action

Reusable GitHub Action to query Claude via [claude-gateway](https://github.com/Kiri23/claude-gateway).

Connects to Tailscale, sends a prompt, returns the response.

## Usage

```yaml
- name: Ask Claude
  uses: Kiri23/claude-action@v1
  id: claude
  with:
    ts-oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
    ts-oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
    gateway-token: ${{ secrets.CLAUDE_GATEWAY_TOKEN }}
    prompt: "Review this diff and suggest improvements"

- name: Use response
  run: echo "${{ steps.claude.outputs.output }}"
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ts-oauth-client-id` | Yes | | Tailscale OAuth client ID |
| `ts-oauth-secret` | Yes | | Tailscale OAuth secret |
| `gateway-token` | Yes | | Claude Gateway bearer token |
| `prompt` | Yes | | Prompt to send |
| `gateway-url` | No | `https://vps.tailc0560d.ts.net/claude` | Gateway URL |
| `max-turns` | No | `10` | Max agent turns |
| `stream` | No | `false` | Use streaming endpoint |

## Outputs

| Output | Description |
|---|---|
| `output` | Claude's response text |
| `session-id` | Session ID (for resuming) |
| `cost-usd` | Query cost in USD |
| `success` | Whether query succeeded |

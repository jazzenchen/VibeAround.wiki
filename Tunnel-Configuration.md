# Tunnel Configuration

A tunnel exposes the local web dashboard to a public URL. This is useful when you want to:

- Access the dashboard from outside the local network
- Open the dashboard from mobile devices without direct LAN access
- Use a stable public entry for remote workflows

## Runtime role of a tunnel

A tunnel is not a separate product surface. It is an access layer for the web dashboard. Tunnel settings affect how the dashboard becomes reachable remotely. They do not change the session model or agent semantics underneath.

## Supported providers

| Provider | Key |
|---|---|
| None (disabled) | `"none"` |
| Localtunnel | `"localtunnel"` |
| Ngrok | `"ngrok"` |
| Cloudflare Tunnel | `"cloudflare"` |

## Provider selection

Set `tunnel.provider` in `~/.vibearound/settings.json`:

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

You can also select the provider during onboarding in the desktop app.

## None (disabled)

Setting the provider to `"none"` disables tunneling entirely. The web dashboard is only accessible on `localhost:12358`.

```json
{
  "tunnel": {
    "provider": "none"
  }
}
```

Use this when you only need local access or are on a trusted LAN.

## Localtunnel

Localtunnel is the lightest way to get a public URL quickly.

### Characteristics

- Minimal setup, no account required
- URL changes across restarts
- May require an access password step depending on service behavior

### Configuration

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

### Best fit

Use Localtunnel for quick testing and temporary sharing with the lowest setup cost.

## Ngrok

Ngrok is suitable when you want a more stable remote entry and already use the ngrok ecosystem.

### Characteristics

- Good stability
- Token-based setup
- Can support fixed domains depending on your ngrok plan

### Configuration

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN"
    }
  }
}
```

### Best fit

Use Ngrok for a convenient managed tunnel with better stability than Localtunnel and an easier path to a repeatable public entry.

## Cloudflare Tunnel

Cloudflare Tunnel is suitable for long-running setups and custom domains.

### Characteristics

- Stable public hostname
- No password interstitial in the normal case
- Good fit for always-on setups

### Configuration

```json
{
  "tunnel": {
    "provider": "cloudflare",
    "cloudflare": {
      "tunnel_token": "YOUR_CLOUDFLARE_TUNNEL_TOKEN",
      "hostname": "vibe.yourdomain.com"
    }
  }
}
```

### Best fit

Use Cloudflare Tunnel for a stable, domain-oriented setup with long-running or always-on access.

## Authentication

All HTTP, WebSocket, and MCP endpoints are protected by bearer-token authentication. A cryptographically random 32-byte token is generated on every daemon start and stored at `~/.vibearound/auth.json` (file mode 0600). The token is automatically:

- Injected into each agent's MCP config as a `?token=<hex>` query parameter
- Included in the web dashboard's initial load URL
- Validated on every request via constant-time comparison

When a tunnel is active, the bearer token prevents unauthorized access from the public URL. Old tokens are invalidated on daemon restart, so stale browser tabs will receive a 401 Unauthorized response.

For additional security, you can layer Cloudflare Access or similar identity-aware proxies on top of the tunnel.

## Operational guidance

When choosing a provider:

- Use "None" if you only need local access
- Use Localtunnel for quick testing
- Use Ngrok for convenient managed setup
- Use Cloudflare Tunnel for a stable domain-oriented setup

When debugging tunnel issues:

- Is this a provider configuration problem or a dashboard/runtime problem?
- Are the provider-specific required fields present in `settings.json`?
- Is the expected public URL temporary or stable?
- Does the current provider match the intended usage pattern?

## Related pages

- [Setup Guide](Setup-Guide)
- [Configuration Model](Configuration-Model)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

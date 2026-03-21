# Tunnel Configuration

A tunnel exposes the local web dashboard to a public URL.

This is useful when you want to:

- access the dashboard from outside the local network
- open the dashboard from mobile devices without direct LAN access
- use a stable public entry for remote workflows

## Runtime role of a tunnel

A tunnel is not a separate product surface. It is an access layer for the web dashboard.

That means tunnel settings mainly affect:

- how the dashboard becomes reachable remotely
- whether the public entry is stable or temporary
- how convenient mobile and cross-network access will be

It does not change the session model or agent semantics underneath.

## Supported providers

VibeAround documents these providers:

- Localtunnel
- Ngrok
- Cloudflare Tunnel

## Provider selection

Set the provider in `~/.vibearound/settings.json`:

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

## Localtunnel

Localtunnel is the lightest way to get a public URL quickly.

### Characteristics

- minimal setup
- changing URL across restarts
- may require an access password step depending on service behavior

### Best fit

Use Localtunnel when you want:

- quick testing
- temporary sharing
- the lowest setup cost

## Ngrok

Ngrok is suitable when you want a more stable remote entry and already use the ngrok ecosystem.

### Characteristics

- good stability
- token-based setup
- can support fixed domains depending on your ngrok plan and configuration

Example:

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

Use Ngrok when you want:

- a convenient managed tunnel experience
- better stability than quick-test options
- an easier path to a more repeatable public entry

## Cloudflare Tunnel

Cloudflare Tunnel is suitable for long-running setups and custom domains.

### Characteristics

- stable public hostname
- no password interstitial in the normal case
- good fit for always-on setups

Example:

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

Use Cloudflare Tunnel when you want:

- a stable domain-oriented setup
- long-running or always-on access
- stronger operational consistency

## Operational guidance

When choosing a provider:

- use Localtunnel for quick testing
- use Ngrok for convenient managed setup
- use Cloudflare Tunnel for a stable domain-oriented setup

When debugging tunnel issues, ask these questions first:

- is this a provider configuration problem or a dashboard/runtime problem?
- are the provider-specific required fields present?
- is the expected public URL temporary or stable?
- does the current provider match the intended usage pattern?

## Related pages

- [Setup Guide](Setup-Guide)
- [Configuration Model](Configuration-Model)
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting)

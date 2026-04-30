# Tunnel Configuration

A tunnel exposes VibeAround's web surfaces (Web Terminal, Live Preview, web dashboard) to a public URL. This is what makes "vibe coding anywhere" real — without a tunnel, your phone can't reach the localhost dev server you just spun up.

Tunnel settings don't change session or agent semantics. They're an access layer for the web surfaces.

## What a tunnel gives you

When a tunnel is configured and connected, the following become reachable through the public URL:

- **Web Terminal** — full shell from any browser
- **Live Preview** — dev servers and rendered Markdown/HTML shared through short-lived URLs
- **Web Chat** — the built-in agent chat surface

Public URLs are protected by the pairing-code auth layer — anyone with the URL still needs the one-time code to unlock the browser. See [Authentication](Authentication) for details.

## Supported providers

| Provider | Key | Best for |
|---|---|---|
| None (disabled) | `"none"` | Local-only use |
| Localtunnel | `"localtunnel"` | Quick testing, no account |
| Ngrok | `"ngrok"` | Managed, stable, token-based |
| Cloudflare Tunnel | `"cloudflare"` | Long-running, custom domain, always-on |

## Selecting a provider

Set `tunnel.provider` in `~/.vibearound/settings.json`:

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

You can also pick the provider in the desktop onboarding flow or switch from the Status tab.

## None (disabled)

```json
{
  "tunnel": {
    "provider": "none"
  }
}
```

No tunnel process is spawned. Web surfaces are only reachable on local loopback, for example `http://127.0.0.1:12358/va/`. Use this when you work on the same machine or only need IM channels for remote access.

## Localtunnel

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

- No account or token required
- URL changes across restarts
- Localtunnel may surface an access-password interstitial — enter the public IP shown on the localtunnel landing page

The runtime spawns `npx localtunnel --port 12358` for you.

## Ngrok

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN",
      "domain": "your-subdomain.ngrok-free.app"
    }
  }
}
```

- Good stability, token-based
- Custom / fixed domains depending on your ngrok plan
- `domain` is optional — omit for a random ngrok-assigned URL

## Cloudflare Tunnel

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

- Stable public hostname under your own domain
- No password interstitial
- Good fit for always-on setups

Create the tunnel in the Cloudflare Zero Trust dashboard, copy the tunnel token, and point a DNS record at it.

## How tunneled URLs are built

When the runtime hands out a URL (for Web Terminal, Live Preview, etc.), the base comes from:

1. `preview_base_url` in `settings.json` if set, otherwise
2. The active tunnel's public URL, otherwise
3. `http://127.0.0.1:12358` (local loopback)

You only need to set `preview_base_url` when you want the runtime to generate URLs through a specific external hostname — for example, when fronting VibeAround with your own reverse proxy.

## Operational guidance

Choosing a provider:

- **Local browser only** → `"none"`
- **Quick share, don't care about URL stability** → `"localtunnel"`
- **Convenience + stability** → `"ngrok"` (with an auth token)
- **Long-running, custom domain** → `"cloudflare"`

Debugging tunnel issues:

- Is this a provider-configuration problem or a dashboard/runtime problem?
- Are provider-specific required fields present in `settings.json`?
- Is the expected public URL temporary or stable for the chosen provider?
- Does the current provider match the intended usage pattern?

## Related pages

- [Setup Guide](Setup-Guide)
- [Configuration Model](Configuration-Model)
- [Authentication](Authentication)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

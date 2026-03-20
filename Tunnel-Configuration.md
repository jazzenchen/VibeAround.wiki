# Tunnel Configuration

VibeAround uses tunnels to expose your local web dashboard (port `5182`) to the internet. This is required for:

- Accessing the web dashboard from outside your local network
- Feishu webhook callbacks (Feishu pushes events to your public URL)
- Sharing preview links

Three providers are supported: **Localtunnel** (default), **Ngrok**, and **Cloudflare Tunnel**.

---

## Provider Selection

Set `tunnel.provider` in `~/.vibearound/settings.json`:

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

Valid values: `"localtunnel"` (default), `"ngrok"`, `"cloudflare"`.

---

## Localtunnel

The default provider. Zero configuration needed — just works out of the box.

### How It Works

VibeAround spawns `npx localtunnel --port 5182` and parses the public URL from stdout. The URL is random and changes every time you restart.

### Prerequisites

- Node.js / npx installed

### Configuration

No settings needed. Just set (or omit) the provider:

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

### Tunnel Password

Localtunnel uses an anti-abuse mechanism: visitors must enter a "password" which is your server's public IP address. VibeAround fetches this automatically from `https://loca.lt/mytunnelpassword` and logs it to the terminal.

### Limitations

- URL changes on every restart (no static domain)
- Requires the tunnel password step for first-time visitors
- Occasionally unstable — the free service can be slow or down

---

## Ngrok

Stable, fast, supports static domains. Uses the [ngrok Rust SDK](https://github.com/ngrok/ngrok-rust) — no CLI binary needed.

### Prerequisites

1. Sign up at [ngrok.com](https://ngrok.com)
2. Get your auth token from the [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken)
3. (Optional) Reserve a static domain in the ngrok dashboard for a fixed URL

### Configuration

Minimal (random URL each time):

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

With a static domain (URL stays the same across restarts):

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN",
      "domain": "your-reserved-domain.ngrok-free.app"
    }
  }
}
```

### Notes

- The free plan includes one static domain
- If `domain` is set but doesn't match your ngrok account's reserved domain, the tunnel will fail to start
- ngrok connects via the Rust SDK (in-process), not a separate CLI process

---

## Cloudflare Tunnel

Best for production-like setups. Fixed domain, no password prompts, fast global network. Requires a Cloudflare account and domain.

### Prerequisites

1. A Cloudflare account with a domain (DNS managed by Cloudflare)
2. Install `cloudflared`:
   ```bash
   # macOS
   brew install cloudflared

   # Linux
   # See https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
   ```
3. Create a tunnel in the [Cloudflare Zero Trust dashboard](https://one.dash.cloudflare.com/):
   - Go to **Networks → Connectors → Create a tunnel**
   - Choose **Cloudflared** connector
   - Follow the install steps
4. Get the tunnel token (either way):
   - On the Connectors Overview page, find `sudo cloudflared service install <base64 string>` — that base64 string is the token
   - Or via CLI:
     ```bash
     cloudflared tunnel login
     cloudflared tunnel token <tunnel-name>
     ```
5. Configure a **Public Hostname** for the tunnel:
   - In the tunnel list, click the three-dot menu on your tunnel and enter its configuration
   - Under **Published application routes**, add a route
   - Subdomain: e.g. `va`
   - Domain: your Cloudflare domain
   - Service Type: `HTTP`, URL: `localhost:5182`
6. Enable Always Use HTTPS (recommended):
   - Log in to the [Cloudflare dashboard](https://dash.cloudflare.com/) and select your domain
   - Go to **SSL/TLS → Edge Certificates**
   - Find **Always Use HTTPS** and toggle it on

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

- `tunnel_token` — the token from `cloudflared tunnel run --token <TOKEN>` (the long base64 string)
- `hostname` — the public hostname you configured in the Cloudflare dashboard (e.g. `vibe.yourdomain.com`)

### How It Works

VibeAround spawns `cloudflared tunnel run --token <TOKEN>` as a child process. The public URL is constructed from the `hostname` config since Cloudflare Named Tunnels have a fixed URL.

### Notes

- Both `tunnel_token` and `hostname` are required — the tunnel won't start without either
- The hostname must match what you configured in the Cloudflare dashboard's Public Hostname settings
- Cloudflare Tunnel is free (included in the free plan)

---

## Preview Base URL

If you want preview links (shared in IM messages) to use a specific URL instead of the auto-detected tunnel URL:

```json
{
  "preview_base_url": "https://your-custom-domain.com"
}
```

This overrides the tunnel URL for preview link generation. Useful when you have a reverse proxy or custom domain in front of the tunnel.

---

## Comparison

| Feature | Cloudflare Tunnel | Ngrok (Free) | Localtunnel |
|---|---|---|---|
| Stability | ⭐⭐⭐⭐⭐ Very High | ⭐⭐⭐⭐ High | ⭐⭐ Moderate (occasional outages) |
| Traffic/Bandwidth | Unlimited (no large media streaming) | 1 GB/month limit | Unlimited (but slow) |
| Rate Limiting | Very high (rarely hit) | Strict (errors at dozens of concurrent) | No hard limit |
| Custom Domain | ✅ Free, bind your own domain | ❌ Assigned long domain only | ✅ Custom subdomain prefix |
| Setup Complexity | Higher (needs domain + token) | Very low (one command) | Very low (needs Node) |
| HTTPS Certificate | Auto-issued, always free | Auto-provided | Auto-provided (but often errors) |
| Password/Interstitial | None | Interstitial page | Yes (IP-based) |
| Requires CLI | Yes (`cloudflared`) | No (Rust SDK) | npx (Node.js) |

### Recommendation

- **Quick testing** → Localtunnel (zero config)
- **Daily use with Feishu** → Ngrok or Cloudflare (stable URL for webhook)
- **Production / always-on** → Cloudflare Tunnel (free, fast, no interstitials)

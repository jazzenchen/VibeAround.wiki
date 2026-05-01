# Authentication

When you expose VibeAround through a tunnel, the public URL for the Web Terminal, Live Preview, and web dashboard would otherwise be reachable by anyone who gets hold of it. VibeAround gates these surfaces behind a **pairing-code auth flow** so the URLs stay public but only you can unlock the browser.

Local loopback access is different: `localhost`, `127.0.0.1`, and `::1` are treated as trusted and do not require pairing.

This page covers how the flow works, where the state lives, and what to do when something goes wrong.

## How it works

```
Browser                    Runtime (pair.rs)             Any IM
───────                    ─────────────────             ──────
  │                                │                        │
  │  GET /va/pair                  │                        │
  │───────────────────────────────▶│                        │
  │                                │                        │
  │  POST /va/api/pair/start       │                        │
  │───────────────────────────────▶│                        │
  │  { code: "847291", sid: "..." }│                        │
  │◀───────────────────────────────│                        │
  │                                │                        │
  │         (show code on screen)  │                        │
  │                                │                        │
  │                                │   /pair 847291         │
  │                                │◀───────────────────────│
  │                                │                        │
  │  GET /va/api/pair/status?sid=… │                        │
  │──────────────────────(poll)───▶│                        │
  │                                │                        │
  │  { status: "verified",         │                        │
  │    token: "..." }              │                        │
  │  Set-Cookie: va_owner=...      │                        │
  │◀───────────────────────────────│                        │
  │                                │                        │
  │  (token stored in              │                        │
  │   sessionStorage + cookie)     │                        │
  │                                │                        │
  │  All subsequent API calls      │                        │
  │  carry va_owner cookie /       │                        │
  │  Authorization header.         │                        │
```

1. **Browser visits a protected public URL** — Web Terminal, Live Preview, or the web dashboard through a tunnel. The frontend detects no valid `va_owner` cookie and calls `POST /va/api/pair/start`.
2. **Runtime generates a one-time code** — a 6-digit numeric code plus an opaque session ID (`sid`). The code is valid for 1 minute.
3. **Browser shows the code to the user** — the user reads the code off the screen.
4. **User sends `/pair <code>` in any connected IM** — the pairing command is a VibeAround system command handled by the Runtime, not forwarded to the agent.
5. **Runtime marks the session verified** — if the code matches an active pairing session, the session flips to verified.
6. **Browser polls `/va/api/pair/status?sid=…`** until it receives `{ status: "verified", token: ... }`.
7. **Runtime issues an auth token** — returned in the response body and as an `HttpOnly; SameSite=Lax` cookie named `va_owner`. The SPA also stores the token in `sessionStorage` for API calls that prefer header auth.
8. **Subsequent requests are authorized** — cookie-based for browser navigation, header-based for API calls. The token is long-lived until you revoke it.

## Surfaces protected by the pairing gate

The pairing flow guards public, non-loopback access to:

- **Web Terminal** — opening a shell pane, attaching to tmux, sending input
- **Live Preview** — the cookie proxy that fronts preview URLs
- **Web dashboard** — all API routes under `/va/api/`

`/va/api/pair/start` and `/va/api/pair/status` are intentionally unauthenticated; they're what lets the browser bootstrap the pairing.

Loopback dashboard access on `localhost`, `127.0.0.1`, or `::1` bypasses the pairing gate.

## `/pair` command

The `/pair <code>` command is a system command recognized by every channel plugin. It is **never** forwarded to the underlying agent. The Runtime:

1. Parses the code.
2. Looks up the pairing session matching that code (if any, and within 1 minute of creation).
3. Marks it verified.
4. Replies in the channel confirming the browser has been authorized.

If the code doesn't match or has expired, the channel reply explains why — typical causes are typos, codes from a previous attempt, or the 1-minute window lapsing.

## Token lifecycle

- **Issued** by `/va/api/pair/status` after pairing succeeds
- **Stored** in the `va_owner` HTTP-only cookie (browser navigation) and `sessionStorage` (API calls)
- **Validated** by middleware on every request to `/va/` routes
- **Persisted** in `~/.vibearound/auth.json` for the currently running daemon; a restart writes a fresh token
- **Revoked** by clearing the auth state (see below)

Tokens are not tied to tunnel URLs. If you rotate your tunnel URL, existing browsers keep their tokens.

## Revoking access

There's no single "log everyone out" button yet. Effective ways to revoke:

- **Restart VibeAround** — the daemon writes a fresh `~/.vibearound/auth.json` token; old browser tokens become invalid.
- **Clear local token state** — delete `~/.vibearound/auth.json` while the daemon is stopped, then restart VibeAround.
- **Stop the tunnel** — set `tunnel.provider` to `"none"` or pick a different tunnel. Old URLs stop resolving; existing tokens become moot until you expose the runtime again.
- **On a single browser** — clear cookies for the tunnel hostname and wipe `sessionStorage`.

Proper per-token revocation is a planned improvement.

## Troubleshooting

### The browser never stops polling

- Did the `/pair <code>` command succeed in your IM? Look for the confirmation reply.
- Did you paste the code within 1 minute of it appearing on screen?
- Is the IM channel actually connected? If the channel is down, the `/pair` command never reaches the Runtime.

### `/pair` says "code not found"

- The code expired (1-minute window) — refresh the browser page to get a new code.
- You used an old code from a previous attempt — the most recently shown code is the one to use.

### I want to access Web Terminal without IM

Use the local dashboard URL: `http://127.0.0.1:12358/va/`. Loopback access is trusted and does not need `/pair`. A public tunnel URL still needs one connected IM channel for `/pair`.

### The cookie keeps getting wiped

`va_owner` is `HttpOnly; SameSite=Lax`. It will be dropped by:

- The browser clearing site data
- Switching between different tunnel hostnames — they are separate origins, so each stores its own cookie

## Related pages

- [Tunnel Configuration](Tunnel-Configuration)
- [Product Surfaces](Product-Surfaces)
- [Operational Semantics](Operational-Semantics)
- [Configuration Model](Configuration-Model)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

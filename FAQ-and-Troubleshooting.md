# FAQ and Troubleshooting

## Common issues

### Plugin not found / channel fails to start

**Symptom**: A channel is configured in `settings.json` but the plugin does not start, or you see errors about missing files.

**Cause**: The runtime expects a built plugin at `src/plugins/<channel>/dist/main.js` (bundled) or `~/.vibearound/plugins/<channel>/dist/main.js` (user-installed).

**Fix**:

1. Verify one of those entry points exists: `ls ~/.vibearound/plugins/<channel>/dist/main.js`
2. If missing and the plugin is bundled, rerun the main prebuild step or rebuild the plugin:
   ```bash
   cd src/plugins/<channel>
   bun install
   bun run build
   ```
3. If the plugin was onboarded and is missing, re-run the onboarding wizard — the install step fetches the plugin from npm.
4. Restart VibeAround.

### Port already in use (12358)

**Symptom**: VibeAround fails to start with an error about port 12358 being in use.

**Cause**: Another instance of VibeAround is already running, or another process holds the port.

**Fix**:

1. VibeAround has duplicate-instance detection and should exit when another instance is live. If that fails, look for stale processes:
   ```bash
   lsof -i :12358
   ```
2. Kill the process:
   ```bash
   kill <PID>
   ```
3. Restart VibeAround.

### Web Terminal / Preview URL asks for a pairing code every time

**Symptom**: You keep hitting the pairing screen when opening the tunnel URL.

**Cause**: The `va_owner` cookie is being dropped — most commonly because you switch between the local URL (`127.0.0.1:12358`) and the tunnel URL, or your browser is clearing site data.

**Fix**: Pair once per origin (local vs tunnel hostname). Make sure cookies aren't being auto-cleared by extensions or private browsing mode. Details in [Authentication](Authentication).

### `/pair <code>` doesn't authorize the browser

1. Was the `/pair` command sent within 1 minute of the code appearing? Codes expire fast.
2. Did the IM channel show a confirmation reply? If not, the command didn't reach the Runtime — check that the channel is connected.
3. Did you use the latest code? Refreshing the browser generates a new one; only the newest is valid.

### Agent switch doesn't carry context

**Expected behavior.** `/switch` spawns a fresh agent bridge — conversation history is not translated across heterogeneous CLIs. If you need continuity, use `/handover` / `/pickup` to move the *same* agent session to another surface.

### WhatsApp pairing does not complete

**Symptom**: The WhatsApp plugin starts and shows a pairing code, but device linking never finishes.

**Cause**: Upstream bug in Baileys v7.

**Status**: Tracked at [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422). No workaround at this time. Plugin code is ready for when the upstream fix lands.

### Agent not found or not working

**Symptom**: An agent is listed in `enabled_agents` but does not work when selected.

**Fix**:

1. Verify the agent CLI is installed or can be auto-installed:
   - npm-based (Claude Code, Codex, Kiro, Qwen Code): runs `npm install` automatically on first use
   - Native (Gemini CLI, Cursor CLI, OpenCode): install via each vendor's official guide
2. Check that the agent is in `enabled_agents` and that the key matches (`claude`, `codex`, `cursor`, `gemini`, `kiro`, `qwen-code`, `opencode`)
3. Try switching to the agent and check the Services tab or terminal output for errors

### Sessions lost after restart

**Symptom**: All agent conversations disappear when VibeAround is restarted.

**Cause**: Session persistence is not implemented. Agent sessions are in memory and lost on process exit.

**Status**: Known limitation. Persistence is planned.

**Workaround**: Use `/handover` before intentional restarts to get a pickup code, then `/pickup <code>` after restart.

### Configuration changes not taking effect

**Symptom**: You changed `settings.json` but the runtime still behaves the old way.

**Fix**:

- Most configuration changes require a restart.
- Channel changes always require a restart — plugins are spawned at startup.
- Tunnel changes can be re-applied from the Services tab without a full restart.
- The desktop app's settings UI writes changes immediately, but the runtime needs to reload them.

### The web chat connects but agent behavior looks wrong

Check:

- Is the issue about the global default agent or the active agent for this session?
- Was the agent switched for this session via `/switch` or the selector?
- Is the target agent enabled in configuration?

Remember:

- Changing `default_agent` affects future session initialization.
- `/switch` affects one current session.

### Discord bot does not respond

1. Verify the bot is invited to the server with correct permissions (`Send Messages`, `Read Message History`, `Embed Links`).
2. Verify **Message Content Intent** is enabled in the Discord Developer Portal.
3. The bot only responds when **@mentioned** — it does not respond to every message.
4. Check that the bot token in `settings.json` is correct and hasn't been reset.

### Feishu bot does not receive messages

1. Verify event subscription is configured in the Feishu Open Platform.
2. Check that the App ID and App Secret match `settings.json`.
3. Ensure the bot has been added to the target group or direct messages are enabled.
4. Verify the event callback URL is reachable (you may need a tunnel).

### Slack bot doesn't respond

1. Verify Socket Mode is enabled on the Slack app.
2. Verify the App-Level Token (`xapp-`) and Bot Token (`xoxb-`) are both set in `settings.json`.
3. Remember that Slack reserves `/` — use `/va` or `/vibearound` as the command prefix.
4. Verify `/va` is registered as a slash command in the Slack app dashboard.

### Workspace switching via chat

**Symptom**: You want to switch workspaces from the chat interface.

**Status**: The `/workspaces` chat command is not yet implemented. Manage workspaces through the desktop app's Workspaces tab or by editing `settings.json` directly.

### Slash commands not recognized

**Symptom**: You type a slash command but it doesn't trigger anything.

1. Is the command one of the [system commands](Operational-Semantics#slash-commands) or an agent-relay `/agent <command>`?
2. In Slack, are you using `/va` or `/vibearound` as the prefix?
3. Agent-native commands need to be discovered via `available_commands_update` — if the agent hasn't sent one yet, try running `/help` first.

## Known limitations summary

| Limitation | Details |
|---|---|
| WhatsApp blocked upstream | Baileys v7 device linking bug |
| Prebuilt binaries only for macOS | Linux / Windows build from source; CI contributions welcome |
| Session persistence | Sessions lost on VibeAround restart |
| Agent switch resets context | By design — use `/handover` for continuity |
| `/workspaces` command | Not yet implemented; desktop UI only |
| Per-token auth revocation | Not yet implemented; revoke by clearing `~/.vibearound/auth/` |

## Related pages

- [Setup Guide](Setup-Guide)
- [Channel Plugins](Channel-Plugins)
- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Architecture](Architecture)
- [Supported Agents](Supported-Agents)

# FAQ and Troubleshooting

## Common issues

### Plugin not found / channel fails to start

**Symptom**: A channel is configured in settings.json but the plugin does not start, or you see errors about missing files.

**Cause**: Channel plugin paths are hard-coded. The runtime expects the built plugin at `~/.vibearound/plugins/<channel-name>/dist/main.js`.

**Fix**:
1. Verify the plugin directory exists: `ls ~/.vibearound/plugins/<channel-name>/dist/main.js`
2. If missing, build the plugin from source:
   ```bash
   cd src/plugins/<channel-name>
   bun install
   bun run build
   ```
3. Copy or symlink the built plugin to the expected path
4. Restart VibeAround

### Port already in use (12358)

**Symptom**: VibeAround fails to start with an error about port 12358 being in use.

**Cause**: Another instance of VibeAround is already running, or another process is using the port.

**Fix**:
1. VibeAround has duplicate instance detection and should exit automatically if another instance is running. If it does not, check for stale processes:
   ```bash
   lsof -i :12358
   ```
2. Kill the process using the port:
   ```bash
   kill <PID>
   ```
3. Restart VibeAround

### WhatsApp pairing does not complete

**Symptom**: The WhatsApp plugin starts and shows a pairing code, but device linking never completes.

**Cause**: This is a known upstream issue with Baileys v7. The device linking protocol is broken in the current release.

**Status**: Tracked at [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422). The VibeAround plugin code is complete and will work once the upstream fix lands. There is no workaround at this time.

### Tunnel URL is accessible to anyone

**Symptom**: Anyone with the tunnel URL can access your VibeAround dashboard.

**Cause**: There is no authentication layer on the tunnel-exposed dashboard. This is a known limitation.

**Workaround**:
- Use Cloudflare Tunnel with Cloudflare Access to add authentication at the Cloudflare level
- Avoid sharing your tunnel URL publicly
- Set tunnel provider to `"none"` in settings.json if you only need local access:
  ```json
  {
    "tunnel": {
      "provider": "none"
    }
  }
  ```

### Agent not found or not working

**Symptom**: An agent is listed in `enabled_agents` but does not work when selected.

**Fix**:
1. Verify the agent CLI is installed and accessible in your PATH:
   - Claude Code: `claude --version`
   - Gemini CLI: `gemini --version`
   - OpenCode: `opencode --version`
   - Codex: `codex --version`
2. Check that the agent is included in `enabled_agents` in settings.json
3. Try switching to the agent and check the terminal output for errors

### Sessions lost after restart

**Symptom**: All agent conversations disappear when VibeAround is restarted.

**Cause**: Session persistence is not implemented. Agent sessions are held in memory and lost when the process exits.

**Status**: This is a known limitation. Session persistence is planned for a future release.

### Configuration changes not taking effect

**Symptom**: You changed settings.json but the running system does not reflect the changes.

**Fix**:
- Most configuration changes require a restart of VibeAround
- Ask yourself: does the change affect the runtime startup (agents, channels, tunnel) or a per-session setting?
- Channel changes always require a restart since plugins are spawned at startup
- The desktop app settings UI writes changes immediately, but the runtime may need to be restarted to pick them up

### The web chat connects but agent behavior looks wrong

Check:
- Is the issue about the global default agent or the active agent for the current session?
- Was the agent switched for this session through a command or selector?
- Is the target agent enabled in configuration?

Remember:
- Changing the default agent affects future session initialization
- Switching the active agent affects one current session

### Discord bot does not respond

**Fix**:
1. Verify the bot is invited to the server with correct permissions (Send Messages, Read Message History, Embed Links)
2. Verify **Message Content Intent** is enabled in the Discord Developer Portal under your app's Bot settings
3. The bot only responds when **@mentioned** -- it does not respond to all messages
4. Check that the bot token in settings.json is correct and has not been reset

### Feishu bot does not receive messages

**Fix**:
1. Verify event subscription is configured in the Feishu Open Platform
2. Check that the App ID and App Secret match what is in settings.json
3. Ensure the bot has been added to the relevant group or enabled for direct messages
4. Verify the event callback URL is reachable (you may need a tunnel)

### Workspace switching via chat

**Symptom**: You want to switch workspaces from the chat interface.

**Status**: The `/workspaces` chat command is not yet implemented. Workspaces can be managed through the desktop app's Workspaces tab (toggle via the "VibeAround | Workspaces" switch at the top of the UI) or by editing settings.json directly.

### Slash commands not working

**Symptom**: You type a slash command but it is not recognized.

**Status**: Slash command support is limited. Currently only `/help` is implemented. More slash commands are planned.

## Known limitations summary

| Limitation | Details |
|---|---|
| WhatsApp broken | Baileys v7 device linking upstream bug |
| No tunnel auth | Dashboard exposed without authentication |
| Hard-coded plugin paths | No dynamic plugin discovery or install |
| No release binaries | Must build from source |
| No workspace switching command | Desktop UI only; `/workspaces` not implemented |
| No session persistence | Sessions lost on restart |
| Limited slash commands | Only `/help` supported |

## Related pages

- [Channel Plugins](Channel-Plugins)
- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Tunnel Configuration](Tunnel-Configuration)
- [Architecture](Architecture)
- [Supported Agents](Supported-Agents)

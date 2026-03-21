# FAQ / Troubleshooting

This page collects common questions and first-pass troubleshooting guidance.

## The web chat connects, but agent behavior looks wrong

Check these questions first:

- is the issue about the global default agent or the active agent for the current session?
- was the agent switched for this session through a command or selector?
- is the target agent enabled in configuration?

Remember:

- changing the default agent affects future session initialization
- switching the active agent affects one current session

## A channel is configured, but it does not work

Check:

- whether the channel is enabled in `~/.vibearound/settings.json`
- whether the required credentials are present
- whether `~/.vibearound/plugins/<channel>/dist/main.js` exists
- whether the problem is channel startup or session-level routing

## The web dashboard works locally, but remote access fails

Check:

- whether a tunnel provider is configured correctly
- whether the provider-specific required fields are present
- whether the current tunnel type is temporary or expected to be stable
- whether the issue is with the tunnel layer or the dashboard itself

## I changed configuration, but current behavior did not fully change

This is often a scope issue.

Ask:

- does this change affect future sessions or the current one?
- is this a configuration-level default or a session-level active state?
- does the affected runtime component need to be started again with the new configuration?

## What is the difference between disable and delete?

In general:

- disable means the system still knows about the capability, but it should not be used for new work
- delete means the configuration or runtime object is removed entirely

## What is the difference between the web chat and IM channels?

They are different surfaces over the same runtime model.

The transport differs, but session behavior, active-agent semantics, and routing rules are intended to stay aligned.

## Related pages

- [Architecture](Architecture)
- [Configuration Model](Configuration-Model)
- [Supported Agents](Supported-Agents)
- [Channel Configuration](Channel-Configuration)
- [Tunnel Configuration](Tunnel-Configuration)

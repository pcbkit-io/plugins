# PCBKit for agents

Design electronic devices with your agent: the circuit and the board in KiCad, real parts,
firmware, a case and the files a factory needs, live in your browser. This repository holds
PCBKit's plugins for the places agents work.

## Install

**Claude Code**

```
claude plugin marketplace add pcbkit-io/plugins
claude plugin install pcbkit@pcbkit
```

Then ask for a device:

> Design a USB-C powered ESP32 weather station and show it to me.

The first time, your agent asks you to sign in to PCBKit: run `/mcp`, choose
`plugin:pcbkit:pcbkit`, and follow the link.

**Codex** (the CLI, or Codex in the ChatGPT desktop app)

```
codex plugin marketplace add pcbkit-io/plugins
codex plugin add pcbkit@pcbkit
codex mcp login pcbkit
```

The last line signs you in to PCBKit in your browser. Then start a new session and ask for a
device. The plugin browser (`/plugins`) installs it too.

**ChatGPT and Claude** (the apps): add PCBKit from the app's directory of plugins and
connectors, or as a custom connector with the address below.

**Any other agent** that speaks MCP can use PCBKit without a plugin: add the server
`https://mcp.pcbkit.io/mcp` (streamable HTTP, sign-in by OAuth).

**An agent in your browser** (ChatGPT's browser, Opera, or Chrome with WebMCP turned on) needs
nothing installed: open PCBKit and sign in, and its pages give your browser's agent the same
tools through WebMCP, called as you. Ask it for a device there.

## What is in a plugin

- PCBKit's server (`https://mcp.pcbkit.io/mcp`): the tools that design, check, route and
  export a device, in your sandbox on PCBKit, where all your devices are.
- A short skill that tells your agent when PCBKit is the right tool and how to start.

## What is where

- `pcbkit/` is the plugin Claude, Claude Code and Codex install from this repository: Claude reads
  `.claude-plugin/plugin.json`, Codex `.codex-plugin/plugin.json`, Cursor
  `.cursor-plugin/plugin.json`, all of them the server's address in `.mcp.json` and the skill in
  `skills/`.
- `openai/` has the two manifests OpenAI's directory takes (`plugin.json` with the listing,
  `mcp.json` with how the server is signed in to), kept out of `pcbkit/` on purpose: with a
  portable `plugin.json` at its root Codex gives its model only as many of a plugin's tools as fit
  its limits of size ([openai/codex#44308](https://github.com/openai/codex/issues/44308)).
- `server.json` describes the server to the
  [MCP registry](https://registry.modelcontextprotocol.io).

Everything here is made from one source in PCBKit's own repository, so that the plugins say the
same everywhere. A change belongs there: [tell us](https://pcbkit.io/support).

## License

MIT. PCBKit itself is a service: <https://pcbkit.io/terms>.

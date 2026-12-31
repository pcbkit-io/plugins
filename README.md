# PCBKit for agents

[PCBKit](https://pcbkit.io/) lets you design electronics with your agent. Work on the
schematic, KiCad board, firmware and case together in your browser.

[Play ZX Drop](https://pcbkit.io/drop), a 16-pad groovebox. Press **1** to return to
the first cue in Binary Love. Then [open the schematic](https://pcbkit.io/drop?edit=1&view=schematic)
and follow `PAD_01` from switch `SW21` to pin 21 of the `MCP23017` expander `U21`.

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

**Any agent with a terminal**, with nothing to install: have it run

```
curl -fsSL https://pcbkit.io/connect.sh | sh
```

and press Confirm on the page that opens. It has PCBKit's tools as commands in the same chat.
`~/.pcbkit/pcbkit disconnect` takes it away again, from every terminal you connected.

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
- OpenAI's directory receives a separate ZIP with its own `plugin.json` and `mcp.json`.
  A portable `plugin.json` in `pcbkit/` limits the tools Codex exposes to the model
  ([openai/codex#44308](https://github.com/openai/codex/issues/44308)).
- `server.json` describes the server to the
  [MCP registry](https://registry.modelcontextprotocol.io).

Everything here is made from one source in PCBKit's own repository, so that the plugins say the
same everywhere. A change belongs there: [tell us](https://pcbkit.io/support).

## License

MIT. PCBKit itself is a service: <https://pcbkit.io/terms>.

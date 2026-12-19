# PCBKit

Design electronic devices with your agent. Describe what you want to build, and your agent
designs it with PCBKit: it chooses real parts, draws the schematic, lays out and routes the
circuit board, checks it, writes the firmware, designs a printed case, and makes the files a
factory needs. You watch every step live in your browser, and try the device there.

## What you can ask

- "Design a USB-C powered ESP32 board with a temperature sensor."
- "Open my KiCad project from GitHub and check whether it is safe to order."
- "Make the power tracks wider and route the board again."
- "Give me the files for JLCPCB."

## Install

```
claude plugin marketplace add pcbkit-io/plugins
claude plugin install pcbkit@pcbkit
```

## How it works

Each device is a project on [PCBKit](https://pcbkit.io), worked on in a sandbox of its own with
KiCad 10 and PCBKit's tools. The first time your agent uses PCBKit you sign in with a PCBKit
account, in your browser: in Claude Code run `/mcp` and choose `plugin:pcbkit:pcbkit`; in
Codex run `codex mcp login pcbkit`; ChatGPT and Claude ask by themselves.

Your projects are ordinary KiCad files. Ask your agent for any of them and it
gives you a link to download it.

## Privacy and support

The plugin is a skill and the address of PCBKit's server. It runs nothing on your computer and
reads none of your files. Your agent's calls of PCBKit's tools go to `https://mcp.pcbkit.io/mcp`,
which keeps your projects and those calls to do the work: <https://pcbkit.io/privacy>. Questions and problems: <https://pcbkit.io/support>.

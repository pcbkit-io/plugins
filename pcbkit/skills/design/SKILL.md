---
name: design
description: "Design, change and check electronic devices with PCBKit: circuit boards as KiCad projects (schematic, placement, routing, design-rule checks), real parts by their makers' numbers, firmware run on a model of the device, a printed case, and the files a factory needs. Use when the person asks to make or change a PCB, a schematic, a KiCad project or an electronic device, to choose or look up electronic parts, to route or check a board, to try its firmware, or to get Gerbers, a bill of materials or an order ready."
---

# Designing a device with PCBKit

Each device is a project on PCBKit, in a sandbox of its own with KiCad and PCBKit's commands, and
the person watches it change live in their browser. How the work is done is the server's to say
(its instructions, and the skills it points to in the device's sandbox): follow those. This page
is only where to begin.

## Before the first call

When you can work in the person's open PCBKit tab, start there before connecting the plugin
server. The tab uses its own site and signed-in account.
Call `view` to learn what is open and how to work there. If the browser does not list these tools
directly, see `/llms.txt` on that same site and use WebMCP in the tab's page context:

```js
const tools = await document.modelContext.getTools();
const view = tools.find((tool) => tool.name === 'view');
const answer = JSON.parse(await document.modelContext.executeTool(view, {}));
```

Pass the tool object from that tab and a plain object for its arguments. Get the tools again
after a reload. Use `new_project` with `name` for a new device, `shell` in its sandbox and `show`
to present the result. Give an existing untitled device a name with `status` and `name`.
After a timeout, check `view` and `projects` before retrying creation.

Outside a PCBKit tab, use this plugin's `pcbkit` server.
If PCBKit's tools are not among yours, or a call says the person must sign in, ask them to
sign in to PCBKit (a free account, in the browser) and go on from where you were once they
have. How they sign in depends on where you run: in Claude Code, `/mcp`, then
`plugin:pcbkit:pcbkit`; in Codex, `codex mcp login pcbkit` or the plugin's page in `/plugins`;
in ChatGPT and Claude, the app asks by itself. Do not try to do the work without the tools.

## Starting

- Something new: `new_project`. A device they already have: `projects`.
- Give the person a window on the work. In a terminal, use `open` and give them the link on
  its own line. In chat, reuse the conversation's card when the server says it is showing the
  device. In the editor, work with the device already open when it is the one they mean.
- The device's files live on PCBKit, not in this folder, and all the work is done there with
  `shell`, as the server's instructions say. Nothing is designed in this folder and sent up.
- A KiCad project in a public repository: make a project, then bring the repository into the
  device's sandbox with `shell` (git is there) and lay its files at the device's root. Nothing
  is fetched onto the person's computer.
- Files the person attached in the conversation, or files on the web by their addresses, go
  into the device with `upload`.
- A KiCad project that is only on the person's computer: they bring it in themselves, on
  PCBKit's devices page (a folder or a zip dropped there becomes a device). Ask them to, then
  go on from `projects`.

## Giving the person a file

A file they ask for (a PDF, a Gerber archive, a file of the KiCad project) is `download` with
its `path`: one file a call, a link they open. Several files are made one archive in the
sandbox first (`zip`), and that is given. Never print a file's contents as text to copy it.

# PCBKit

Describe an electronic device to Claude and watch it take shape in the PCBKit editor.
Claude can choose real parts, draw a schematic, lay out a KiCad board, route the tracks,
check the design, write firmware and design a case. Try the firmware on a model of the
device before you order parts. Review the design and any unresolved checks before fabrication.

## Try it

- Make a pocket synthesizer with four colorful buttons. Let me play it in 3D.
- Design a USB-C ESP32 weather station with a display. Show me how it responds to temperature changes.
- Review my KiCad PCB from GitHub before I order it. Ask for the link and report issues without changing the design.

Sign in to PCBKit in your browser when Claude asks. For a local KiCad project, import the
folder or archive on the PCBKit devices page, then ask Claude to open it.

## Where the work happens

The plugin connects Claude to PCBKit's remote MCP server. It runs no programs on your
computer. PCBKit stores your projects and the tool calls used to work on them. A call can
include a short description of its purpose, which appears in the editor and in PCBKit's logs.

Your devices share one hosted Linux sandbox. Each has its own folder. The shell starts in
the selected folder and can read, overwrite or delete files in your other projects too.
A copy of someone else's device has a room of its own there, with that copy's folder alone.
It can reach approved sites over HTTPS. You can inspect commands and file changes in the editor.

## What Claude can do with your account

Claude can bring attachments and files from the web into a project and give you links
to project files that expire after a week. At your request it can share a device by link,
make it public or private, delete devices you name, change interface settings or ask PCBKit
for more computing time, devices or storage.

The feedback tool sends PCBKit a short report or idea without your messages or files.
For the privacy policy and support, see the links in PCBKit's directory listing.

The AI app connector lets an AI app you already use, such as ChatGPT, Claude or Codex, work in the project you have open in Sequence. Nothing AI is built into Sequence itself. The connector only edits the project when you ask the app to.

The connector is ticked in the installer and starts with Sequence. It only listens on your own computer, and it refuses anything that doesn't have its key.

## Connecting an app

Open **Plugins > Manage plugins** and click **Connect an AI app** next to the AI app connector. It opens a note with ready-made settings for each app:

| App | How it connects |
|---|---|
| Claude Desktop | Runs `Sequence.exe --mcp`, which opens Sequence if it isn't running |
| Claude Code | Connects over HTTP with the address and key, or uses the same command |
| ChatGPT desktop and Codex | The same `Sequence.exe --mcp` command, added as an MCP server |
| ChatGPT on the web | Needs a public HTTPS tunnel such as `cloudflared`, with the key in the address. Anyone who has that address can edit your open project, so keep it private |

ChatGPT's menu names change between versions, so the note says where to look rather than giving exact clicks.

## What the app can do

It can read the project, and add, move, trim and remove clips, add titles and markers, change clip settings, add keyframes, move the playhead and set the marked range. Every change is an ordinary undo step, so **Ctrl+Z** takes it back.

## Turning it off

**Plugins > Commands** turns the connector off, or makes a new key that disconnects every app you've connected. To remove it completely, click **Remove** next to it in **Plugins > Manage plugins > Built in**.

Developers can find the details in the [plugin API reference](https://github.com/zlpds/Sequence/blob/main/docs/PLUGIN_API.md#connecting-an-ai-app-mcp).

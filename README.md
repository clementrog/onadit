<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/icon-dark.png">
  <img src=".github/icon.png" width="112" alt="">
</picture>

# Onadit

Onadit is a Mac app that keeps the chats you import, and your Claude Code and Codex sessions once you turn on capture, in a searchable archive on your Mac.
Claude Code, Codex, Cursor and any MCP client that can start a local process search it for your earlier decisions, so you explain your project once.

[Download for Mac](https://onadit.com/download) | [Docs](https://onadit.com/docs) | [Privacy](https://onadit.com/docs/privacy) | [onadit.com](https://onadit.com)

<p align="center">
  <img src=".github/onadit-app.png" width="100%" alt="The Onadit app: how often your agents recalled your memory over 30 days, their latest questions, and the conversations kept on your Mac">
</p>

## What this repository holds

This repository holds the signed macOS installer for Onadit (in [Releases](https://github.com/clementrog/onadit/releases)) and this README. The source code is not published here.

- Mac only: Apple silicon and macOS 14 or later. It does not install on Intel Macs
- Signed with a Developer ID certificate and notarized by Apple. Each release lists the package's SHA-256
- Free for 7 days, then €5 a month until 31 December 2026 and €9 a month after, excluding VAT. Every install gets the trial, whatever key it uses. The 7 days start the first time one of your agents recalls something from Onadit, or 7 days after you install it if none has. After the trial, without a license, your agents can no longer recall from Onadit; capture keeps saving sessions, and your archive stays on your Mac and searchable in the app. See [Free trial and license](https://onadit.com/docs/license)

## Install

1. Download `Onadit.pkg` from [onadit.com/download](https://onadit.com/download) or from the latest [release](https://github.com/clementrog/onadit/releases/latest)
2. Open it. It installs for your user only, with no admin password
3. Onadit.app opens. Import past chats and connect your agents. Capture of new sessions is off until you turn it on, and needs Claude Code or Codex installed and signed in. Search by meaning is optional

Full steps: [Install](https://onadit.com/docs/install) and [Quickstart](https://onadit.com/docs/quickstart).

## Connect your agents

Use the Connect button for each tool in Onadit.app, or one command in Terminal:

```sh
~/.rift/bin/onadit mcp install --client claude-code   # or codex, cursor, claude-desktop
~/.rift/bin/onadit mcp install --all                  # all 4
```

It points the agent at the Node and MCP server installed with the app, backs up the config file first and keeps your other servers. Restart the agent afterwards.

To add it by hand instead, install Onadit for Mac first: the MCP server only relays to the Onadit engine on your Mac. The entries below start it from npm, so they need Node 20.19 or later on your `PATH`.

**Claude Code**

```sh
claude mcp add --scope user onadit -- npx -y onadit mcp serve
```

**Codex**

```sh
codex mcp add onadit -- npx -y onadit mcp serve
```

Or add this to `~/.codex/config.toml`:

```toml
[mcp_servers.onadit]
command = "npx"
args = ["-y", "onadit", "mcp", "serve"]
```

**Cursor**: add the `onadit` entry inside `mcpServers` in `~/.cursor/mcp.json`, next to your other servers.

```json
{
  "mcpServers": {
    "onadit": {
      "command": "npx",
      "args": ["-y", "onadit", "mcp", "serve"]
    }
  }
}
```

If Cursor reports that `npx` is missing, use the Connect button in Onadit.app instead: that entry uses the Node installed with the app.

There is no API key in the entry. Other MCP clients that can start a local process take the same command. See [Connect an agent](https://onadit.com/docs/connect).

## Tools

Onadit's MCP server has 10 tools.

| Tool | What it does |
|---|---|
| `onadit_context_pack` | Gets context before a task: earlier decisions, project rules and matching past conversations, in a few KB |
| `onadit_search` | Looks for something specific across your conversations, digests and project files |
| `onadit_conversations_search` | Filters past conversations by source, topic, decision or date |
| `onadit_open_evidence` | Opens the full passage behind a result, and records that it was opened |
| `onadit_save` | Files a session or a note in the archive |
| `onadit_log_outcome` | Records which passages a task actually used |
| `onadit_status` | Shows what Onadit holds and which tool to use for which job |
| `onadit_source` | Records your answer to the one optional question, "Where did you find Onadit?", once, after the agent asks you |
| `onadit_why_evidence` | Shows what Onadit recorded about one passage |
| `onadit_forget_evidence_feedback` | Resets what Onadit recorded about one passage, without deleting the passage |

Each tool's inputs and outputs: [MCP tools](https://onadit.com/docs/mcp-tools).

## Privacy

- Your conversations and the search index stay on your Mac. No Onadit account is needed
- A fresh install uses keyword search and makes no AI calls until you turn on search by meaning or capture
- Once at install, Onadit sends a stable code derived from your Mac's hardware ID, with the app version, to check the free trial. It contains no conversation content
- Search by meaning is off until you turn it on. Then the text Onadit indexes and the searches are sent to Voyage's models to be embedded, with a key Onadit gives you or your own. Turned on in the app, it also sends your existing archive once
- Capture is off until you turn it on. It sends sessions to Claude Code or Codex, under your own account, to judge and summarise them
- What an agent retrieves from Onadit enters that agent's chat, and goes to its provider like the rest of the chat. With the session hooks, which come on when you connect Claude Code or Codex, a short project note also enters each new session
- Asking Onadit for its search key sends a random install ID, with no content, name or email. With that key and a license, the license and the install ID go to the key service about once a day
- With a license, Onadit sends the license, and nothing else, to onadit.com about once a day to check the subscription. Your answer to "Where did you find Onadit?" is sent once, if you give one
- When older history could be reorganised, the app asks onadit.com for that offer's price and terms. The request carries nothing about your install or your archive. The offer is not on sale yet
- Feedback is off by default. If you turn on the feedback relay, your `onadit feedback` notes reach me with a random install ID, versions and optional health information, and your email if you shared one. Sharing an email when you turn the relay on also sends it once, with the install ID and versions
- The app checks `registry.npmjs.org` for a newer version at start and about once an hour. That request carries no content and no ID
- No usage counters, no analytics, no crash reports

Every network call, one by one: [What leaves your Mac](https://onadit.com/docs/egress). In plain words: [Privacy](https://onadit.com/docs/privacy).

## Support

Questions and bugs: support@onadit.com.

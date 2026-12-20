<p align="center">
  <img src="plugins/baalda/assets/icon.png" alt="Baalda" width="96" height="96">
</p>

<h1 align="center">Baalda Skills</h1>

<p align="center">
  Claude skills and the Baalda connector in one plugin: set up, audit and run your Baalda vault as a second brain.
</p>

<p align="center">
  <a href="https://baalda.com">Website</a> ·
  <a href="https://github.com/naveedharri/baalda">Baalda app</a> ·
  <a href="#install">Install</a> ·
  <a href="#skills">Skills</a> ·
  <a href="https://github.com/naveedharri/baalda-skills/issues">Issues</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Claude%20Code-plugin-8A63D2.svg" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/MCP-Baalda%20connector-111111.svg" alt="Baalda MCP connector">
</p>

## What it is

Turn a [Baalda](https://baalda.com) vault into a second brain that Claude helps run. Baalda is a team second-brain app: plain Markdown files on your disk, edited together in real time, and read and written by your AI like a teammate. This repo is a Claude plugin marketplace with one plugin, `baalda`. It connects Claude to your vault through the Baalda connector and gives it four skills for setting that vault up, auditing it, keeping it current, and answering questions about Baalda itself.

## Install

In Claude Code, add this marketplace and install the plugin:

```
/plugin marketplace add naveedharri/baalda-skills
/plugin install baalda@baalda-skills
```

The first time a skill uses the connector, Claude asks you to sign in to Baalda and pick a vault. To update later, run `/plugin marketplace update baalda-skills`.

## Quick start

1. Open your Baalda vault folder in Claude Code.
2. Run `/baalda:second-brain` to build and personalize your Personal or Team Second Brain.
3. Run `/baalda:optimizer` any time to check it and get fixes.
4. Run `/baalda:operator` to schedule an agent that keeps it up to date.
5. Ask anything about Baalda, or run `/baalda:baalda-guide`.

## Skills

| Skill | Command | What it does |
|-------|---------|--------------|
| Second Brain | `/baalda:second-brain` | Builds your second brain inside a Baalda vault (folders, system files, per-folder routing indexes, starter context), then interviews you so everything is personalized. Two modes: Personal Second Brain (default) or Team Second Brain. A vault started from a Baalda template keeps its folders and gets filled in with your work. |
| Optimizer | `/baalda:optimizer` | Audits the vault against 10 frameworks: CLAUDE.md quality, wiki structure, compression, context rot, memory, progressive disclosure, hygiene, cross-file synthesis, architecture and discoverability, plus Claude 5 rule rewriting. Every finding comes with a concrete fix you can apply now or save to a plan. Saves one HTML report. |
| Operator | `/baalda:operator` | Builds a personalized Operator prompt that keeps the vault current on a recurring cadence, then schedules it. It reads your `Context/` and `CLAUDE.md` first and only asks for what is missing: cadence, connectors, who gets escalation DMs, budgets and signature. |
| Baalda Guide | `/baalda:baalda-guide` | Answers questions about Baalda in plain language: features, file formats, sync, offline use, sharing, permissions, version history, AI and MCP, pricing, platforms and self-hosting. |

Second Brain, Optimizer and Operator run only when you call them by their command. Baalda Guide also starts by itself when you ask a question about Baalda.

## How it treats your vault

- Second Brain, Optimizer and Operator keep every note's `doc_id` intact. Moves, renames and deletes go through the Baalda app or the Baalda MCP tools (`move_note`, `move_folder`, `delete_note`), so notes keep their history, backlinks and sharing.
- The skills never read, write or index `<vault>/.context/`, where Baalda keeps its own index and sync data.
- Before any bulk change, the skills suggest taking a vault checkpoint (Vault settings, Versioning) so you can roll back.

## Data and network use

This plugin contains skill instructions, HTML templates and one remote MCP server declaration: Baalda's own connector. It ships no hooks, scripts or executables, and it has no telemetry.

What the skills read, write and fetch:

- **Baalda connector.** The plugin connects to Baalda's MCP server at `https://api.baalda.com/api/mcp`. You sign in with your Baalda account and pick a vault on Baalda's consent screen. Vault reads and writes, including note moves, renames and deletes, go through this connector, and it can only reach what your Baalda account can see. Baalda's [privacy policy](https://baalda.com/privacy) covers the data it handles.
- **Your vault.** The skills read and write Markdown files in the Baalda vault you run them from, using local file tools or the Baalda connector. Second Brain writes the details you give it (your name, role, team, business, projects) into notes in your vault.
- **Links and files you provide.** During Second Brain setup you can paste links or point at files and folders. Claude reads those to personalize the vault.
- **Baalda documentation.** Baalda Guide fetches public docs from `https://raw.githubusercontent.com/naveedharri/baalda/main/` and pages on `https://baalda.com`. These are read-only requests that carry no vault content.
- **Google Fonts.** The Optimizer's HTML report loads fonts from `fonts.googleapis.com` and `fonts.gstatic.com` when you open it in a browser.
- **Your own connectors.** Operator detects which connectors you already have in Claude (for example a transcript tool like Fireflies, or a chat tool like Slack) and runs one read-only check on each. Nothing is sent during that check. If you enable a chat connector, the scheduled Operator can send escalation DMs to the one person you name, within the DM budget you set.
- **Scheduling.** Operator saves the rendered prompt in your vault and registers it as a recurring routine through Claude's schedule feature, so the prompt runs on the cadence you choose.

## Requirements

- A Baalda vault (desktop app or a synced vault). Get Baalda at [baalda.com](https://baalda.com).
- A Baalda account to sign in to the included Baalda connector, which lets the skills move and rename notes safely. If you self-host Baalda, add your own server's MCP endpoint (`<your-server>/api/mcp`) instead.
- Optional for Operator: the connectors you want it to use.

## Repository layout

```
.claude-plugin/marketplace.json   the marketplace (one plugin)
plugins/baalda/
  .claude-plugin/plugin.json      the plugin
  .mcp.json                       the Baalda connector (https://api.baalda.com/api/mcp)
  skills/                         second-brain, optimizer, operator, baalda-guide
```

## Support

Open an issue at [github.com/naveedharri/baalda-skills/issues](https://github.com/naveedharri/baalda-skills/issues).

## License

MIT. See [LICENSE](LICENSE).

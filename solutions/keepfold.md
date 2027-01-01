# Keepfold

## Snapshot

- Website / docs: https://github.com/alenissacsam-2/keepfold#readme
- Repo: https://github.com/alenissacsam-2/keepfold
- Package: https://pypi.org/project/keepfold/
- Company / maintainer: alenissacsam-2 on GitHub
- Status: Released, version 1.0.0. Windows installer, plus install from source or `uv tool install keepfold` on macOS and Ubuntu.
- Open source: Yes, MIT-licensed repository. The separate `keepfold-business` team server package under `ee/` has its own source-available license and needs a paid subscription for business use.
- Deployment: Local. Notes live in a folder the user picks on their own computer. No account, no cloud service.
- Primary users: Students and individuals who want one memory shared by several AI apps; coding-agent users
- Best second-brain role: Local workspace of plain Markdown and JSONL files that several AI apps read and write through MCP
- Last reviewed: 2027-01-01

## One-line Summary

Keepfold keeps notes, decisions, saved AI chats and imported history as plain Markdown and JSONL files in a folder the user chooses, and lets Claude Desktop, Claude Code, Cursor, Codex and Gemini CLI read and add to the same notes through an MCP server.

## Second-Brain Fit

Keepfold fits when the second brain should be one local folder that several AI apps share, and the user wants to open, edit, back up and forget what is in it without a hosted service. It also has a study mode (spaced repetition with FSRS-6) that people who do not study never see.

It is closest to [obsidian-wiki](obsidian-wiki.md), [Obsidian/Logseq + AI bridge](obsidian-logseq.md) and [Mnemosyne](mnemosyne.md) in this repo: local files like the first two, with a built-in MCP server and desktop app like neither. It has no hosted option and the free editions have no team sharing.

## Capabilities

| Area | Evaluation |
|---|---|
| Deployment / ownership | Local only. The vault is a folder of Markdown notes and JSONL logs chosen by the user, and settings live in `~/.keepfold/`. README and `docs/PRIVACY.md` state no account and no telemetry. The app's update check is off until the user turns it on. |
| Context capture | Built-in and import-driven. Claude Code, Cowork and Claude desktop chats are saved as pages without a model; older claude.ai, ChatGPT, Gemini and Perplexity exports can be imported. Other imports: Obsidian, Notion and plain folders, calendars, documents (PDF, Word), git projects, reading highlights, browser history and more. AI apps add notes, decisions and facts through MCP tools. |
| Knowledge organization | Linked pages in the vault for notes, decisions, projects, sources, people and facts about the user, with topics, a catalog and a brain graph view in the app. Night filing (on by default) files pages and chats it is sure about into topics and leaves the rest as review cards. |
| Memory evolution | Partial. What a chat infers about the user is saved as a guess that AI apps see marked "(ask)". Near-duplicate lines collapse and a newer line can replace the one it says it replaces; each change can be undone. Review asks about at most five things a day. Mastery and recall states are recomputed from an append-only event log, never stored. |
| Retrieval / use | Search combines keywords and meaning (local embedding model, downloaded once on request). It reads date, site and count words in English, Hindi and Malayalam. Repo-published benchmarks exist in `docs/benchmarks/`; they are maintainer-produced, not independent. |
| Agent activation / write-back | Built-in MCP server. Claude Code gets a first-message context brief; Cursor, VS Code and Codex get core lines in their rules file; Gemini CLI is supported. Claude Desktop, Claude Code, Cursor, Codex and Gemini CLI can write notes, decisions and facts back. ChatGPT and Gemini on the web have no Keepfold tools, so the user pastes a context pack. |
| Personal / team scope | Personal is built in. Each app's agent profile sets which scopes it may read, and Spaces (for example School, Work, Family) can be ticked per app. Private pages are left out of search, recall and context for AI apps. Team sharing is not in the free editions; it is the separate Keepfold Teams server package (`keepfold-business`). |
| Feedback / correction | Built-in. Every note is an editable file. `keepfold correct` previews every place a wrong claim lives and changes nothing until approved. `keepfold forget` removes a page or line from notes, event log, search index and vectors and prints a receipt that names what it cannot reach (git history, backups). `keepfold undo <session>` reverts one chat's changes, and the app shows a pop-up with Undo when an AI app saves something. |
| Activation evidence | Partial. The app's "What AI apps were told" view lists what each app was served in its first calls, and its searches and reads, as page ids with call times. It keeps the last 500 calls and the last 1,000 searches and reads. It shows what was served, not what the model used. |
| Privacy / control | Local-first. Servers listen on 127.0.0.1 only. What a tool returns goes to the AI app in use, so a cloud app sees what its profile allows. Private pages never reach cloud AI apps. ID numbers (Aadhaar, PAN, passport, card) are masked in what cloud apps receive. Export: the vault is plain files, and `keepfold backup` zips it with history. Audit: the vault keeps its own git history (user's choice) and an append-only event log. |
| Setup / operations | Low to medium. Windows installer (not code-signed yet, so SmartScreen warns) or `uv tool install keepfold`, then `keepfold setup`; Connect AI apps writes the MCP config. Time to first memory: not documented. The installer needs the internet once for a few minutes. Semantic search needs a one-time model download. |

## Strengths

- Plain Markdown and JSONL files that any editor, Obsidian or git can open.
- No account and no telemetry; servers bind to the local machine only.
- One MCP server for several AI apps, with per-app read scopes and Spaces.
- Forget and correct commands that show a receipt or a preview.
- Search in English, Hindi and Malayalam.

## Limitations

- The Windows installer is not code-signed. macOS (14+, Apple silicon) and Ubuntu (24.04+) are supported from 0.7.0.
- The free editions have no team sharing. A team server exists only as the separate `keepfold-business` package under a different license.
- Hindi and Malayalam screens are machine drafts.
- The activation view shows what was served to an app, not what the model used.
- Semantic search needs a one-time model download.
- The benchmark numbers in the repo are maintainer-published.

## Best For

- People who use more than one AI app and want them to share one local memory.
- Students who want notes and spaced-repetition study in the same folder.
- Users who want to inspect, edit, back up and forget their data with plain files and commands.

## Not Ideal For

- Teams that need shared workspaces and admin controls without a separate package and paid license.
- Users who want a hosted service or sync handled by a vendor.
- Users on ChatGPT or Gemini on the web who want tool-based write-back, since those apps only get pasted context packs.

## Tradeoffs

Keepfold trades hosted convenience for local ownership. The user installs it, connects each AI app and keeps the folder safe. In return the notes are plain files, and nothing leaves the computer except the AI app's own calls. Compare with obsidian-wiki and Obsidian/Logseq + AI bridge for a user-built vault, and with Mnemosyne for a developer-run memory backend.

## Official Setup / Evaluation Links

- README and install: https://github.com/alenissacsam-2/keepfold#install
- Guide: https://github.com/alenissacsam-2/keepfold/blob/main/docs/GUIDE.md
- Privacy: https://github.com/alenissacsam-2/keepfold/blob/main/docs/PRIVACY.md
- MCP tools: https://github.com/alenissacsam-2/keepfold/blob/main/docs/tools.md
- Forget: https://github.com/alenissacsam-2/keepfold/blob/main/docs/FORGET.md

## Sources

- https://github.com/alenissacsam-2/keepfold
- https://github.com/alenissacsam-2/keepfold/blob/main/README.md
- https://github.com/alenissacsam-2/keepfold/blob/main/docs/PRIVACY.md
- https://github.com/alenissacsam-2/keepfold/blob/main/docs/GUIDE.md
- https://github.com/alenissacsam-2/keepfold/blob/main/docs/FORGET.md
- https://github.com/alenissacsam-2/keepfold/blob/main/docs/TEAM.md

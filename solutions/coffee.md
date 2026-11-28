# Coffee

## Snapshot

- Website / docs: https://coffeetext.app and https://coffeetext.app/help
- Company / maintainer: Pedro Thomaz (solo developer, Portugal)
- Status: Active, paid app with a 14-day free trial
- Open source: No (closed-source app)
- Deployment: Native Mac app (macOS 15+), plus iPhone/iPad and a web version; notes are plain `.md` files in a folder the user chooses; the MCP server is bundled with the Mac app and runs on the Mac
- Primary users: Individuals who want their own Markdown files to be the notes that both they and AI tools work on
- Best second-brain role: Local Markdown notes workspace that AI apps can read and edit over MCP, with every AI edit reviewable
- Last reviewed: 2026-11-28

## One-line Summary

Coffee is a native Markdown notes app that keeps notes as plain `.md` files in your own folder and exposes them to Claude, Cursor and other MCP clients, so AI agents read and write the same notes you do.

## Second-Brain Fit

Coffee fits readers who want a human-owned, file-based source of truth that AI tools can use directly, without a separate memory service. The knowledge base is the folder of Markdown files, so nothing is locked into a database. It is not an automatic collector or a self-evolving memory layer: context enters through notes written by the user or by an agent, and there is no background consolidation.

## Capabilities

| Area | Evaluation |
|---|---|
| Deployment / ownership | Local files. Notes are plain `.md` files in a folder the user picks; other Markdown apps can open the same folder. Closed-source app. |
| Context capture | Manual note-writing by the user, or note creation by an AI app over MCP. Meeting notes can be recorded on the Mac with no bot joining the call; the notes are worked out on the Mac. No automatic connectors for chats, mail or other apps. |
| Knowledge organization | Folders and tags as written in the files. No automatic organization. |
| Memory evolution | User- and agent-driven edits only; no automatic consolidation, dedupe or refresh loop. |
| Retrieval / use | In-app search. Over MCP, AI apps can list, search and read notes, and use a calculate tool for sums written in plain words. No semantic recall is documented. |
| Agent activation / write-back | Built-in MCP server in the Mac app (Settings › Connect AI apps), off until turned on. One-click install for Claude for Mac; other MCP clients such as Cursor can connect. Read and edit permissions are separate ticks. |
| Personal / team scope | Personal. AI access can be limited to listed folders, and notes with chosen tags can be hidden from AI apps. Team workspaces: Unknown. |
| Feedback / correction | When an AI tool changes a note's file, Coffee shows each change in the note and the user keeps or undoes it, one at a time or all at once. Coffee keeps a version before an AI app replaces a note. |
| Privacy / control | Files stay in the user's folder. MCP access is opt-in and scoped by permission, folder and hidden tags; private notes stay hidden from AI apps by default. |
| Setup / operations | Low. Install the app, choose a notes folder, turn on Connect AI apps. |

## Strengths

- The second brain is a plain folder of Markdown files that people and agents share; nothing is locked in.
- Built-in MCP server lets AI apps read and write notes without a plugin or a separate service.
- Every AI edit to a note can be reviewed and kept or undone in the note.
- AI access is scoped by read/edit permission, folders and hidden tags.

## Limitations

- Capture is manual or agent-written; no automatic ingestion from other sources.
- No automatic memory evolution (consolidation, dedupe, refresh).
- The MCP server runs with the Mac app; iPhone, iPad and web do not provide it.
- Paid app after the trial (€3/month, €29/year, or €79 once with two years of updates); closed source.

## Best For

- Mac users who want their notes to stay ordinary Markdown files while Claude or Cursor works on them.
- People who want to review each AI change to a note before keeping it.
- Workflows where a human-curated folder is the source of truth for AI tools.

## Not Ideal For

- Users who need automatic context capture from chats, mail, apps or calendars.
- Teams that need shared permissions and multi-user governance.
- Users who need semantic recall or self-updating memory without writing notes.
- Windows or Linux users who need the MCP server.

## Tradeoffs

Coffee keeps ownership and inspectability high by making the folder of Markdown files the whole brain, and puts a review step on AI edits. The tradeoff is automation: capture and upkeep are done by the user or by agents writing notes, with no built-in memory evolution.

## Official Setup / Evaluation Links

- [Coffee](https://coffeetext.app)
- [Connecting AI apps over MCP](https://coffeetext.app/help#mcp)
- [Reviewing AI edits](https://coffeetext.app/help#review)
- [How to connect your notes to AI tools](https://coffeetext.app/blog/connect-notes-to-ai-mcp)

## Sources

- [Coffee help: Connecting AI apps over MCP](https://coffeetext.app/help#mcp)
- [Coffee help: Reviewing AI edits](https://coffeetext.app/help#review)
- [coffeetext.app](https://coffeetext.app) (platforms, pricing, trial)
- Maintainer-written profile: I make Coffee.

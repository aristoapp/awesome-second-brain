# Gistr

## Snapshot

- Website / docs: https://gistr.so, [MCP setup docs](https://docs.gistr.so/en/help/articles/9991805-connect-ai-assistants-mcp)
- Company / maintainer: Gistr (GISTR TECHNOLOGIES PRIVATE LIMITED)
- Status: Active
- Open source: No (closed-source hosted product; no public repository for the MCP server)
- Deployment: Hosted SaaS with web app, Chrome and Firefox extension, iOS and Android apps, and a remote MCP server at `https://ai.gistr.so/mcp` (OAuth 2.1 with dynamic client registration)
- Primary users: Students, researchers, self-directed learners, educators, and professionals who learn from videos, articles, PDFs, and podcasts
- Best second-brain role: Source-grounded AI notebook that turns saved web content into cited answers, notes, and study material, with MCP access from AI assistants
- Last reviewed: 2026-11-30

## One-line Summary

Gistr is a hosted AI notebook where users save videos, articles, PDFs, and podcasts, ask questions that return citations to the exact timestamp or page, keep notes beside each source, and generate flashcards and quizzes, with an MCP server that exposes the library to AI assistants.

## Second-Brain Fit

Gistr fits a learner-oriented second brain built from what you watch and read. Capture is source-first: you or the browser extension add links and files, and answers stay tied to those sources through citations. It is not a general agent memory layer for chat history or app activity, and the public documentation does not describe automatic consolidation of memory across sources. The MCP server lets Claude, ChatGPT, Claude Code, Cursor, and VS Code read the library and add to it.

## Capabilities

| Area | Evaluation |
|---|---|
| Deployment / ownership | Hosted SaaS only. Closed source. No self-hosted or local mode documented. |
| Context capture | Save links, files, YouTube videos and playlists, podcasts, web articles, and PDFs from the web app, the Chrome and Firefox extension, and the iOS and Android apps. The extension can optionally auto-save browser bookmarks, the Reading List, and content opened on YouTube, Medium, Substack, and X. Everything lands in an Inbox. |
| Knowledge organization | Collections, folders, and threads of sources; chapters and key moments for long video and podcast sources; auto-highlights; user notes linked to source timestamps or highlights. Search across the saved library. |
| Memory evolution | Unknown. No documented automatic consolidation, deduplication, or refresh loop across the library. |
| Retrieval / use | Chat over one source, several chosen sources, and the web. Answers carry citations to the video timestamp or document page. Select-text explain actions. Study plans, flashcards, and quizzes with spaced repetition. Can generate presentations, documents, infographics, carousels, and audio from sources. |
| Agent activation / write-back | Remote MCP server (`https://ai.gistr.so/mcp`, OAuth 2.1 with dynamic client registration) for Claude, ChatGPT, Claude Code, Cursor, and VS Code. Per the consent screen, an assistant can read the profile, threads, collections, and inbox, turn links into threads (uses credits), add notes, and organize collections. Requires a verified (non-guest) Gistr account. The full tool list is not published in the docs. |
| Personal / team scope | Personal library. Sharing by view-only link. A dedicated team workspace model is not documented. |
| Feedback / correction | Notes are editable. Collections and sources can be reorganized in the app. Citations let users check each claim against the source. |
| Privacy / control | Export to PDF, Markdown, and PowerPoint. MCP access can be disconnected in Settings. See the [privacy policy](https://gistr.so/privacy-policy). Other controls (retention, deletion, data location) are Unknown from public docs. |
| Setup / operations | Low. Sign up, then add the MCP URL as a custom connector (or `claude mcp add --transport http gistr https://ai.gistr.so/mcp/` in Claude Code) and approve access. No local infrastructure. |

## Strengths

- Citations point to the timestamp or page in the source, so answers can be checked quickly.
- Capture covers video, podcast, article, and PDF sources, with an extension and mobile apps.
- Study tools (flashcards, quizzes, study plans) sit in the same product as the library.
- Remote MCP server with OAuth 2.1 and dynamic client registration works with several major AI clients without local setup.
- Free plan available, with 500 credits per month and unlimited saved sources and notes.

## Limitations

- Hosted-only and closed source.
- The MCP surface is narrower than a full notes API: the docs list read, add-note, link-to-thread, and organize actions, and the tool list is not published.
- Turning links into threads through MCP uses credits, and guest accounts cannot connect.
- No documented automatic memory consolidation or graph-style reasoning across sources.
- No documented team workspace; sharing is view-only links.

## Best For

- Learners and researchers who build a library from videos, articles, PDFs, and podcasts and want cited answers and study material.
- Users who want to ask about saved sources, save links, and add notes from inside Claude, ChatGPT, Cursor, or VS Code.

## Not Ideal For

- Users who need self-hosting or local-only storage.
- Users who need automatic capture of chats, calendars, email, or app activity.
- Teams that need shared workspaces with member permissions.

## Tradeoffs

Gistr optimizes for source-grounded learning: capture, cited questions, notes, and recall in one hosted product. The tradeoff is scope and control. It is not an agent memory layer, it is hosted-only, and its MCP access is limited to what the consent screen lists.

## Official Setup / Evaluation Links

- [Gistr](https://gistr.so)
- [Connect AI assistants (MCP)](https://docs.gistr.so/en/help/articles/9991805-connect-ai-assistants-mcp)
- [Chrome extension](https://chromewebstore.google.com/detail/iajpkfcbblghbmmnkhjgcpgngklggabo)
- [Firefox add-on](https://addons.mozilla.org/en-US/firefox/addon/gistr-ai-notes-highlights/)
- [iOS app](https://apps.apple.com/in/app/gistr-save-learn-recall/id6765632378)
- [Android app](https://play.google.com/store/apps/details?id=so.gistr.app)

## Sources

- [Gistr website](https://gistr.so)
- [Gistr help: Connect AI assistants (MCP)](https://docs.gistr.so/en/help/articles/9991805-connect-ai-assistants-mcp)
- [Chrome Web Store listing](https://chromewebstore.google.com/detail/iajpkfcbblghbmmnkhjgcpgngklggabo)
- [Gistr privacy policy](https://gistr.so/privacy-policy)

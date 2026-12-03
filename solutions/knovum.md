# Knovum

## Snapshot

- Website / repo: https://github.com/madebyzan/knovum · https://madebyzan.github.io/knovum/
- Company / maintainer: Zane (@madebyzan), solo open-source maintainer
- Status: Active public repo with frequent releases
- Open source: Yes (MIT)
- Deployment: Desktop app for macOS 14+ (Apple Silicon and Intel) and Windows 10 version 2004+ (x64). No server component and no hosted cloud. The library lives in local application data.
- Primary users: Researchers, students, and people working from a pile of mixed material — interview recordings, PDFs, clippings, notes
- Best second-brain role: Local-first AI knowledge workspace — connect what you know, create what's next. The sources, the connections, the cited answers, and the finished work all stay in one place
- Last reviewed: 2026-12-03
- Reviewed evidence: Public repo `README.md`, `docs/analytics.md`, and release notes. This profile is written by the project's maintainer, so read it as a first-party description.

## One-line Summary

Knovum is a local-first AI knowledge workspace — notes, PDFs, saved webpages, recordings and video come together in one space, so you can connect what you know, go deeper with AI, and turn that knowledge into cited answers and finished work.

## Second-Brain Fit

Knovum's angle is the whole arc — collect, connect, explore with AI, create — with the sources themselves living in the brain. Audio and video included — you paste a link, drop a PDF, record a meeting, and the material is stored, transcribed and indexed locally rather than referenced from somewhere else. On the canvas you arrange it into sections and optionally promote parts of it into claims, evidence, questions and decisions linked by relationships such as supports, contradicts, or answers — structure you can use as much or as little as the work needs. The payoff is what you make from it — the same material turns into a document, an image, a subtitled video or a voiceover that records what it was built from.

What that buys is a checkable answer. A citation carries a location — a PDF page opens in the built-in reader with the passage highlighted, a recording citation seeks to that moment, a note citation lands on the heading. Citations also carry the source revision they quote, so when you edit the source the citation is marked detached instead of quietly pointing at text that has moved. That is the failure mode most note-app-with-AI-chat setups hide, and for a second brain it matters more than answer fluency. Generated work — a document, an image, a subtitled video, a voiceover — records the inputs and revisions it came from, so output stays traceable back to the material.

The honest limit is scope — it is one person's machine. There is no sync service, no multi-user workspace, and nothing consolidates or dedupes on its own.

## Capabilities

| Area | Evaluation |
|---|---|
| Deployment / ownership | Native desktop app for macOS and Windows. Linux and Windows on ARM are not supported yet. Content, extracted text, search indexes and backups stay in local application data. No Knovum account and no Knovum cloud. A complete Space can move between machines as a portable `.knovumspace` package. |
| Context capture | Markdown and rich notes, pasted links saved as webpage or video copies (YouTube, Bilibili, TikTok, Vimeo), PDFs, Office documents, images, code, and ordinary files. Audio and video recordings transcribe on-device with timestamps and speaker labels, and system-wide push-to-talk dictation inserts text into whichever app is frontmost. An Inbox gives new material somewhere to land before it is organized. |
| Knowledge organization | Sources and notes sit spatially in sections and groups with tags, saved views, and an outline for navigation. Six built-in object types — Concept, Question, Claim, Evidence, Experiment, Decision — plus custom types, connected by relationships such as supports, contradicts, answers, depends on, supersedes, derives from. |
| Memory evolution | Partial. Knowledge checks flag unsupported or contested claims, evidence with nothing behind it, answered questions, and notes whose sources have changed. There is no automatic consolidation, dedupe, or embedding-driven refresh. The user or a connected agent does that work. |
| Retrieval / use | Keyword and semantic search run on-device across one Space or the whole library. Answers cite the passages they rely on, and each citation resolves into its source at the page, time range, or heading — and is tied to the revision it quoted, so it is marked detached when the source is edited rather than pointing at moved text. |
| Agent activation / write-back | A loopback-only MCP server exposes a Space to desktop agents, and outbound MCP servers can be attached as agent extensions. Desktop agents already installed on the machine connect through the Agent Client Protocol with their own sign-in and tools. A Builtin Agent can plan with todos, research a Space read-only, or apply changes through validated atomic change sets. |
| Personal / team scope | Single-user, single-machine. Spaces partition projects or domains. There is no multi-user workspace or permissioning. Sharing means exporting a Space or handing over files. |
| Feedback / correction | Direct manipulation of the layout and the source reader. Following a citation shows what an answer was built from, and detached citations are visible as detached. Editing, keyword and semantic search, transcription, OCR and the image tools work offline after their models are downloaded. |
| Privacy / control | The library lives on your own machine. For answers and generation you pick the provider — a cloud account, a local endpoint such as Ollama, or a desktop agent — and a cloud call sends only the context that task needs. Model weights are verified against pinned SHA-256 digests and can be deleted. Usage analytics is on by default. At most one app-start event per install per day carries a pseudonymous install ID, app version and platform, with an opt-out in Settings → About that clears the local identifier. |
| Setup / operations | Installer from GitHub Releases. Builds are not yet Apple-notarized or Authenticode-signed, so macOS and Windows ask you to confirm the first launch. Model files download on first use, which needs disk space. An `HF_ENDPOINT` mirror can be set where Hugging Face is hard to reach. |

## Strengths

- Sources are first-class, so a citation is a location in something you actually hold rather than a paraphrase of a chunk.
- Citation staleness is surfaced — edit a source and the derived claims stop pretending.
- Audio and video are inside the brain, with timestamps and speaker labels, not a separate transcription step.
- Capture, search, transcription, OCR and generation-from-selection all work offline after installation.
- Agent access goes both ways — it serves a Space over MCP and can drive a desktop agent over ACP.
- Generated artifacts record the engine, model, inputs and input revisions behind them.
- Genuinely local ownership — no account, no server to run, MIT-licensed, ordinary files plus local databases in your app data directory.

## Limitations

- macOS and Windows only. No Linux, no Windows ARM, no mobile capture.
- One machine, one person — no built-in sync, sharing, or team scope.
- Notes live in a local app-managed store rather than as loose Markdown files you can grep or sync yourself.
- No automatic memory consolidation, and keeping the structure honest is manual or agent-driven.
- Default-on daily usage ping (install ID, version, platform), opt-out in Settings → About.
- Unsigned, unnotarized builds mean a Gatekeeper or SmartScreen confirm on first launch.
- Maintained by one person, so the breadth comes with bus-factor risk.

## Best For

- Research and study work whose inputs are mixed media — interviews, lectures, scanned PDFs, saved articles, notes.
- Anyone who wants to check an AI answer against the source rather than trust it, including after the source changes.
- Local-first users who still want transcription, OCR and semantic search without running a server.
- Turning a body of sources into a document, a subtitled video, or a voiceover while keeping a record of what went in.

## Not Ideal For

- Teams that need shared, permissioned memory or real-time collaboration.
- Users who want the brain to consolidate itself between sessions.
- Plain-file purists who need every note as a portable Markdown file on disk.
- Linux-only environments, or workflows that need phone capture.

## Tradeoffs

Keeping the sources inside the workspace is what makes Knovum's citations resolvable and its generated work traceable, and running everything locally is what makes that possible without a server. The cost is that the library sits in an app-managed store on one machine — you get provenance, offline multimodal capture, and no cloud dependency, and you give up collaboration, built-in sync, and the transparency of a folder of loose files.

## Official Setup / Evaluation Links

- [Knovum README](https://github.com/madebyzan/knovum#readme)
- [Downloads (GitHub Releases)](https://github.com/madebyzan/knovum/releases/latest)
- [Usage analytics disclosure](https://github.com/madebyzan/knovum/blob/main/docs/analytics.md)
- [Project site](https://madebyzan.github.io/knovum/)

## Sources

- [Knovum repository](https://github.com/madebyzan/knovum)
- [Knovum README](https://github.com/madebyzan/knovum#readme)
- [Knovum analytics documentation](https://github.com/madebyzan/knovum/blob/main/docs/analytics.md)
- [Knovum releases](https://github.com/madebyzan/knovum/releases)

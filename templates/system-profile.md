# EverMe

## Snapshot

- Website / docs: https://evermind.ai/everme · https://github.com/EverMind-AI/EverMe
- Company / maintainer: EverMind
- Status: Shipped (public CLI and plugins on GitHub; managed service with a free sign-up tier)
- Open source: CLI and agent plugins are open source (Apache-2.0); the managed EverMe service is a commercial product. EverMe can also point to a self-hosted EverOS (Apache-2.0).
- Deployment: Managed EverMe service, or self-hosted EverOS via `EVERME_API_BASE`
- Primary users: People who use AI and coding agents and want one memory that follows them across devices and agents
- Best second-brain role: Personal memory layer for agents
- Last reviewed: 2026-12-31

## One-line Summary

An open-source CLI and agent plugin suite that connects coding agents to cross-device, cross-agent personal memory, backed by the EverMe service or a self-hosted EverOS.

## Second-Brain Fit

EverMe fits as a personal memory layer that sits underneath the agents a person already uses, so the same memory is available across devices and across agents instead of living inside one tool. It is agent-facing rather than a note-taking app: it connects agents to memory, and does not replace a place where a person writes and organizes notes by hand. Details of how memory is organized inside the service are Unknown.

## Capabilities

| Area | Evaluation |
|---|---|
| Deployment / ownership | Managed EverMe service, or a self-hosted EverOS (Apache-2.0) by setting `EVERME_API_BASE`. The CLI and plugins are open source. |
| Context capture | Agent plugins connect supported coding agents to EverMe memory. The exact capture behavior per agent is Unknown. |
| Knowledge organization | Unknown. |
| Memory evolution | Unknown. |
| Retrieval / use | Agents access shared memory through the installed plugins. Retrieval details are Unknown. |
| Agent activation / write-back | Install per agent with `evercli plugin install <agent>` (for example `claude-code`, `codex`, `cursor`, `opencode`). Write-back behavior is Unknown. |
| Personal / team scope | Personal memory on the Starter and Pro tiers; the Enterprise tier lists a shared team credit pool and a dedicated memory space. |
| Feedback / correction | Unknown. |
| Privacy / control | Self-hosting through EverOS keeps memory on infrastructure the user controls. Managed-service privacy details are Unknown. |
| Setup / operations | CLI-based install per agent; also a one-line onboarding that tells an agent to read the EverMe `SKILL.md` and follow it. |

## Strengths

- Open-source CLI and plugins (Apache-2.0).
- One memory shared across multiple agents and devices.
- Can run against the managed service or a self-hosted EverOS.
- Per-agent plugins installed with a single CLI command.

## Limitations

- The managed service is commercial; the pricing page marks prices and credits as illustrative and subject to the official release.
- Not a note-taking or knowledge-organization app on its own.
- Details of memory organization, correction, and privacy in the managed service are Unknown.

## Best For

- People who use several coding agents and want one memory across them.
- Teams or individuals who want the option to self-host the memory backend.

## Not Ideal For

- Anyone looking for a standalone note-taking or personal knowledge-management app.
- Setups that need documented guarantees on memory organization or correction behavior (currently Unknown).

## Tradeoffs

The CLI and plugins are open source, but the easiest path (the managed service) is a commercial product with tiered pricing. Self-hosting through EverOS gives more control, at the cost of running the backend yourself.

## Official Setup / Evaluation Links

- Repo (CLI and plugins): https://github.com/EverMind-AI/EverMe
- Product page: https://evermind.ai/everme
- Pricing: https://evermind.ai/everme-pricing

## Sources

- https://github.com/EverMind-AI/EverMe (repository description and license)
- https://evermind.ai/everme-pricing (tiers: Starter free for a limited time with 2,000 sign-up credits, Pro $24.99/month, Enterprise custom)
- https://github.com/EverMind-AI/EverOS (self-hosted backend, Apache-2.0)

# Andrew Bannister

Software architect and technical lead. I design distributed systems for payments and financial platforms, and lately I build the tooling that lets AI agents do real work with no more access than the job needs.

Day to day that means Java, Spring Boot and Kafka. On here it also means Go, Rust and TypeScript.

## Current work

### rig: lifecycle management for agent swarms
Agents should spend their tokens on your product. Put a swarm of them on one and a lot of that budget goes on admin: working out what to pick up next, re-reading tickets, keeping Jira in step, tying commits to PRs to issues, cutting worktrees and merging them back. rig takes that work off them and does it deterministically, without spending a model token on it.

Underneath is a task lifecycle you define. A workflow file sets the states a task moves through and the gate on each move, and rig enforces it for every agent, whether you run one or a hundred. `rig next` tells an agent what to work on, `rig context` hands it a brief trimmed to a token budget, and `rig task finish` merges exactly the verified commit and cleans up the worktree.

**Do the work.** The plumbing and the guard rails.

- **[rig](https://github.com/AindriuB/rig)** is the CLI every agent calls. It pushes task branches, opens and reads PRs, waits for CI and reports where things stand, with the same commands on GitHub and GitLab. The push is deliberately narrow: a task branch and nothing else, never the default branch, a tag or a force push. That makes it safe to let an agent run it without a permission prompt. Releases are signed, and `rig update` checks the signature before it installs anything.
- **[rig-crew](https://github.com/AindriuB/rig-crew)** gives each agent a job. Pick a role (developer or tester today, product owner and scrum master next) and it installs the agents, skills, rules and rig permissions that role needs into a harness like Claude Code.

**Keep the record.** Oversight starts with an honest history.

- **[rig-eventlog](https://github.com/AindriuB/rig-eventlog)** records every task change as an event, tagged with the actor that made it and tied to the task's branch, PR and tracker issue. A task's state is whatever its events add up to, so there's no second copy to drift. rig and rig-hq share the one module.

**See across teams.** Agents working inside the organisation you already have.

- **[rig-hq](https://github.com/AindriuB/rig-hq)** pulls every developer's event log into one place. A relay ships the events to a Postgres-backed API that serves tasks, an org-wide feed and a live event stream, scoped to each caller's teams and secured with tokens or your OIDC provider. Tasks stay linked to the Jira or GitHub and GitLab issues your teams already plan in, so leads see agent work in the tools they use rather than in a parallel process.

I run my own Claude Code and Kiro workflow kits on top of rig. They plan, fan out, review and record, and every push, PR and CI wait goes through rig. Agents get a short, structured answer instead of reading raw `git`, `gh` and CI output, and start each task from a `rig context` brief instead of rereading the ticket, the history and the diff. Measured across my own projects, that loop, together with the kits' session handoffs, cut the orchestrating agent's average context by about 40% and total token cost by around a quarter.

**Stack:** Go · Git · GitHub / GitLab · Jira · Postgres · Claude Code

→ [Website and docs](https://aindriub.github.io/rig-site/) · [github.com/AindriuB/rig](https://github.com/AindriuB/rig)

### Wisp: a lightweight HTTP client
Wisp sits alongside Postman, Bruno and Insomnia, but it's kept small: one binary per platform, no installer, low memory use, and a native GPU-rendered UI built on GPUI, the framework behind the Zed editor.

Collections are plain TOML files in a folder, so they diff and review in git like the rest of your code. Bring your existing work with you: Wisp imports curl commands, Postman collections and OpenAPI 3 specs. Then:

- authenticate with Basic, Bearer, API key, Digest, AWS SigV4 or OAuth2 with PKCE
- send REST or GraphQL, with DNS, TLS and first-byte timings on every response
- compare two runs of a request field by field, ignoring the values you expect to change
- keep secrets in the OS keychain and cookies in a per-collection jar
- run the same collections headless in CI with `wisp-cli`

At 0.5.0, in active development.

**Stack:** Rust · GPUI · Tokio · reqwest · rustls · TOML · macOS / Windows / Linux

→ [Website](https://aindriub.github.io/wisp-site/) · [github.com/AindriuB/wisp](https://github.com/AindriuB/wisp)

### Agent Gateway: an AI assistant at your Foundry VTT table
Agent Gateway connects any MCP-capable AI assistant to a Foundry VTT world (v13 and v14, Pathfinder 2e and D&D 5e).

The assistant logs in as an ordinary Foundry user and can't see or touch anything that user couldn't. Every change it makes goes past the GM, under an approval policy you set. You bring your own AI client; nothing ships with a model or asks for model keys. Run it on your laptop, or on a server for a whole group, through npm, Docker or a Claude Desktop bundle. Free and MIT-licensed, at 0.4.0.

**Stack:** TypeScript · Node.js · MCP · Foundry VTT · Docker

→ [github.com/AindriuB/agent-gateway](https://github.com/AindriuB/agent-gateway)

### Data Prism: let agents read customer data without leaking it
You want an LLM agent to investigate live business data across your internal APIs. Your compliance team does not want customer data going anywhere near a model. Data Prism sits between the two.

It pseudonymises personal data per privacy scope, so the agent still sees one consistent identity for each customer across every system, just not the real one. It fails closed: any field nobody has classified gets refused. Run it as a standalone server, or drop the Spring Boot starter from Maven Central into an existing service. It comes with mTLS connectors, an OAuth2 resource server, a Hazelcast identity cache and an optional hash-chained audit trail you can verify offline.

At 0.8.0, Apache-2.0, and listed on mcpservers.org.

**Stack:** Java 21 · Spring Boot · MCP · Hazelcast · OAuth2 · Docker

→ [Website](https://aindriub.github.io/data-prism/) · [github.com/AindriuB/data-prism](https://github.com/AindriuB/data-prism)

## What I work on

- Distributed and event-driven systems
- Software and solution architecture
- Payments and financial platforms
- Java, Spring Boot, Kafka and messaging
- API and integration design
- Privacy-preserving AI
- Developer tooling

My production work stays at work. GitHub is where I build in the open and try out ideas.

# Andrew Bannister

Software architect and technical lead focused on distributed systems, financial platforms and privacy-preserving AI infrastructure.

I work primarily with Java, Spring Boot, Kafka and distributed data technologies, with a background in payment systems, financial processing and large-scale enterprise platforms.

## Current work

### rig and its ecosystem
A small toolset for running branch-per-task development with AI coding agents,
where the agents do the work many times a day and the guard rails have to hold
without a human approving every step.

- **[rig](https://github.com/AindriuB/rig)** is the core: a Go CLI for the
  mechanical parts of the loop. It pushes task branches (and only task
  branches: never the default branch, a tag or a force push), opens and reads
  pull requests, waits for CI and prints where the work stands, with the same
  commands over GitHub and GitLab. Tasks, findings and notes live in the
  repository's git directory, outside any branch, and a workflow file you write
  decides which moves a task may make. It syncs tasks with Jira and GitHub or
  GitLab issues, and ships signed releases with a verified `rig update`.
- **[rig-crew](https://github.com/AindriuB/rig-crew)** installs agent roles
  (developer, tester, with product owner and scrum master to come) into a
  coding harness such as Claude Code: the agents, skills, rules and the rig
  permissions each role runs with.
- **[rig-eventlog](https://github.com/AindriuB/rig-eventlog)** is the shared
  Go module behind rig's event log: every task change is an event, and folding
  the events gives the task's state. rig and rig-hq both build on it.
- **[rig-hq](https://github.com/AindriuB/rig-hq)** is the team view. A relay
  forwards each developer's rig events to a REST API backed by Postgres, which
  serves tasks, an org feed and a live event stream, with token or OIDC auth.
- **[rig-site](https://aindriub.github.io/rig-site/)** holds the website and
  versioned docs, rebuilt automatically when rig publishes a release.

My own agent workflow kits for Claude Code and Kiro sit on top: they install
rig, and their plan, fan-out, review and record phases call it for every push,
PR and CI wait.

**Stack:** Go · Git · GitHub / GitLab · Jira · Postgres · Claude Code

→ [Website and docs](https://aindriub.github.io/rig-site/) · [github.com/AindriuB/rig](https://github.com/AindriuB/rig)

### Wisp
A portable, lightweight HTTP client in the spirit of Postman, Bruno and Insomnia, built to stay small and light on memory. One self-contained binary per platform, with no installer.

Collections are folders of plain TOML files that diff and review cleanly in git. It imports curl commands, Postman collections and OpenAPI 3 documents, and supports Basic, Bearer, API key, Digest, AWS SigV4 and OAuth2 auth. It also offers GraphQL bodies, request history with a structural compare of two runs, cookie jars, timing breakdowns and keychain-held secrets. `wisp-cli` runs collections and snapshots from scripts and CI. The native interface is built with GPUI, the framework behind the Zed editor. At 0.5.0, in active development.

**Stack:** Rust · GPUI · Tokio · reqwest · rustls · TOML · macOS / Windows / Linux

→ [Website](https://aindriub.github.io/wisp-site/) · [github.com/AindriuB/wisp](https://github.com/AindriuB/wisp)

### Agent Gateway
An open-source MCP bridge that lets AI assistants work inside Foundry VTT worlds (v13 and v14), with support for Pathfinder 2e and D&D 5e.

Pairs a Foundry module with a gateway that runs on your own machine, or on a server for remote clients and several players. The agent acts as one real Foundry user within that user's permissions, and the GM approves writes according to a policy. You bring the AI client: it ships no model and holds no model keys. Available through npm, Docker or a Claude Desktop bundle, with optional tool packs. Free and MIT-licensed; at 0.4.0.

**Stack:** TypeScript · Node.js · MCP · Foundry VTT · Docker

→ [github.com/AindriuB/agent-gateway](https://github.com/AindriuB/agent-gateway)

### Data Prism
A fail-closed privacy layer for Java/Spring teams putting LLM agents or MCP clients in front of internal APIs that hold customer data.

It pseudonymises personal data per privacy scope, so the agent sees one consistent synthetic identity per entity across systems, and it refuses any field that has not been classified. It runs as a standalone server or embeds through a Spring Boot starter on Maven Central. It ships mTLS connectors, an OAuth2 resource server, a Hazelcast identity cache and an optional hash-chained audit trail with an offline verifier. Listed on mcpservers.org; at 0.8.0.

**Stack:** Java 21 · Spring Boot · MCP · Hazelcast · OAuth2 · Docker

→ [Website](https://aindriub.github.io/data-prism/) · [github.com/AindriuB/data-prism](https://github.com/AindriuB/data-prism)

## Areas I work in

- Distributed systems
- Software and solution architecture
- Payment and financial systems
- Event-driven architecture
- Java / Spring Boot
- Kafka and messaging
- API and integration architecture
- Privacy-preserving AI systems
- Developer tooling

I use GitHub primarily for open-source work, technical experiments and exploring architectural ideas outside production environments.

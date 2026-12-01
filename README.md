# AI Agent Hub

A self-hosted AI agent platform: agents, knowledge base, automation and DevOps in one interface, running on my own GPU.

**Status:** Source code is private. This repository documents architecture, design decisions and results. Built together with Bajram M.

## What it does

AI Agent Hub is a personal AI platform that runs entirely on a home server. One web interface brings together:

- **Chat with agents** that can use real tools: containers, files, monitoring, web research, workflows and more.
- **A knowledge base** that stores documents and notes and feeds relevant context into every conversation.
- **Automation**: scheduled jobs for health checks, backups, cost reports, certificate checks and dependency updates, plus integration with an existing workflow engine.
- **DevOps from the browser**: container status and logs, system metrics, alerts and an approval queue for anything that changes the system.
- **Messaging channels**: the same agents are reachable from Telegram, Discord and WhatsApp.

## Architecture

![Architecture](docs/images/architecture.png)

The browser talks to a single API gateway. The gateway handles authentication, permissions, rate limits and the chat loop, and it reaches every tool through a central MCP hub. A master agent delegates to four domain agents for code, data, DevOps and web work. A separate autonomous manager runs scheduled jobs and AI skills in the background. State lives in PostgreSQL, Redis, a vector database and S3-compatible object storage, and models run locally on the GPU.

## Design decisions

**One autonomous manager instead of many agents.** One autonomous manager service runs all scheduled jobs and AI skills. This keeps scheduling, logging, cost tracking and error handling in one place, and adding a new job means adding a small module rather than another long-running service to deploy and watch.

**All tools via MCP.** Every capability the agents can use, from container management to web research, is exposed as a Model Context Protocol server behind one hub. Agents do not call infrastructure directly. This gives one place to register, permission and audit tools, and it lets the same tool be used from chat, from scheduled jobs and from messaging channels without duplicate integrations.

**Hybrid search with rank fusion and a quality filter.** Knowledge retrieval combines semantic vector search with classic full-text search, because each finds things the other misses. The result lists are merged with reciprocal rank fusion, so no score calibration between the two methods is needed. Every stored document gets a quality score when it is indexed, and low-quality or duplicate content is filtered out before it can reach the model's context.

**Circuit breaker per agent.** The master agent wraps each domain agent in its own circuit breaker. After repeated failures the breaker opens for a short cool-down and the request fails fast instead of piling up timeouts. One unhealthy agent therefore cannot slow down the whole conversation, and it recovers on its own once it is healthy again.

**Local models first, cloud as an option.** Conversations run on local models by default, so everyday use costs nothing per request and data stays on the server. Cloud models can be chosen when a task needs more capability. Rate limits and token budgets apply per user on the chat route, whichever model provider is selected.

## Guardrails

![Guardrails](docs/images/guardrails.png)

- **4 roles and 50+ permissions.** Super-admin, admin, operator and viewer, with fine-grained permissions per resource and action, plus per-user overrides.
- **Short-lived tokens with rotation.** Access tokens expire after 15 minutes. Refresh tokens rotate on every use, and reuse of an old token revokes the whole token family.
- **Login lockout.** Repeated failed logins lock the account temporarily.
- **Rate and token budgets.** Each user has a request rate limit and an hourly token budget for chat.
- **Approval queue.** Actions that change the system, such as deleting files or running remote commands, wait for explicit approval by an authorised user.
- **Audit log.** Logins, permission changes and system actions are recorded.

## Numbers as of 2026-12-01

- 22 services
- 5 agents (1 master, 4 domain agents)
- 90+ MCP tools across 17 MCP servers
- 12 scheduled jobs and 8 AI skills
- 36 API route files
- 27 UI pages
- 38 database tables
- 50+ permissions, 4 system roles
- ~33k lines of TypeScript

## Stack

- **Language:** TypeScript on Node.js, organised as a monorepo
- **Frontend:** React, Vite, Tailwind CSS
- **Backend:** Express, Model Context Protocol SDK, Zod
- **Data:** PostgreSQL, Redis, Qdrant (vectors), MinIO (S3-compatible storage)
- **Models:** Ollama on a local GPU, optional cloud providers
- **Automation and operations:** n8n, Grafana, Docker Compose
- **Channels:** Telegram, Discord, WhatsApp

## What I learned

- A clear architecture decision saves more time than any single feature: centralising tools behind one hub made every later integration cheaper.
- Guardrails are a product feature, not overhead. Roles, approvals and budgets are what make it reasonable to give agents real access to real systems.
- Running models locally changes the economics: experiments become free, so the team iterates more and pays for the cloud only where it adds value.
- Fewer moving parts beat more agents. Consolidating background work into one manager made the system easier to operate and to explain.
- Measuring the system honestly, with counted numbers instead of estimates, builds more trust with reviewers than big claims.

## Authors

Sinan C. and Bajram M.

## Licence

Source code is private. Architecture and images © the authors; available for review on request.

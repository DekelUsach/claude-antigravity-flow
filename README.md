# claude-antigravity-flow

This project explores how to integrate Claude Code with the Antigravity SDK.

## Goal

Create a workflow between Claude Code (planning/code generation/review) and Antigravity IDE (agentic execution in IDE).

## Possible technologies for the workflow

### 1) Protocol layer
- **MCP (Model Context Protocol):** best option to expose tools/context safely between agents.
- **REST/GraphQL bridge:** useful when direct MCP is not available.
- **Webhooks/Event bus:** async handoff for long-running tasks.

### 2) Orchestration layer
- **GitHub Actions:** trigger automation on PRs, issues, and commits.
- **Temporal / n8n / LangGraph:** reliable multi-step agent workflows with retries.
- **Message queues (Redis Streams, RabbitMQ, SQS):** decouple Claude and IDE tasks.

### 3) Shared context and memory
- **Vector store (pgvector, Pinecone, Weaviate):** retrieval of project knowledge.
- **SQL/NoSQL state store:** task state, checkpoints, and run metadata.
- **Artifact store (S3/GCS):** logs, patches, and generated outputs.

### 4) Dev workflow integration
- **Git-native flow:** branch per task, PR handoff, review loops.
- **Patch exchange:** unified diff patches passed between systems.
- **Issue tracker hooks:** auto-create/follow-up tasks from failures.

### 5) Security and governance
- **OIDC/JWT service auth:** short-lived credentials between systems.
- **Policy checks:** secret scanning, dependency checks, static analysis.
- **Audit logs:** trace who/what agent changed code and why.

## Recommended MVP architecture

1. Claude Code plans task from issue/PR context.
2. Antigravity SDK executes IDE-local coding steps.
3. Results are returned as patch + logs + test results.
4. GitHub Action validates and posts status feedback.
5. Claude Code performs final review and iteration.

## Suggested first implementation stack

- MCP server for tool exposure.
- GitHub Actions for CI-driven orchestration.
- Redis (queue/state) + Postgres (metadata).
- Optional vector retrieval with pgvector.

This keeps the first version simple, auditable, and easy to scale.

<div align="center">

# Himanshu Bisht

### Python backend projects, with tests you can run

**[CareerOS: know which jobs are real before you apply](https://alonerider-pixel.github.io/careeros/)** - checks a job posting against the company's own career page, shows where you match and where you do not, and keeps each application next to the source of its status.

**[Enterprise AI Support Agent](https://github.com/AloneRider-pixel/enterprise-ai-agent)** - a support agent over your own documents: hybrid retrieval with reranking, cited answers, LangGraph orchestration and JWT auth, with a 57-question evaluation in the repo (Ragas faithfulness 0.904, Hit@3 0.91).

I build Python services and AI tools. Start with a market forecast scored against a baseline, a support answer you can trace to its source, or a small MCP server you can test from a client.

[Portfolio](https://alonerider-pixel.github.io/) · [StockSense AI](https://github.com/AloneRider-pixel/stocksense-ai) · [Enterprise AI Support Agent](https://github.com/AloneRider-pixel/enterprise-ai-agent) · [Support KB MCP Server](https://github.com/AloneRider-pixel/support-kb-mcp-server)

[LinkedIn](https://www.linkedin.com/in/himanshu-bisht-ab6762203/) · [Email](mailto:bihimanshu21@gmail.com)

[![Profile CI](https://github.com/AloneRider-pixel/AloneRider-pixel/actions/workflows/ci.yml/badge.svg)](https://github.com/AloneRider-pixel/AloneRider-pixel/actions/workflows/ci.yml)

</div>

## Engineering focus

I prioritize understandable service boundaries, validated API contracts, persistent data models, automated regression checks, observable behavior, and safe failure handling. I use projects to demonstrate how these practices work together—not to imply that a passing test suite is the same as production adoption.

| Focus | Evidence in my work |
|---|---|
| Python backend | FastAPI services, REST endpoints, persistence, authentication, background work |
| Testing and reliability | Pytest, regression tests, reproducible verification, CI |
| Data workflows | Ingestion, incremental processing, validation, reconciliation |
| AI and distributed systems | Retrieval workflows, bounded tools, event contracts, retries, idempotency |

## Selected projects

| Project | What it demonstrates |
|---|---|
| [StockSense AI](https://github.com/AloneRider-pixel/stocksense-ai) | Market-data ingestion, FastAPI, PostgreSQL, Redis, background workers, chronological model evaluation; Render deployment configuration in the repo with a CI job that builds and smoke-tests the Docker container, plus lint and tests on every push |
| [Aegis](https://github.com/AloneRider-pixel/aegis) | Incident investigation over simulated telemetry with a LangGraph workflow, bounded tool execution, human-approved remediation; rule-based workflow over synthetic incidents; no LLM call in the investigation chain |
| [Enterprise AI Support Agent](https://github.com/AloneRider-pixel/enterprise-ai-agent) | Reference implementation (not deployed): pgvector plus full-text retrieval, reranking step, cited answers, JWT auth with admin check, LangGraph agent; includes a 57-question [Ragas evaluation](https://github.com/AloneRider-pixel/enterprise-ai-agent#ragas-evaluation-57-questions) plus a 60-question SQuAD-sample eval comparing local embeddings vs BM25, with limitations stated |
| [Support KB MCP Server](https://github.com/AloneRider-pixel/support-kb-mcp-server) | Model Context Protocol server (Python SDK, stdio) exposing a support knowledge base as tools, with MCP-client tests against a synthetic knowledge base |
| [Agent Spec Toolkit](https://github.com/AloneRider-pixel/agent-spec-toolkit) | Linting and evaluation for LLM agent specs: structural lint of a 279-spec library, BM25-vs-embeddings routing eval (66 labeled tasks), and rule-adherence behavior tests with measured violation rates |
| [Cloud Data Platform](https://github.com/AloneRider-pixel/cloud-data-platform) | Python/SQL batch ingestion, PostgreSQL, MinIO, and data-validation checks; dbt is a scaffold |
| [ForgeAI](https://github.com/AloneRider-pixel/forgeai) | Pull-request risk analysis, deterministic checks, bounded AI assistance |
| [Event-Driven Platform](https://github.com/AloneRider-pixel/event-driven-platform) | Kafka-based workflows, event contracts, retries, idempotency, failure handling |

### Evidence and review paths

- [StockSense model evaluation](https://github.com/AloneRider-pixel/stocksense-ai/blob/main/docs/model-evaluation.md)
- [StockSense testing](https://github.com/AloneRider-pixel/stocksense-ai/blob/main/docs/testing.md)
- [Aegis architecture](https://github.com/AloneRider-pixel/aegis/blob/main/docs/architecture.md)
- [Cloud Data Platform architecture](https://github.com/AloneRider-pixel/cloud-data-platform/blob/main/docs/architecture.md)
- [Cloud Data Platform data quality](https://github.com/AloneRider-pixel/cloud-data-platform/blob/main/docs/data-quality.md)
- [ForgeAI architecture](https://github.com/AloneRider-pixel/forgeai/blob/main/docs/architecture.md)
- [Event-Driven Platform architecture](https://github.com/AloneRider-pixel/event-driven-platform/blob/main/docs/architecture.md)

## Core toolkit

**Primary:** Python, SQL, FastAPI, REST APIs, PostgreSQL, Pytest, Git, GitHub Actions.

**Used in projects:** Docker, Kubernetes, Terraform, Playwright (project-level use, not professional experience). Redis, background workers, authentication and authorization, CI/CD (GitHub Actions), data validation, structured logging.

**Additional project areas:** LangGraph and RAG, pgvector, Kafka, OpenTelemetry.

## What I am looking for

Graduate Software Engineer, Associate Software Engineer, and Python Backend Engineer opportunities in India. Open to relocation and suitable on-site, hybrid, or remote roles.

## Evidence-first profile policy

Repository descriptions state implemented capabilities, not assumed business impact. Quantitative claims should link to a named dataset or workload, reproducible method, environment, sample count, and producing commit. Synthetic fixtures are engineering evidence, not proof of production performance or customer adoption.

The [repository index](https://github.com/AloneRider-pixel/AloneRider-pixel/blob/main/docs/repository-index.md) maps additional work.

## Verification

This profile is checked by [Profile CI](https://github.com/AloneRider-pixel/AloneRider-pixel/actions/workflows/ci.yml). Each project repository has its own setup instructions and verification commands.

### Nirmata

AI Platform & Systems Engineer. I design and ship end-to-end production systems — from distributed backends, real-time APIs, and full-stack product surfaces to agent execution runtimes, MCP infrastructure, and eval-first verification pipelines.

Most teams hit a wall when moving from a single agent to production software delivery: flaky tool calls, unverified merges, retry storms, runaway CI spend, and state that breaks across restarts. My focus is the platform, tooling, and verification engineering that makes agentic systems reliable at scale.

#### What I build & research

- **Agent execution platforms & multi-agent delivery** — headless runtimes, event-triggered queues, durable state and cross-harness continuity (Claude Code, Codex, Grok Bot, OpenCode, Hermes), risk-tiered review gates, and role-separated coding pipelines.
- **Eval-first tooling, verification & EngProd** — evidence-gated merges, failing-first regression harnesses, mutation and ephemeral E2E testing, automated QA matrices, and CI/runner optimization.
- **Production AI & MCP infrastructure** — backend services built for agent traffic (high-concurrency tool calls, retry loops, strict auth, full prompt/tool-call observability), MCP servers, sandboxes, and RAG/agent workflows.
- **End-to-end product & systems engineering** — full-stack web applications, real-time streaming backends (`WebSockets` / `SSE`), distributed data pipelines, cloud infrastructure, and low-level GPU/LLM inference depth.

#### Core stack

- **Languages:** `Python` · `TypeScript` · `Go` · `Rust` · `SQL`
- **AI, Agents & Evals:** `MCP` · `Agent Harnesses` · `E2B` · `RAG` · `promptfoo` · `deepeval` · `Langfuse`
- **Backend, Data & Product:** `FastAPI` · `Next.js / React` · `PostgreSQL` · `Redis` · `RabbitMQ` · `WebSockets / SSE`
- **Infra, CI & Systems:** `Docker` · `GCP / Vertex AI` · `GitHub Actions` · `E2E & Mutation Testing` · `GPU / Inference`

*Core daily stack above — I work across broader backend, frontend, and cloud ecosystems as the system requires.*

#### Public work

- **[Gauntlet](https://github.com/MrNirmata/gauntlet)** — adversarial harness for testing coding-agent tool-call layers, schema boundaries, and failure modes.
- **Open source** — bug fixes and regression tests across coding-agent harnesses, MCP SDKs, eval frameworks, and agent sandboxes.
- **GPU & inference** — [lossless-bf16](https://github.com/MrNirmata/lossless-bf16) (12-bit BF16 weight storage with Hopper GEMV kernels) and [h200-decode-notes](https://github.com/MrNirmata/h200-decode-notes).
- **Press & notes** — quoted in [InfoQ](https://www.infoq.com/news/2026/12/huggingface-harness-adapters/) on Hugging Face's harness adapters and specialist vs. merged agent runtimes.

---
Always glad to trade technical notes on agent infrastructure, verification harnesses, and systems engineering.  
[X (@mrnirmata)](https://x.com/mrnirmata) · [mrnirmata.com](https://mrnirmata.com) · [hello@mrnirmata.com](mailto:hello@mrnirmata.com)

# Token Predictor — Exploration, Build Approaches & Tech Stack

A planning and design document for a **universal pre-execution AI task ETA, token, and cost predictor** — a "Google Maps ETA" for AI workflows (coding, video editing, slide/PPT generation, research, and multi-step agent tasks).

> **Scope of this file:** Possibilities, build approaches, estimation variables, tech stack options, scalability/efficiency trade-offs, and existing landscape only. No implementation code yet.

---

## 1. Core Idea & Feasibility

Most AI tools show **elapsed time** and **actual spend after the fact**. The goal here is to estimate **before execution begins** (and recalculate live while running):

- **Approximate remaining time (ETA range)** — e.g., `4–7 min` (p25–p80 range, not a fake exact number)
- **Estimated token usage** — input (exact), visible output (predicted range), and hidden reasoning/thinking tokens (predicted range)
- **Estimated cost** — broken down by input, output, reasoning, cached tokens, and external tool/API fees
- **Context awareness** — accounts for the chosen model/provider, prompt, attached files/media, tool/MCP schemas, plugin/package installs, live speed, and human-in-the-loop pauses

### What Is Deterministic vs. Non-Deterministic

| Component | Predictability | Notes |
| --- | --- | --- |
| Text input tokens | **~100% exact** | Via provider count endpoints or matching local tokenizers |
| Prompt caching discount | **High** | Depends on prefix structure and cache TTL |
| Base model pricing | **High** | Maintained from provider pricing sheets |
| Multimodal input tokens | **Medium–High** | Image tiling, PDF pages, audio duration, video frames/sec rules |
| Live TTFT & TPS | **Medium** | Varies by provider, region, thinking level, prompt length (prefill scales with input size), and congestion; track **p50 and p95**, not just averages |
| Output & reasoning tokens | **Low–Medium** | Requires task classification + historical calibration |
| Agent loop count & retries | **Low** | Build/test/fix cycles, tool errors, and web-search depth vary widely |
| Non-LLM tool/plugin time | **Medium** | Package installs, FFmpeg renders, Docker pulls, browser actions |
| User-in-the-loop time | **Unpredictable** | Approvals, clarifications, and reviews should be tracked separately from machine time |

**Realistic target:** A dynamic **confidence range** (e.g., p25–p80 / p50–p90) that tightens automatically as each step finishes.

---

## 2. Everything That Needs to Be Captured (Prediction Inputs)

1. **Model & Provider Profile**
   - Exact model identifier, API hosting provider (the same model served by different providers can have noticeably different TTFT and TPS), and reasoning/thinking effort level
   - Context window limits, max output caps, and API tier / rate limits (RPM/TPM)
   - For local models (Ollama, vLLM, llama.cpp): GPU/VRAM, quantization, batch size, and measured hardware TPS
2. **Prompt & Context Payload**
   - System instructions, chat history, user prompt
   - Attached codebases, files, PDFs, images, audio, and video metadata
   - Active tool/function definitions and MCP server schemas (often a large hidden input token cost)
3. **Required Tools, Plugins & Environment Setup**
   - Missing packages/plugins/runtimes to install (`npm install`, `pip install`, `cargo`, Docker image pulls)
   - External side-effect steps (FFmpeg rendering, PPTX export, browser automation, web searches, DB migrations)
   - Hardware specs for local compute steps (CPU/GPU/disk/network speed)
4. **Live Performance Telemetry**
   - Provider-specific **TTFT** (Time to First Token, scaled by input length/prefill workload)
   - **Output TPS** (tokens/sec, separating reasoning vs. visible tokens when available)
   - Queue wait, time-of-day variance, and p50 vs. p95 tail latency
   - Note: for non-interactive agent loops, **total completion time / TPS** dominates over TTFT because each step blocks until the full response arrives
5. **Agentic Workflow Metadata**
   - Estimated number of steps/turns, expected tool-call retries, parallel vs. sequential execution
   - Max iteration / safety caps (to prevent unbounded estimates)
6. **User Input Time**
   - Expected confirmation pauses, clarification turns, or manual editing/review steps (reported separately as *Machine ETA* vs. *Total ETA incl. user wait*)
7. **Pricing & Currency**
   - Input, cached-input, output, reasoning, and tool/search pricing per 1M tokens (or per call/minute)
   - Preferred display currency (e.g., USD / INR)

---

## 3. All Ways of Building It (Architecture Possibilities)

### Option A: Universal API Proxy / Gateway *(Best for multi-model API workflows)*
A drop-in HTTP endpoint (e.g., replacing the base URL in OpenAI/Anthropic/Gemini SDKs or IDE agents).
- **How it works:** Intercepts outgoing requests → counts exact input tokens → runs pre-flight estimator → emits ETA/cost → forwards request → logs actual latency/tokens on stream completion.
- **Pros:** Model-agnostic; zero per-tool integration; sees real token usage and live TPS automatically (self-calibrating flywheel).
- **Cons:** Only sees traffic routed through it; blind to non-LLM local tool execution unless the client sends step metadata; does not cover closed consumer web UIs without API access.

### Option B: Pre-Flight Planner / Router Model *(Best for complex multi-step tasks)*
A fast, ultra-cheap classifier/planner runs *before* the heavy model executes.
- **How it works:** Scans the prompt, workspace summary, file sizes, and enabled tools/plugins → decomposes the task into structured steps (e.g., *install 2 packages → edit 4 files → run tests → build*) → multiplies each step by historical duration/token distributions.
- **Pros:** Captures multi-step coding, video, deck/PPT, and research tasks far better than single-call heuristics.
- **Cons:** Adds ~200–400 ms pre-flight latency and a small token cost; planner estimates can be wrong if the task scope mutates mid-run.

### Option C: IDE Extension / CLI Wrapper *(Best for developers & agentic coding)*
Integrates directly into VS Code / Cursor / terminals (wrapping agent CLIs or reading workspace state).
- **How it works:** Inspects repository size, language, dependency manifests (`package.json`, `requirements.txt`), missing plugins, and active MCP tools; displays a live ETA/budget status bar or pre-run confirmation dialog.
- **Pros:** Full local visibility into files, installs, and terminal execution times (`npm install`, tests, builds).
- **Cons:** Tighter coupling to specific editors or CLIs; harder to maintain across many rapidly changing tools.

### Option D: Browser Extension *(Best for closed web AI tools)*
Chrome/Edge extension (Manifest V3) injecting an overlay into web UIs (chat assistants, browser-based video/slide builders).
- **How it works:** Reads DOM/active model selection, prompt length, attachment sizes, and known tool limits/queue signals to display an estimated range overlay.
- **Pros:** Works on consumer SaaS tools that do not expose API base URLs or BYOK keys.
- **Cons:** Fragile DOM scraping; cannot reliably access hidden system prompts, exact tokenizer state, internal reasoning tokens, or backend queue depth.

### Option E: In-Process SDK / Framework Middleware *(Best for app builders)*
Lightweight TypeScript/Python library embedded directly into agent frameworks (custom loops, LangGraph, CrewAI, etc.) or exposed as an **MCP tool** so agents can query ETA/budget before running expensive sub-tasks.
- **How it works:** Hooks into pre-call / post-call callbacks and tool execution spans to estimate and emit live updates.
- **Pros:** No extra network hop; sees exact agent state, graph topology, and tool arguments (even non-LLM steps like FFmpeg).
- **Cons:** Requires code integration per app/framework.

### Option F: Domain-Specific Adapters *(Add-on for non-LLM compute)*
Pluggable estimator modules for heavy non-token workflows:
- **Coding:** Repo file count, AST/diff scope, dependency installs, test suite duration, Docker build times
- **Video editing:** Source duration, resolution, codec, FPS, track/effect count, hardware encoder vs. CPU FFmpeg benchmarks
- **Slide decks / PPTX:** Slide count, chart/image generation calls, layout passes, export time
- **Research / web agents:** Estimated search queries, page fetches, PDF parsing time, synthesis length

### Recommended Combination: Hybrid Architecture
Combine **Option A (Proxy)** + **Option B (Pre-Flight Planner)** + **Option F (Domain Adapters)** as the core engine, with **Option C / D / E** as thin client surfaces sharing one estimation API and telemetry feedback loop.

```mermaid
flowchart LR
    U["Client Surfaces (SDK Drop-in / CLI / IDE / Web / Browser Ext)"] --> P["Universal Proxy & Pre-Flight API"]
    P --> TC["Exact Token Counter (Provider APIs / Local Tokenizers)"]
    P --> PL["Pre-Flight Planner (Fast Model / Rules + Domain Adapters)"]
    P --> BM["Benchmark Cache (TTFT, TPS, Pricing by Model+Provider)"]
    TC --> E["ETA & Cost Range Estimator"]
    PL --> E
    BM --> E
    E -->|"Pre-flight range + Live SSE updates"| U
    P --> LLM["Target LLM / Tool Execution"]
    LLM --> TL["Telemetry & Calibration Store (Predicted vs Actual)"]
    TL --> BM
    TL --> E
```

---

## 4. Estimation Model & Calibration Roadmap

### Multi-Step Formula (Computed as Percentile Ranges, e.g. p25–p80)

$$\text{ETA}_{\text{total}} = \sum_{i=1}^{N} \left(\text{TTFT}_{m,p}(\text{len}_i) + \frac{T_{\text{out}, i} + T_{\text{reason}, i}}{\text{TPS}_{m,p}} + \text{ToolTime}_i\right) + T_{\text{user}}$$

- $\text{TTFT}_{m,p}(\text{len}_i)$: Time to First Token for model $m$ on provider $p$ adjusted for input length (prefill scales with context size) and current queue load
- $T_{\text{out}, i} + T_{\text{reason}, i}$: Predicted visible output tokens + hidden reasoning tokens for step $i$
- $\text{TPS}_{m,p}$: Live output throughput (tokens/sec) for model $m$ on provider $p$ (plus retry multiplier for expected agent loops)
- $\text{ToolTime}_i$: Estimated non-LLM execution time (package install, FFmpeg encode, web search, build/test)
- $T_{\text{user}}$: Optional separate bucket for human approval/input pauses

### Calibration Stages (Solving the Cold-Start Problem)

1. **Stage 1 — Heuristic + Public Benchmarks (Cold Start):** Seed TTFT/TPS and pricing tables from public benchmark providers and static task-class priors (single-shot Q&A, code edit, multi-file refactor, PPTX, video).
2. **Stage 2 — Rolling Empirical Buckets:** Track actual vs. predicted ratios using Exponentially Weighted Moving Averages (EWMA) and p25/p50/p80/p95 percentiles keyed by `(task_type, model, provider, thinking_level, input_size_bucket)`.
3. **Stage 3 — Lightweight Quantile Regression / GBDT:** Train tabular models (e.g., LightGBM / XGBoost / scikit-learn quantile regressors) on anonymized feature vectors (input tokens, tool schema count, attachment types, step count, hour of day, recent p95 latency) to output calibrated prediction intervals.
4. **Stage 4 — Live Mid-Run Recalculation:** After each completed step, subtract elapsed work, update effective TPS and step-error multiplier from observed progress, and stream a tighter remaining ETA via SSE/WebSockets.

---

## 5. Possible Tech Stack Options (By Layer)

| Layer | Option 1 (Fastest MVP) | Option 2 (Custom / High Control) | Option 3 (High Scale / Edge) | Trade-offs |
| --- | --- | --- | --- | --- |
| **Universal Proxy / Gateway** | **LiteLLM Proxy** | **Node.js (TS)** w/ Fastify, Hono, or Express; or **Python (FastAPI + httpx)** | **Go** or **Rust** (Axum / Pingora) or **Cloudflare Workers** | LiteLLM gives 100+ LLM integrations and hooks fast; custom TS/Python is easier to tailor for pre-flight dry-runs; Go/Rust minimizes proxy overhead at scale |
| **Input Token Counting** | Provider count APIs (Anthropic `/v1/messages/count_tokens`, Gemini `:countTokens`) | Local tokenizers (`tiktoken`, `js-tiktoken`, Hugging Face `tokenizers` / SentencePiece) | Hybrid: local tokenizer first (~1–5 ms) + provider count API for exactness on large/multimodal payloads | Provider APIs are exact and usually free but add a network RTT; local tokenizers are offline/fast but may approximate closed models |
| **Pre-Flight Planner / Classifier** | Fast low-cost LLM (e.g., Gemini Flash-Lite / mini / Haiku tier) | Local small model via **Ollama** / vLLM | Deterministic rule engine / AST + regex heuristics (zero LLM cost, <10 ms) | Rules are instant and free; small LLMs generalize better across arbitrary prompts and tools |
| **Estimator & Streaming API** | **Node.js + TypeScript** (Hono / Fastify) with SSE | **Python (FastAPI)** with SSE / WebSockets | Same language as proxy to avoid double hops | SSE is simpler than WebSockets for one-way live ETA updates; WebSockets fit bidirectional approve/cancel flows |
| **Live Benchmarks & Cache** | In-memory LRU (single node) | **Redis** (e.g., Upstash / self-hosted) or **Valkey** | Redis Cluster + regional edge KV | In-memory is zero-ops for MVP; Redis/Valkey enables shared live TTFT/TPS and pricing across replicas |
| **Telemetry & Calibration DB** | **SQLite** or **DuckDB** (local-first / single instance) | **PostgreSQL** (Supabase / Neon) or **MongoDB Atlas** | **ClickHouse** or **TimescaleDB** | SQLite/DuckDB keeps self-hosting trivial; Postgres fits relational queries + dashboards; ClickHouse excels at high-volume time-series telemetry |
| **Calibration / ML Layer** | Rolling medians, p25/p80, EWMA in SQL/TS | **Python + scikit-learn / LightGBM / XGBoost** (quantile regression) | Automated scheduled retraining pipeline + online Bayesian updates | Simple percentiles beat noisy ML when sample counts are low; switch to GBDT once thousands of runs exist |
| **Client UI / Delivery** | **React + Vite + Tailwind** dashboard (or Next.js) | **VS Code Extension API** + **CLI wrapper** (Node/Python/Go) | **Chrome Extension (MV3)** + **MCP Server** | Web dashboard is easiest to demo; VS Code/CLI reaches agentic devs; browser extension unlocks closed web UIs |
| **Hosting & Deployment** | **Docker** self-hosted container | **Fly.io / Railway / Google Cloud Run** | **Cloudflare Workers** + managed regional backends | Self-hosted Docker builds trust for sensitive code/API keys; Cloud Run / Workers scale down to zero cleanly |
| **Pricing & Benchmark Feeds** | Curated JSON config synced from provider docs + open pricing tables (e.g., LiteLLM pricing map / `AgentOps-AI/tokencost` patterns) | Periodic sync from independent speed benchmarks (e.g., **Artificial Analysis** metrics: TTFT, TPS, thinking level, provider breakdown) | Live fusion of external benchmarks + own rolling proxy telemetry | External benchmarks bootstrap cold start; own telemetry captures real prompt-length and region behavior |

### Two Common Stack Presets

- **Rapid Full-Stack MVP (TypeScript-first):**
  `Hono / Fastify (TS)` proxy + estimator → `js-tiktoken` + provider count APIs → fast router model → `Upstash Redis` cache → `PostgreSQL (Supabase)` or `SQLite` → `React + Vite + Tailwind` UI over SSE.
- **ML & Proxy Power MVP (Python-first):**
  `LiteLLM Proxy` + `FastAPI` estimator → native count endpoints + `tiktoken` → `Redis` → `PostgreSQL` / `DuckDB` → `LightGBM` calibration job → `React` dashboard or `VS Code` extension.

---

## 6. Scalability, Building Efficiency & Key Challenges

### Building Efficiency
- **MVP effort (Low–Medium):** A single-call proxy + exact input counter + pricing/speed lookup table + simple task-tier multiplier can be built quickly.
- **High-accuracy predictor effort (High):** The real moat is **not** the proxy — it is the **calibrated telemetry dataset** linking prompt/workspace features + tool setups to actual multi-step token and wall-clock outcomes.

### Scalability
- **Compute overhead:** Proxy pass-through adds only milliseconds; exact token counting and telemetry writes can run asynchronously off the streaming hot path.
- **Horizontal scaling:** Stateless proxy/estimator instances scale horizontally behind a shared Redis/Valkey benchmark cache and append-only telemetry store.
- **Maintenance burden:** Keeping model IDs, provider-specific TTFT/TPS, reasoning/thinking tiers, caching rules, and pricing accurate requires automated syncing.

### Hard Problems & Risks
1. **Unbounded agent loops & retries:** A task expected to take 5 steps may take 25 if a test fails repeatedly — mitigate with **p25 / p50 / p80 ranges**, explicit retry assumptions, and live recalculation.
2. **Hidden reasoning tokens:** Thinking/reasoning models can burn many invisible tokens before the first visible word, inflating both cost and latency unpredictably.
3. **Closed platforms without APIs:** Tools that hide prompts, plugins, queue positions, or model routing cannot be estimated precisely from outside; only coarse heuristics or native vendor integrations work there.
4. **Multimodal & non-LLM steps:** Video/audio/PDF preprocessing and local hardware speeds (FFmpeg, Docker, package installs) require separate domain adapters rather than token formulas alone.
5. **Prefill scaling & provider variance:** TTFT depends heavily on input length (e.g., 100 tokens vs. 10,000+ tokens) and differs across hosting providers serving the same model weights.
6. **Pre-flight overhead vs. task cost:** The estimator itself must remain negligible in cost and latency (skip the planner LLM for trivial short prompts).
7. **Privacy & security:** Users may hesitate to route raw prompts, codebases, or API keys through a third-party proxy. Mitigations:
   - **Self-hosted / local-first mode** (Docker or local CLI)
   - **BYOK pass-through** (never store provider API keys)
   - **Feature-only telemetry** (log counts, hashes, timings, and task labels — never raw prompt/code content)

---

## 7. Existing Landscape & Open Gap

| Category | Examples | What They Do | What They Miss |
| --- | --- | --- | --- |
| **Static token & cost calculators** | TokenCalculator.ai, TokenCalculator.com, TokenCalculator.dev, AgentDock, Ailoitte, `AgentOps-AI/tokencost` | Count tokens and compute per-call or monthly cost from pasted text/files and pricing tables | No live ETA, no provider speed/TTFT modeling, no multi-step agent or plugin/tool workflow awareness |
| **LLM observability & gateways** | Helicone, LangSmith, Langfuse, Portkey | Trace requests, latency, token usage, caching, evals, and spend **during or after** execution | Built for post-hoc monitoring and debugging, not pre-execution ETA/budget prediction across tools |
| **Model speed benchmarks** | Artificial Analysis | Independent comparisons of TTFT, output TPS, pricing, and provider variance | Model/benchmark-level averages, not personalized to a specific user prompt, attached files, or multi-step workflow |

**Open Gap:** A **universal, model-agnostic, pre-execution ETA + token/cost range predictor** tailored to the actual prompt, attachments, tools/plugins, provider speed, and multi-step workflow — with live recalculation as execution progresses.

---

## 8. Potential Build Phases (For Later Reference)

1. **Phase 1 — Static + Live-Speed Single-Call Estimator:** Count exact input tokens + look up model/provider TTFT, TPS, and pricing + basic task-type output multipliers.
2. **Phase 2 — Multi-Step Pre-Flight Planner & Dry-Run Mode:** Decompose tasks (coding, decks, video, research) into steps, add tool/plugin overhead estimates, and expose a pre-run ETA/cost range.
3. **Phase 3 — Transparent Proxy + Live Recalculation:** Stream actual execution, log `(predicted, actual)` telemetry, and dynamically tighten the remaining ETA via SSE.
4. **Phase 4 — Calibration Flywheel & Client Surfaces:** Replace heuristic multipliers with calibrated quantile regression, add VS Code/CLI/MCP integrations, and optional browser extension for closed web tools.

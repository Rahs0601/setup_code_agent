# AI History & Forward Deployed Engineer (FDE) Playbook

Reference guide for end-to-end AI delivery. Repo-specific engineering rules, read-only database guardrails, project ACLs, auditability/citations, structured outputs, and model abstraction live in [AGENTS.md](../AGENTS.md).

## 1. The 100-Year Arc of AI (1943–2043)

- **Foundations & Symbolic AI (1943–1974):** McCulloch & Pitts model the first artificial neuron (1943), Turing proposes the Turing Test (1950), and the Dartmouth Conference names the field (1956). Explicit rules and logic excel at chess and theorem proving, but are brittle in the real world.
- **Expert Systems & The AI Winters (1974–1997):** Enterprises encode human knowledge into if-then expert systems. Maintenance collapses under edge cases, triggering funding droughts (AI Winters). Backpropagation (1986) lays the math for modern neural networks.
- **Statistical ML & Big Data (1997–2011):** Shift from hand-coded rules to learning patterns from data. SVMs, Random Forests, and Gradient Boosted Trees (later XGBoost/LightGBM) dominate structured business data. Deep Blue beats Kasparov (1997); recommendation engines and fraud detection become production standards.
- **The Deep Learning Revolution (2012–2016):** AlexNet (2012) proves GPUs + deep neural networks beat hand-engineered features in Computer Vision. CNNs dominate vision; RNNs/LSTMs dominate sequences; DeepMind's AlphaGo (2016) masters intuition-heavy games via Reinforcement Learning.
- **Transformers & Foundation Models (2017–2023):** *Attention Is All You Need* (2017) introduces the Transformer. Scaling laws take over: pre-train once on internet-scale data, adapt to anything. BERT, GPT-3, and ChatGPT shift AI from single-task models to general-purpose reasoning and generation engines.
- **Agentic AI, Reasoning & Enterprise Integration (2024–2027):** Focus moves from chat interfaces to test-time compute, tool use, and multi-agent orchestration. The bottleneck is data grounding (RAG, Text-to-SQL), deterministic guardrails, evaluation pipelines, and embedding AI into legacy enterprise workflows.
- **Physical AI, World Models & Autonomous Systems (2028–2043 trajectory):** Foundation models merge with robotics, industrial edge systems, and causal world models. AI shifts from digital copilots to autonomous physical-world operators in manufacturing, logistics, healthcare, and scientific discovery.

## 2. Field-by-Field Dos and Don'ts

Pick the simplest, cheapest tool that solves the business problem. Do not throw an LLM at everything.

| AI Field | Best Used For | DO | DON'T |
| --- | --- | --- | --- |
| Classical ML & Tabular (XGBoost, LightGBM, Linear) | Churn, forecasting, OEE/predictive maintenance, credit scoring, pricing | Start with a simple baseline and spend 80% of your time on feature engineering and data leakage checks. | Don't use a deep neural net or LLM for structured tabular prediction when gradient boosting beats it at 1/100th the cost. |
| Computer Vision (CNNs, ViTs, VLMs) | Defect detection, OCR, safety monitoring, document parsing | Control lighting/camera angles at the source and use pre-trained VLMs for fast zero-shot prototyping. | Don't train a custom vision model from scratch before checking if data augmentation + fine-tuning a small edge model (e.g., YOLO) suffices. |
| NLP, LLMs & RAG | Enterprise search, document synthesis, Text-to-SQL, support automation | Invest in chunking, hybrid search (BM25 + vector), and reranking (in addition to strict schema validation; see `AGENTS.md`). | Don't fine-tune a model to inject new facts (use RAG). Fine-tuning is for style, tone, latency reduction, or domain-specific formatting. |
| Agentic & Multi-Agent Systems | Multi-step workflows, troubleshooting, automated ticket resolution, ops | Constrain agents with deterministic state machines (graph-based workflows) and bounded retries (plus HITL approvals for writes; see `AGENTS.md`). | Don't build an unconstrained autonomous swarm in production. Every extra agent hop multiplies latency, cost, and compounding error rates. |
| Time-Series & Industrial IoT | Sensor anomalies, demand forecasting, equipment telemetry | Respect temporal splits (never random train/test splits) and design for noisy, missing, or out-of-order edge telemetry. | Don't ignore domain physics. A simple statistical threshold + domain rule often catches 80% of anomalies before ML is needed. |
| MLOps & LLMOps | Serving, monitoring, cost control, governance | Version everything (data, prompts, schemas, model weights) and log every production trace (inputs, retrieved chunks, tool calls, latency, cost). | Don't ship without a fallback path (model router fallback, cached response, or graceful handoff to a human). |

## 3. FDE & End-to-End Owner Playbook

A Forward Deployed Engineer sits with the customer, untangles messy reality, ships to production, and owns the outcome.

### Phase 1: Discovery & Scoping (Week 1)

- **DO** shadow actual end-users (operators, analysts, ops teams) for a day before writing code. Watch where they copy-paste data, where they get stuck, and what "good enough" looks like.
- **DO** define a hard business metric (e.g., "cut root-cause troubleshooting time from 45 mins to 5 mins") and a hard technical acceptance bar before building.
- **DON'T** accept vague goals like "build an AI assistant for our data." Unscoped AI projects die in demo purgatory.
- **DON'T** trust claims that "our data is clean and ready." Assume 50% of your timeline goes into data access, permissions, and cleaning.

### Phase 2: Architecture & Prototyping (Weeks 2–3)

- **DO** build a thin vertical slice first: one end-to-end working path from real messy input to real user UI, even for 1 use case.
- **DON'T** over-engineer infrastructure on Day 1. Prove the core intelligence works on real data before setting up Kubernetes or complex microservices.
- *(Auditability/citations and model-layer abstraction are already mandated in `AGENTS.md`.)*

### Phase 3: Evals & Guardrails (Before Going Live)

- **DO** build a Golden Evaluation Dataset (50–200 real edge cases collected with domain experts) before tuning prompts or RAG. Run automated evals on every change.
- **DO** separate retrieval evals (did we fetch the right context?) from generation evals (did the model answer faithfully without hallucinating?).
- **DON'T** rely on "vibe checks" (testing 5 queries manually and declaring victory).
- *(Read-only replicas, strict RBAC/ACL, and deterministic validation layers for write/delete actions are already mandated in `AGENTS.md`.)*

### Phase 4: Production, Adoption & Ownership

- **DO** build a feedback loop directly into the UI (thumbs up/down + quick reason) and review failed traces weekly. Production failures are your best training/eval data.
- **DO** monitor unit economics: track cost per query, P95 latency, and token burn. A prototype that costs ₹50 per query at 1,00,000 queries/month is a failed system.
- **DON'T** disappear after deployment. Train client-side champions, simplify UX until it requires zero prompt-engineering skill, and iterate on real friction points.

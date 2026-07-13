# Enterprise RAG Reference Architecture on AWS

A reference architecture for an **enterprise, security-first RAG platform** built end-to-end on AWS: a ChatGPT-style assistant that answers **strictly from an organization's own documents**, backed by a Google-Docs-style collaborative authoring tool with **per-document access control** that flows all the way through to the chatbot's answers.

This repo is a **design artifact** — a single Excalidraw diagram plus this written rationale. The focus is the reasoning: how a real problem is translated into a cloud architecture, how the pieces connect, and *why* each decision was made.

> Designed by **Mariano La Penna** — [LinkedIn](https://www.linkedin.com/in/marianolapenna) · [Portfolio](https://marianolapenna.tech) · [GitHub](https://github.com/mlapenna)

![Architecture diagram](architecture.png)

- 🔍 **High-resolution / zoomable:** [`architecture.svg`](architecture.svg)
- ✏️ **Editable source:** [`architecture.excalidraw`](architecture.excalidraw)

---

## Design brief

A large hospital (~5,000 staff, ~10,000 internal documents, most 10–20 pages with a few 500–1,000-page outliers) needs a 24/7 internal knowledge assistant. Two surfaces:

- **`/chatbot-users`** — a minimal ChatGPT-style chat. A user asks a question; an AI answers **only** from the organization's documented procedures, rules, manuals and instructions.
- **`/documentador`** — a Google-Docs-like editor where the Processes & Quality team authors those documents, with what Google Docs lacks: **tags/labels, a document-state dropdown, expiry tracking, and full lifecycle management.**

**Hard requirements:**

- **Strict confidentiality & per-document ACL.** Each document's author decides who may access it — and that must directly constrain what the chatbot is allowed to use when answering. A user must **never** receive an answer drawn from a document they aren't authorized to see.
- **Sub-3-second** chat responses, **24/7**.
- **100% AWS** infrastructure. Only approved external calls are managed **LLM / embedding / reranker APIs** (OpenAI GPT, Cohere); everything else runs inside AWS.
- Regulated-data posture (PII/PHI/HIPAA-style compliance concerns).

---

## Architecture at a glance

### Edge & frontend
`Route 53` → `CloudFront` (CDN + cache, TLS via `Certificate Manager`) → `S3` static hosting → **Angular SPA** in the browser. Auth is **Cognito** (JWT + RBAC); the SPA sends its JWT on every request.

### API edge
A **stateless REST `API Gateway`** fronts the app, protected by **WAF + throttling + usage plans + per-user rate limits** (the first line of defense against both abuse and cost-blowing "chat DDoS"). A **Lambda authorizer** validates the JWT against Cognito's public keys; its result is **cached with a TTL** so we don't re-validate on every call. *(A viable simplification: use API Gateway's native JWT authorizer instead of a custom Lambda.)* This is **Permission filter #1** — resolving the user and the groups they belong to.

The platform exposes **two backends**:

| Surface | Transport | Compute |
|---|---|---|
| `/chatbot-users` | REST | **Lambda Orchestrator** (LangGraph) |
| `/documentador` | **WebSocket** API Gateway | **Lambda (Collab CRDT)** — Yjs/Automerge |

---

## The query path (RAG) — how an answer is built

Numbered to match the diagram:

1. **Orchestrator (Lambda + LangGraph)** loads the request's context from **DynamoDB**: the user's **permissions**, chat **history**, and the domain **glossary**.
2. **Query rewrite / screening** with a cheap, fast model (**GPT-4.1 nano**): paraphrase, expand, resolve abbreviations against the glossary (e.g. "OP" → "Orden de Pago"), and screen malicious/off-topic prompts.
3. **Embed** the rewritten query (**Cohere `embed-multilingual-v3`**).
4. **Retrieve** from **OpenSearch** — a **hybrid search** (lexical + vector) over chunks. Critically, each chunk carries a **denormalized ACL**, so retrieval is filtered to the caller's permissions at query time (**Permission filter #3**).
5. **Rerank** the candidates (**Cohere Rerank**) and keep the top-N most relevant chunks.
6. **Generate** the answer (GPT) grounded on those chunks only.
7. **Output guardrail** — an **LLM-as-judge** grounding check (GPT-4.1 nano): does the answer follow *only* from the retrieved chunks? If not, it's suppressed in favor of a safe "I can't answer that from the available documents" response.
8. **Persist** the exchange back to DynamoDB (chat history).

**Why this shape:** the cheap model does the cheap work (rewrite/screen/judge), the expensive model only writes the final answer, retrieval is permission-filtered *before* generation, and a grounding guardrail is the last gate against hallucination.

---

## Ingestion pipeline — light/heavy split

Ingestion is **event-driven** and triggered when a document is **published** (state = final), keeping the index in sync with authored content.

Two triggers feed the same pipeline: **incremental** ingestion when a document is published, and **bulk backfill** — a one-shot initial load of the entire pre-existing corpus (documents of any size), also used for full re-indexing (e.g. when the chunking strategy or embedding model changes). Bulk and outlier work is routed to the **HEAVY (EC2)** path.

`S3` (the single content source for ingestion — bodies are **never** read back from DynamoDB) emits an event → **Lambda Dispatcher** routes it to one of two queues:

- **`SQS` LIGHT → Lambda worker** for the common case (10–20 page docs).
- **`SQS` HEAVY → EC2 worker** for outliers (500–1,000 pages) and bulk re-index — work that would blow Lambda's time/memory envelope.

Both workers run the same stages:

1. **Textract** for PDF/scan/Office extraction (skipped for native Markdown).
2. **Chunking** (LangChain splitters).
3. **Embedding**.
4. **Index** into OpenSearch (chunks + vectors + denormalized ACL).
5. **Update DynamoDB** — mark `status = indexed` and store chunk references.

**Why the split:** most documents fit comfortably in Lambda (cheap, scales to zero); the rare giant document or a full re-index needs sustained CPU/RAM where a right-sized EC2 worker is cheaper and won't time out. SQS decouples spikes and gives retries/DLQ for free.

---

## The permission model (the heart of the design)

Access control is enforced in **three layers**, so a leak requires *all three* to fail:

| Layer | Where | What it does |
|---|---|---|
| **#1 Identity** | Authorizer / Cognito | Resolves the user and their groups from the JWT |
| **#2 Fine-grained authorization** | DynamoDB (SSOT) | The source of truth for *which documents/chunks* each user/group may access |
| **#3 Retrieval filtering** | OpenSearch | **Denormalized ACL on every chunk**, so retrieval physically cannot return unauthorized content |

Denormalizing the ACL into the search index (#3) is the key move: permissions are evaluated **at retrieval time**, so an unauthorized document can never even become a candidate for the answer — not merely hidden after the fact.

---

## Data model — SSOT and where things live

- **DynamoDB (single source of truth):** document metadata, **ACL**, tags, lifecycle state, chat history, glossary, the authored working doc + **CRDT log** + live connections, and **S3 pointers** (to each published snapshot, and to "body spill" for documents > 400 KB that exceed the item-size limit).
- **S3:** published document bodies and the content source for ingestion. DynamoDB holds pointers, not large blobs.

**Why:** DynamoDB gives single-digit-millisecond, autoscaling access to the hot metadata/ACL/history that every request touches; S3 is the cheap, durable home for large bodies. Neither is asked to do the other's job.

---

## Real-time collaboration

`/documentador` uses a **WebSocket API Gateway** (`collab + presence`) into a **Lambda running a CRDT** (Yjs/Automerge) to merge concurrent edits without conflicts, with the CRDT log persisted in DynamoDB. WebSocket is used **only** where you need push/presence (live co-editing); everything else stays on cheaper, stateless REST.

---

## Observability & audit

- **CloudWatch** — metrics, logs, latency/error monitoring, alarms.
- **CloudTrail** — API audit trail: *who accessed what*, essential for a regulated, confidentiality-first system.

---

## Selected design decisions & trade-offs

- **Serverless-first.** Lambda + managed services scale to zero and absorb spiky, 24/7-but-uneven hospital traffic without idle cost. EC2 appears **only** where sustained compute wins (heavy ingestion/re-index).
- **Latency budget (< 3 s).** Keep the hot path short (rewrite → retrieve → rerank → generate), do the heavy indexing work **offline** at publish time, cache the authorizer, and mitigate cold starts on the orchestrator. The dominant latency is the LLM call itself, not our plumbing.
- **Hallucination control is layered, not hopeful:** grounded generation over retrieved chunks **plus** an LLM-as-judge grounding gate, **plus** a defined "no answer" response when nothing relevant is found.
- **Managed OpenSearch** over self-hosting on EC2 — the operational cost of running a search cluster by hand isn't worth it here.
- **Cost/abuse control at the edge:** WAF + per-user rate limits + usage plans stop a user from hammering the chatbot to burn tokens/cost.

---

## Tech stack

**AWS:** Route 53 · CloudFront · Certificate Manager · S3 · Cognito · API Gateway (REST + WebSocket) · Lambda · EC2 · SQS · DynamoDB · OpenSearch (managed) · Textract · CloudWatch · CloudTrail
**AI / libraries:** OpenAI GPT (LLM + guardrail) · Cohere (embeddings + reranker) · LangChain · LangGraph · Yjs/Automerge (CRDT)
**Frontend:** Angular (SPA on S3/CloudFront)

---

> **Note:** This is a conceptual reference architecture — a design deliverable, not a deployed system. The diagram is the primary artifact; this document explains the reasoning behind it.

# Problem Statement Solutions — Soham Kulkarni

**Submission for the AI Secruity Engineer Trainee Problem statement.** The full formatted version (with figures and resume) is in
[**Problem_Statement_Submissions_Soham.pdf**](Problem_Statement_Submissions_Soham.pdf). All answers are reproduced below, with links to the code repositories.

---

## Problem Statement 1

### Part 1 — API Data Retrieval and Storage
**Question:** Fetch data from an external REST API, store it in a local SQLite database, and display the retrieved data. The API provides a list of books in JSON format with attributes like title, author, and publication year.

**Answer (GitHub repo):** [API-Data-Retrieval-and-Storage](https://github.com/Somicool/API-Data-Retrieval-and-Storage)

### Part 2 — Data Processing and Visualization
**Question:** Given a dataset containing information about students' test scores, fetch the data from an API, calculate the average score, and create a bar chart to visualize the data.

**Answer (GitHub repo):** [Data-Processing-and-Visualization](https://github.com/Somicool/Data-Processing-and-Visualization)

### Part 3 — CSV Data Import to a Database
**Question:** Write a Python script that reads data from a CSV file containing user information (e.g., name, email) and inserts it into a SQLite database.

**Answer (GitHub repo):** [CSV-Data-Import-to-a-Database](https://github.com/Somicool/CSV-Data-Import-to-a-Database)

### Part 4 — Most Complex Python Code
**Question:** Send a link to the most complex Python code you have written.

**Answer:** The ingestion orchestrator for NiriXan AI. It processes a video end to end, running detection and tracking, CLIP crop embeddings, attribute extraction, OSNet person re-identification, and whole-frame scene embeddings, then stores everything in SQLite + FAISS, with adaptive frame sampling and per-stage timing.

**Link:** [NiriXan AI — backend/app/ingestion/pipeline.py](https://github.com/Somicool/NiriXan-AI/blob/main/backend/app/ingestion/pipeline.py)

### Part 5 — Most Complex Database Code
**Question:** Send a link to the most complex database code you have written.

**Answer:** The threat-intelligence graph service for CyberShield AI. It extracts entities (domains, emails, phone numbers, crypto wallets, Telegram handles) from an incident and writes them into Neo4j as an Incident-centred graph, using MERGE for idempotent writes, so "what's connected to X" becomes a multi-hop graph traversal — the way real cybercrime-network discovery works.

**Link:** [CyberShield AI — backend/app/services/graph.py](https://github.com/Somicool/CyberShield-AI/blob/main/backend/app/services/graph.py)

---

## Problem Statement 2

### Part 1 — Self-rating
**Question:** Where would you rate yourself on (LLM, Deep Learning, AI, ML)? A, B, C [A = can code independently; B = can code under supervision; C = have little or no understanding]

**Answer:** **B** across all four (LLM, Deep Learning, AI, ML) — I can build and code in these areas under supervision. My strongest hands-on experience is with LLM applications (NiriXan's Gemini-based reporting with RAG over FAISS, and CyberShield's grounded assistant); I've used deep-learning models (YOLO, OSNet, InsightFace) inside real pipelines and applied ML with scikit-learn, and I'm comfortable going deeper with guidance.

### Part 2 — LLM Chatbot Architecture
**Question:** What are the key architectural components to create a chatbot based on LLM? Please explain the approach on a high level.

**Answer:** A production LLM chatbot is best thought of as a pipeline of specialised components, not a single call to a model. The query flows through the stages below (see the figure); the key architectural pieces are:

- **Frontend / API layer** — receives the user's message and handles authentication, sessions and rate-limiting.
- **Orchestration backend** — the controller that routes each request, manages retries and timeouts, and decides whether retrieval or tools are needed.
- **Prompt management** — assembles the final prompt from a system prompt, the conversation history and the current query, and budgets the context window.
- **Memory** — short-term (recent turns held in context) plus an optional long-term store (summaries or user facts in a database or vector store).
- **Retrieval layer (RAG)** — embeds the query and runs an approximate-nearest-neighbour search over a **vector database**, returning top-k context so the model answers from real data instead of its own memory.
- **LLM** — the core model (a hosted API such as Gemini/GPT, or a self-hosted open model), chosen on cost, latency and privacy.
- **Guardrails** — validate input and output: safety and policy checks, PII handling, and prompt-injection defence (essential once retrieval or tools are in play).
- **Tools / function-calling** — optional; lets the model take actions (lookups, API calls) rather than only producing text.
- **Post-processing** — formats the reply, adds citations for RAG answers, and enforces any output schema.
- **Logging & evaluation** — traces, user feedback and offline evals to measure quality and catch regressions.

![LLM chatbot architecture and request flow](figures/chatbot_architecture.png)

*Figure 1 — High-level architecture and request flow of an LLM chatbot (RAG + guardrails).*

**In my own work:** In NiriXan AI I built this retrieve-then-generate pattern with Gemini — the model only reports on detected evidence (tracked objects, plates, timestamps) pulled from the pipeline, never free-form guesses, which is exactly RAG with tight grounding. Coming from a security background, guardrails and the prompt-injection layer are the parts I would invest in most: once a chatbot can retrieve documents or call tools, untrusted text becomes an attack surface.

### Part 3 — Vector Databases
**Question:** Please explain vector databases. If you were to select a vector database for a hypothetical problem (you may define the problem) which one will you choose, and why?

**Answer:** A vector database stores high-dimensional **embeddings** — numeric representations of text, images or other data — and does fast **similarity search** (nearest-neighbour) over them using approximate indexes such as **HNSW** or **IVF**, which trade a little accuracy for large gains in speed at scale. You embed your data once, then query by *meaning* rather than exact keywords, which is what powers semantic search, **RAG**, deduplication, clustering and recommendations.

**Choosing one (with a defined problem):** In NiriXan AI I used **FAISS** — it is extremely fast, runs in-memory and needed no extra infrastructure for a single-node pipeline. But for a *production* problem — say semantic search over a company's security alerts and documents for an AI SOC, where data keeps growing and I need to filter by severity, source and time — the trade-offs matter more, so I compared the main options:

| Option | Type | Persistence | Metadata filtering | Scaling | Best fit |
| --- | --- | --- | --- | --- | --- |
| FAISS | In-memory library | No (manual save/load) | Limited | Single node | Fast prototyping, static embeddings |
| pgvector | Postgres extension | Yes | Yes (SQL) | Vertical + read replicas | Already on Postgres, modest scale |
| Qdrant | Dedicated vector DB | Yes | Yes (rich filters) | Horizontal (sharding) | Production semantic search, hybrid filtered queries |
| Pinecone | Managed SaaS | Yes | Yes | Managed / auto | No-ops, fastest to ship, less control |

**My choice: Qdrant** (with **pgvector** as the fallback if the team already runs Postgres and volume stays modest). For the AI-SOC problem it gives what FAISS cannot — persistence, rich metadata filtering (filter by severity, time and source alongside the vector search) and horizontal scaling — while staying open-source and self-hostable, which matters for sensitive security data.

---

## Problem Statement 3

### Part 1 — Project You're Proud Of
**Question:** One link of your project you built that you're proud of, and 3 lines on why it's hard.

**Project:** [NiriXan AI](https://github.com/Somicool/NiriXan-AI)

**Why it's hard:**
1. It chains several models (YOLOv10 detection, ByteTrack tracking, OSNet re-identification, PaddleOCR) into one real-time pipeline, where errors compound across stages and every stage has to be fast enough to keep up with live video.
2. Re-identifying the same person or vehicle across different cameras and frames is inherently noisy, so instead of forcing a guess I built confidence tiers, multi-frame OCR voting, and an "ambiguous" fallback.
3. Making it usable meant real performance engineering — for example cutting one bottleneck from 18.7s to 19ms — without sacrificing accuracy or the grounding of the results.

![NiriXan AI multi-model pipeline](figures/nirixan_pipeline.png)

*Figure 2 — NiriXan AI pipeline: video → adaptive sampling → YOLOv10 detection → ByteTrack tracking → per-object analysis (CLIP, attributes, OSNet re-ID, OCR) + scene embeddings → SQLite + FAISS → semantic search and grounded Gemini reports.*

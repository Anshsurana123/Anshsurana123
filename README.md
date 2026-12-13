# Ansh Surana

**Systems, AI Infrastructure & Security Engineering** — India

[Portfolio](https://anshsurana.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ansh-surana-884752305/) · [Email](mailto:anshsuran01@gmail.com)

---

I build low-level infrastructure and applied AI systems from first principles — vector storage engines and lossless compressors in **Rust**, security gateways in **Go**, low-latency retrieval pipelines in **Python**, and on-device assistants in **Kotlin**.

### Selected Systems

#### [vector-db-from-scratch](https://github.com/Anshsurana123/vector-db-from-scratch) · `Rust` `Axum`
Embedded and RESTful vector database implemented from scratch.
- HNSW approximate nearest-neighbor search, product quantization (PQ), and structured metadata filtering
- Append-only Write-Ahead Log (WAL) with CRC32 framing, atomic snapshots, tombstones/compaction, and crash recovery

#### [Kolmogorov-compression](https://github.com/Anshsurana123/Kolmogorov-compression) · `Rust` `WebAssembly` `Python`
81.7 KiB `#![no_std]` lossless compressor/decompressor targeting both WebAssembly and native runtimes.
- Combines format-aware structural lifting, FLAC/WavPack-style predictive DSP residual coding, and sandboxed MDL program synthesis (`KolVM` v0.3)
- Zero-cost vectorized SyGuS discovers closed-form laws in `< 75 ms`, beating `zstd -19` by up to `27.85x` on structured algorithmic telemetry

#### [Bitfrost](https://github.com/Anshsurana123/Bitfrost) · `Go` `Next.js` `Supabase`
Multi-tenant AI/API security gateway sitting transparently in front of upstream LLM providers.
- Canonical HMAC-SHA256 request signing, timestamp/replay protection, and per-tenant isolation
- In-memory semantic caching and tenant-isolated WebSocket telemetry

#### [RAGINGOA](https://github.com/Anshsurana123/RAGINGOA) · `Python` `FAISS` `Docker`
Voice-enabled multilingual Indic RAG (English, Hindi, Marathi) engineered around strict latency budgets.
- **0.68 ms P50** FAISS HNSW search and **17.04 ms P50** end-to-end retrieval across 148,854 vectors (**98.0% Recall@1**)
- Multi-tier safety guardrails and 104 automated unit, integration, and adversarial prompt-injection tests

#### [jagrut](https://github.com/Anshsurana123/jagrut) · `Kotlin` `Android` `ONNX Runtime`
Offline-capable English/Hindi & Hinglish Android voice assistant wired directly into OS internals.
- On-device ONNX wake-word pipeline (`16 kHz` PCM → mel spectrogram → embedding → wake-word model)
- Deterministic command routing, `AccessibilityService` UI macro automation, and policy-gated cloud AI fallback

#### [job-recruitment](https://github.com/Anshsurana123/job-recruitment) · `Python` `Information Retrieval`
Deterministic multi-stage candidate retrieval and ranking pipeline built for strict CPU-only constraints (100k+ corpus, `<= 5 min`, `<= 16 GB RAM`, zero external API calls).
- Funnel combining field-weighted BM25F, `bge-small-en-v1.5` dense embeddings, calibrated fit/anti-honeypot heuristics, and `ms-marco-MiniLM-L-6-v2` cross-encoder reranking

---

### More Shipped Projects

| Project | Stack | Summary |
|---|---|---|
| [veinpay](https://github.com/Anshsurana123/veinpay) | `TypeScript` `Next.js` `TigerGraph` | Zero-doxx cross-chain Web3 payment links with a pre-sign graph firewall blocking drainer and Sybil funds before signing |
| [TerraLoop](https://github.com/Anshsurana123/nasa-farm-hackathon) | `Python` `Next.js` `MapLibre` | NASA Space Apps adaptive crop-rotation platform fusing satellite observations (GRACE-FO, SMAP, GPM, HLS 30m) with biophysical simulation (124 offline tests) |
| [sentinel](https://github.com/Anshsurana123/sentinel) | `Next.js` `React` `Supabase` | Academic claim lineage engine with character-exact PDF citations, citation graphs, revision schedules, and interactive physics simulations |
| [HH-FaceChain](https://github.com/Anshsurana123/HHGOA-FACE-SCAN) | `Python` `InsightFace` `Polygon` | Facial embedding verification (`buffalo_l`), reverse-image social discovery, and tamper-evident on-chain provenance anchoring |
| [Sync Suite](https://github.com/Anshsurana123/collaborative-workspace) | `JavaScript` `Yjs` `WebSockets` | Real-time multiplayer workspace unifying rich-text docs, an infinite whiteboard, Kanban boards, and spreadsheets via CRDTs |

---

### Technical Stack

| Area | Tools |
|---|---|
| **Systems & Backend** | Rust, Go, Python, WebAssembly, Axum, Node.js, PostgreSQL, Supabase, Docker |
| **AI, Search & Edge** | FAISS, ONNX Runtime, BM25, Bi-Encoders / Cross-Encoders, InsightFace, Android SDK, Kotlin |
| **Web & Realtime** | TypeScript, Next.js, React, Tailwind CSS, Yjs CRDTs, WebSockets, MapLibre |

---

*Open to collaborating on AI infrastructure, retrieval/storage engines, and security tooling — reach out at [anshsuran01@gmail.com](mailto:anshsuran01@gmail.com).*

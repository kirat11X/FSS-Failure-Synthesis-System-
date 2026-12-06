# Failure Synthesis System (FSS)

**Crash-Tolerant Binary Telemetry Engine & Epistemically Grounded Root-Cause Synthesis Platform**

[![Java 21](https://img.shields.io/badge/Java-21%20(OpenJDK)-ED8B00?logo=openjdk&logoColor=white)](fss-core/)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](fss_py/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit%201.40%2B-FF4B4B?logo=streamlit&logoColor=white)](app.py)
[![Ollama Qwen3](https://img.shields.io/badge/Local%20LLM-Ollama%20%2F%20Qwen3-10B981)](bridge/investigation.py)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/ci.yml)

> **Quick Links:**
> [Problem Statement](#problem-statement) ·
> [Architecture & Pipeline](#architecture--end-to-end-pipeline) ·
> [Screenshots](#dashboard-screenshots) ·
> [Multi-Domain Datasets](test_data_and_manuals/README.md) ·
> [Evaluation](#quantitative-evaluation--research-positioning) ·
> [Quick Start](#quick-start) ·
> [Operational Runbook](RUNBOOK.md) ·
> [Wire Contract](contract/CONTRACT.md) ·
> [Project Report (PDF)](FSS_Minor_Project_Report.pdf) ·
> [Technical Walkthrough (Video)](FSS_Project_Technical_Walkthrough.mp4) ·
> [Research & Literature](research_papers/README.md)

<p align="center">
  <img src="assets/screenshots/fss_walkthrough.gif" alt="Failure Synthesis System End-to-End Walkthrough" width="95%" />
  <br />
  <em>End-to-end technical walkthrough: Java 21 BlockStore, Bounded Stdio IPC, Deterministic YAML Decoding, Hybrid Manual RAG & Live Dual-Tab Streamlit RCA (full HD video: <a href="FSS_Project_Technical_Walkthrough.mp4">FSS_Project_Technical_Walkthrough.mp4</a>).</em>
</p>

---

## Problem Statement

Distributed cyber-physical and cloud systems—multi-drone formations, autonomous vehicles, industrial PLC lines, warehouse AGVs, and microservice clusters—rarely fail inside a single node. Post-mortem Root-Cause Analysis (RCA) systematically breaks down under four compounding failures:

1. **The symptom and the root cause live in different producers.** A failure surfacing in Drone `474` (`LEFT_FORMATION`) or an API gateway (`HTTP 504`) is frequently triggered upstream by another producer (e.g., a `LIDAR_TIMEOUT` on Drone `298` or database connection-pool exhaustion). Single-source log inspection misses the causal origin.
2. **The telemetry layer fails at the worst moment.** In-memory buffers or unchecksummed append logs lose or corrupt tail records when the central collector crashes or loses power, destroying forensic evidence precisely when it is needed.
3. **Raw binary telemetry cannot be safely interpreted by an LLM.** Embedded systems emit compact binary frames with strict offsets, integer widths, signedness, endianness, and bit-flags. Feeding raw bytes or undocumented error codes to an unconstrained LLM invites fluent hallucinations—fabricated field values, invented meanings, and ungrounded causal claims.
4. **Producer clocks are unsynchronized and naive Log-RAG drops precision.** Comparing timestamps across independent nodes without clock-skew caution produces false causal ordering, while chunking raw logs into a vector database discards rare hex/fault codes and overflows context limits.

### What FSS Solves

FSS enforces a **strict dual-runtime architectural boundary** between deterministic evidence preservation (**Java 21**) and deterministic interpretation + audited synthesis (**Python 3.11+ & Local LLM**):

- **Crash-Tolerant Persistence:** Persists binary envelopes into fixed **64 KiB** single-source blocks via positional `FileChannel` I/O (`StandardOpenOption.DSYNC`), **CRC32** checksums per record and per 44-byte metadata entry, and deterministic torn-tail recovery.
- **Bounded Cross-Source Retrieval:** Enforces finite local-time query windows ($\le 1\text{ hour}$ / $3.6 \times 10^{12}\text{ ns}$), result caps ($\le 5{,}000$ latest events/call), and at most **3** Java stdio IPC calls per investigation (`64 MiB` frame limit)—never dumping unbounded history.
- **Deterministic Schema Decoding & Epistemic Quarantine:** Decodes binary payloads exclusively via versioned YAML schemas ([`schemas/`](schemas/) & [`config/payload_schemas.yaml`](config/payload_schemas.yaml)). Unconfigured event types, malformed payloads, and trailing opaque bytes are explicitly quarantined (`UNKNOWN_EVENT_TYPE`, `MALFORMED_PAYLOAD`, `PARTIALLY_DECODED`) and reported in `data_gaps`—raw bytes never reach the LLM.
- **Knowledge-Grounded, Citation-Audited Synthesis:** Indexes external Company Manuals (`.pdf`, `.docx`, `.md`, `.txt`, `.json`, `.csv`) via Hybrid **BM25S + Dense (`all-MiniLM-L6-v2`) RRF (`k=60`) RAG**, applies a preflight Qwen3 BPE token budget guard (`DEFAULT_NUM_CTX = 16,384`), separates **Observed Facts** from **Inferences**, preserves unsynchronized-clock caveats, and validates every output claim through an Independent Reviewer and a 4-Tier [`CitationAuditor`](bridge/citation_auditor.py).

---

## Architecture & End-to-End Pipeline

<p align="center">
  <img src="assets/screenshots/system_architecture.png" alt="Failure Synthesis System Dual-Runtime Architecture" width="95%" />
</p>

### 8-Stage Investigation Pipeline

<p align="center">
  <img src="assets/screenshots/pipeline_workflow.png" alt="FSS Bounded Multi-Stage Investigation Pipeline" width="95%" />
</p>

1. **Ingestion & Crash-Safe Block Storage ([`fss-core/`](fss-core/src/main/java/))**
   - Live MQTT 5 telemetry (`Ingestion.IngestionMain` + `MqttTransportAdapter`), synthetic 3-agent swarm streams (`Ingestion.SyntheticDataMain`), or batch binary files (`Ingestion.FileIngestor`) write Big-Endian `envelope.cfg` frames (`>IQII`: `agent_id`, `timestamp_ns`, `payload_len`, `event_type`).
   - `StorageWorker` drains lock-free `TelemetryBuffer` rings through `SegmentManager` into 64 KiB blocks in `blocks.dat` (`DSYNC` + 8-byte `CRC32` per record) and 44-byte `CRC32`-protected entries in `block-metadata.dat` + per-agent `agent-*.map` indices.
   - Format converters in [`bridge/java_retriever.py`](bridge/java_retriever.py) and [`scripts/convert_ardupilot_bin_to_fss.py`](scripts/convert_ardupilot_bin_to_fss.py) automatically translate ArduPilot DataFlash (`0xA3 0x95`) and Contract v0 (`0x5A 0xF5`) binaries prior to Java ingestion.

2. **Query Planning & Bounded Validation ([`bridge/investigation.py`](bridge/investigation.py))**
   - The Planner parses the investigator's root-cause question and enforces an explicit local-time window of **at most 1 hour**. Missing, unbounded, or $>1\text{ h}$ windows fail closed with `needs_clarification` before touching Java.

3. **Bounded Java Stdio IPC Retrieval ([`bridge/retrieval_ipc.py`](bridge/retrieval_ipc.py) ↔ [`RetrievalIpcServer.java`](fss-core/src/main/java/Retrieval/RetrievalIpcServer.java))**
   - Communicates over persistent `stdin`/`stdout` pipes using `[4-byte Big-Endian uint32 length][UTF-8 JSON]` framing (dedicated reader threads prevent 64 KiB OS pipe deadlocks).
   - Prunes segments and blocks by `uint64` producer timestamps, verifies per-record `CRC32`, caps each response at **5,000** latest records (setting `truncated = true` when exceeded), blocks duplicate queries, and limits each investigation to **at most 3** IPC calls.

4. **Deterministic Decoding & Epistemic Quarantine ([`fss_py/decoder.py`](fss_py/decoder.py), [`fss_py/evidence.py`](fss_py/evidence.py))**
   - Unpacks payloads deterministically against the active YAML schema (`auto-detected` across 7 domain schemas in `BIN + Manual RCA` mode).
   - Tags every fact under the 3-level epistemic model (*decoded*, *documented*, *unknown*), computes clock-skew caveats, and quarantines unknown/corrupt bytes into `data_gaps`.

5. **Hybrid Company Manual RAG ([`bridge/hybrid_rag.py`](bridge/hybrid_rag.py), [`bridge/knowledge_base.py`](bridge/knowledge_base.py))**
   - Recursively indexes vendor manuals with provenance (`source_filename`, `page_number`, `section`) using **BM25S** (preserving exact hex/fault identifiers like `0x11` or `SUBSYS_16_ECODE_2`) fused with local dense embeddings (`all-MiniLM-L6-v2` / CPU fallback) via Reciprocal Rank Fusion (`k=60`, `top_k=8`).

6. **Stage-0 Sufficiency Gate & Preflight Budget Guard ([`bridge/sufficiency_gate.py`](bridge/sufficiency_gate.py), [`bridge/synthesizer.py`](bridge/synthesizer.py))**
   - `evaluate_sufficiency()` verifies that retrieved telemetry is non-empty and covers the queried timeframe (abstaining with `INSUFFICIENT_EVIDENCE` on blackouts).
   - `preflight_budget_guard()` preserves earliest anomaly onsets, state transitions, and window endpoints while run-length compacting repeated steady-state records to fit dynamic `num_ctx` buckets (`2,048`–`32,768`, `DEFAULT_NUM_CTX = 16,384`).

7. **Analyst Synthesis & Independent Reviewer Loop ([`bridge/investigation.py`](bridge/investigation.py))**
   - Runs a local model (`llama-server` → `Ollama` `qwen3:4b-instruct-2507-q4_K_M` / `qwen2.5` → local HF snapshot; fails closed if unavailable) in two passes: an **Analyst** emitting structured JSON (`root_cause_hypothesis`, `observed_facts`, `inferences`, `uncertainties`, `data_gaps`) and an **Independent Reviewer** issuing `supported`, `retrieve_more` (up to 3 total calls), or `clarify`.

8. **4-Tier Citation Audit & Provenance Export ([`bridge/citation_auditor.py`](bridge/citation_auditor.py), [`bridge/report_exporter.py`](bridge/report_exporter.py))**
   - Audits every emitted claim across 4 deterministic tiers: **T1** ID & Entity Binding, **T2** Attribution Refinement, **T3** Atomic Claim Entailment, and **T4** 5-Axis ForceBench Warrant Auditing—assigning badges (`VERIFIED_SUPPORTED`, `UNGROUNDED_CLAIM`, `ENTITY_MISMATCH`, `FORCE_OVERCLAIM`, `ABSTAINED`).
   - Exports downloadable JSON provenance bundles (`java_retrievals`, `evidence_provenance`, `citation_audit`) in the UI and SHA-256-sealed JSON-LD, HTML, and PDF briefs via CLI.

### Enforced Hard Rules

| Rule | Enforcement Mechanism | Verification |
|---|---|---|
| Java never interprets payload bytes | `EnvelopeConfig` / `BlockStore` read only header framing and copy payload bytes opaquely | `ContractVectorsTest` |
| Python never reads Java storage files | Dashboard and session pipelines query strictly through framed `Retrieval.RetrievalMain` stdio IPC | [`tests/test_retrieval_ipc.py`](tests/test_retrieval_ipc.py) |
| Every retrieval is strictly bounded | Local window $\le 1\text{ h}$, cap $\le 5{,}000$ records/call, max $3$ IPC calls/query, no clamping | [`tests/test_storage_ipc_retriever.py`](tests/test_storage_ipc_retriever.py) |
| Unknowns stay unknown | `UNKNOWN_EVENT_TYPE`, `PARTIALLY_DECODED`, `MALFORMED_PAYLOAD`; raw bytes never enter LLM prompts | [`tests/test_context_budget_guard.py`](tests/test_context_budget_guard.py) |
| Producer timestamps preserved | `uint64` nanosecond timestamps end-to-end with unsigned comparisons and explicit clock-skew caveats | [`tests/test_bin_rag_tab.py`](tests/test_bin_rag_tab.py) |

---

## Dashboard Screenshots

The dual-tab Streamlit interface ([`app.py`](app.py) → [`query_app.py`](query_app.py)) supports both continuous **Live / BlockStore RCA** and zero-preselection **BIN + Manual RCA** on isolated temporary Java stores.

### 1. `BIN + Manual RCA` Workspace & Auto-Schema Ingestion
Upload or pick any `.bin`/`.fss.bin` telemetry file and optional Company Manual (`.pdf`, `.md`, `.txt`, `.docx`), auto-detect the matching YAML schema, and provision an isolated Java `BlockStore` + `HybridRetriever` session.

<p align="center">
  <img src="assets/screenshots/ui_bin_manual_tab.png" alt="BIN + Manual RCA Tab UI" width="88%" />
</p>

### 2. Grounded Root-Cause Hypothesis & Observed Facts with Inline Provenance
Every causal claim and observed fact carries verifiable inline telemetry citations (`[D298 · 15:37:03.050 · LIDAR_STATUS]`) and manual rule citations (`[Manual · aerodrone_inc_manual.md · ...]`), strictly separating facts from hypotheses.

<p align="center">
  <img src="assets/screenshots/ui_grounded_hypothesis.png" alt="Grounded Root-Cause Hypothesis and Observed Facts" width="88%" />
</p>

### 3. Independent Reviewer Verdict, Bounded Retrievals `(1/3)` & Citation Audit Export
Displays the Independent Reviewer assessment alongside expandable `Java retrievals (1/3)`, `Evidence provenance`, `Citation audit`, and one-click `Download combined evidence JSON` powered by local Ollama (`qwen3:4b-instruct-2507-q4_K_M`).

<p align="center">
  <img src="assets/screenshots/ui_live_blockstore_rca.png" alt="Live BlockStore RCA Reviewer and Provenance Output" width="88%" />
</p>

---

## Multi-Domain Schemas & Verification Bundles

One codebase covers **7 domain schemas** ([`schemas/`](schemas/) + [`config/payload_schemas.yaml`](config/payload_schemas.yaml)) and **11 self-contained telemetry + vendor manual bundles** in [`test_data_and_manuals/`](test_data_and_manuals/README.md):

| Domain | Schema File | Representative Bundles |
|---|---|---|
| **UAV / Drone Swarms** | [`schemas/drone_v0.yaml`](schemas/drone_v0.yaml), [`schemas/mavlink_common_v0.yaml`](schemas/mavlink_common_v0.yaml), [`config/payload_schemas.yaml`](config/payload_schemas.yaml) | `01_real_ardupilot_log171` (DataFlash `log171.bin`), `02_real_px4_baro_dropout`, `06_custom_drone_swarm_298_474`, `09_custom_blackout_data_gap`, `11_custom_persisted_blockstore_dat` |
| **Cloud Microservices & Clusters** | [`schemas/microservices_v0.yaml`](schemas/microservices_v0.yaml) | `03_real_rcaeval_microservices` (Online Boutique cascade), `05_real_loghub_cluster` (HDFS DataNode ops) |
| **Autonomous Vehicles (CAN)** | [`schemas/autonomous_vehicle_v0.yaml`](schemas/autonomous_vehicle_v0.yaml) | `04_real_can_vehicle_bigendian` (Big-Endian CAN ECU/ABS fault + opaque `0x0499`) |
| **Industrial PLC Lines** | [`schemas/industrial_plc_v0.yaml`](schemas/industrial_plc_v0.yaml) | `07_custom_industrial_plc_line` (Spindle thermal drift → interlock trip) |
| **Warehouse AGV Fleets** | [`schemas/warehouse_robots_v0.yaml`](schemas/warehouse_robots_v0.yaml) | `08_custom_warehouse_agv_skew` (Cross-AGV failure under skewed clocks) |
| **Financial HFT Gateways** | [`schemas/financial_hft_v0.yaml`](schemas/financial_hft_v0.yaml) | `10_custom_hft_fix_storm` (`FIX_CANCEL_REJECT` burst) |

---

## Quantitative Evaluation & Research Positioning

### Literature Positioning Across 5 Research Directions

<p align="center">
  <img src="FSS_5_Approach_Comparison.png" alt="Literature Comparison Across 5 Research Directions" width="95%" />
</p>

### 5-Stage Confusion-Matrix Evaluation (`scripts/eval_metrics_matrix.py`)

<p align="center">
  <img src="assets/screenshots/eval_confusion_matrix.png" alt="FSS Quantitative Confusion-Matrix Metrics Across Pipeline Stages" width="90%" />
</p>

| Evaluation Stage | Samples | TP | FP | FN | TN | Precision | Recall | F1 | Accuracy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **1A: Contract v0 Envelope & Frame Rejection** | 2,000 | 1,000 | 0 | 0 | 1,000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **1B: Java BlockStore Persist & CRC32 Integrity** | 1,025 | 25 | 0 | 0 | 1,000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **2A: Bounded Window Retrieval (Java IPC)** | 6,000 | 1,974 | 0 | 0 | 4,026 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **3A: Deterministic Epistemic Quarantine** | 1,000 | 600 | 0 | 0 | 400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **3B: Sufficiency Gate Abstention (Bundles)** | 10 | 1 | 0 | 0 | 9 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **4: Citation & Epistemic Warrant Guardrail** | 37 | 22 | 0 | 0 | 15 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **5A: Heuristic Event Collection (per Event)** | 28,000 | 431 | 2,769 | 946 | 23,854 | 0.1347 | 0.3130 | 0.1883 | 0.8673 |

Additional measured highlights from the verification suite ([`scripts/eval_metrics_matrix.py`](scripts/eval_metrics_matrix.py), [`FSS_Minor_Project_Report.pdf`](FSS_Minor_Project_Report.pdf)):
- **Java Persistence & Retrieval:** `1,000 / 1,000` intact read-back (`94.71 ms` ingest, `94.31 ms` retrieve), `100 / 100` critical-event retention, and `25 / 25` bit-flip / torn-tail traps caught by `CRC32`.
- **Decoder & RAG:** `168,525.4 events/s` deterministic decoding with `0` raw-byte leaks; `Recall@3 = 0.90` and `MRR = 0.85` across the multi-domain manual bundles.
- **ForceBench & Live Ollama (`qwen3:4b-instruct-2507-q4_K_M`):** `0.0` domain-neutral overclaim violation rate (`MVR`) across 15 ForceBench contrastive pairs; **100% root-source citation** and **100% fault keyword recovery** across 4 live end-to-end bundles using `1` Java IPC call per run (`66.86–110.29 s`), with `CitationAuditor` strictly flagging `ENTITY_MISMATCH` and `FORCE_OVERCLAIM` when unretried drafts drifted.

---

## Quick Start

### Prerequisites
- **Java:** JDK 21+ and Apache Maven
- **Python:** Python 3.11+
- **Local LLM Runtime (installed separately):** [Ollama](https://ollama.com/) (`ollama pull qwen3:4b-instruct-2507-q4_K_M` or `qwen3:4b`) or `llama-server` (`http://127.0.0.1:8080`)

### 1. Install & Compile

```bash
# Python dependencies + editable install (bridge & fss_py)
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -e .

# Compile Java core (fss-core/) & generate dependency classpath
bash bridge/compile.sh
```

### 2. Launch the Live Dashboard

```bash
# Starts environment checks, compiles Java if stale, verifies Ollama, and launches Streamlit on :8501
./start_all.sh
# Or lightweight launcher:
./start.sh
```

Open `http://127.0.0.1:8501` in your browser. See [`RUNBOOK.md`](RUNBOOK.md) for Ollama systemd tuning (`OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`), `num_ctx` sizing, and live MQTT ingestion (`Ingestion.IngestionMain` / `Ingestion.SyntheticDataMain`).

### 3. Alternative Entrypoints (CLI & Docker)

```bash
# Headless CLI investigation with JSON-LD / HTML / PDF export
./run_pipeline.sh --fixture fixtures/golden/scenario_298_474.bin --query "Why did drone 474 leave formation?"

# Legacy CRT UI
./run.sh

# Docker container (JDK 21 + Python 3.11 + Streamlit on :8501)
docker build -t fss:latest .
docker run -d --name fss-app -p 8501:8501 fss:latest
```

### 4. Run Verification & Evaluation Suites

```bash
# Verify golden Contract v0 fixtures and vectors
python fixtures/generate_fixtures.py --check

# Run active architecture verification suites (see RUNBOOK.md for full options)
python -m pytest \
  tests/test_context_budget_guard.py \
  tests/test_bin_rag_tab.py \
  tests/test_retrieval_ipc.py \
  tests/test_storage_ipc_retriever.py \
  tests/test_qwen3_think_budget.py \
  tests/test_citation_auditor.py \
  tests/test_adversarial_citations.py \
  tests/test_whole_dataset_and_vendor_rag.py -k "not test_real_dataset"

# Run the 5-stage confusion-matrix evaluation harness
python scripts/eval_metrics_matrix.py --n-logs 1000 --live-ollama-sample 0

# Run the Java crash-tolerance harness (SIGKILL, byte-truncation sweep, bit-flips)
./fss-core/crash-harness.sh
```

---

## Repository Structure

```text
.
├── app.py & query_app.py          # Active Dual-Tab Streamlit UI (Live / BlockStore RCA & BIN + Manual RCA)
├── streamlit_app.py               # Legacy CRT research dashboard
├── fss-core/                      # Java 21 crash-safe 64 KiB BlockStore, MQTT 5 & FileIngestor, RetrievalMain IPC
├── bridge/                        # Python IPC client, BinRagSession, HybridRetriever, Investigation, CitationAuditor, Synthesizer
├── fss_py/                        # Contract v0 wire parser, YAML schema registry, deterministic decoder, evidence builder
├── config/ & schemas/             # 7 domain YAML payload schemas + active swarm schema
├── test_data_and_manuals/         # 11 multi-domain telemetry + vendor manual verification bundles
├── fixtures/ & contract/          # Frozen Contract v0 specification, TSV test vectors, and golden binaries
├── knowledge_base/                # Drop-in folder for domain manuals auto-indexed in Live / BlockStore RCA
├── scripts/                       # Format converters (ArduPilot, PX4 ULog, MCAP, RCAEval, CAN, Loghub), Playwright & eval harnesses
├── tests/                         # Unit, IPC, property-based (Hypothesis), adversarial citation, and E2E integration suites
├── research_papers/               # Project papers, real-world incident significance survey, and 21 curated arXiv PDFs
├── assets/screenshots/            # Architecture diagrams, pipeline figures, UI screenshots, and confusion-matrix chart
├── FSS_Minor_Project_Report.pdf   # Full Minor Project technical report
├── FSS_Project_Technical_Walkthrough.mp4  # End-to-end technical walkthrough video
├── RUNBOOK.md                     # Detailed operations, Ollama setup, and troubleshooting guide
├── Dockerfile & .github/workflows/ci.yml  # Container image and dual Java 21 + Python 3.11/3.12 CI workflow
└── start_all.sh / start.sh / run_pipeline.sh / run.sh
```

---

## Team & Academic Context

Developed as **Minor Project (Team No. 25)**, Department of Computer Science & Engineering, **Punjab Engineering College (Deemed to be University), Chandigarh** (2026–27), under the guidance of **Dr. Sudesh** and **Mr. Mayank**:

- **Kritansh Uppal** (`24103042`)
- **Arnav Sachdeva** (`24103068`)
- **Sumit Rai** (`24103108`)
- **Vibhanshu** (`24103124`)

For full requirements traceability (`FR-01..13`, `NFR-01..10`), formal invariants, and external literature benchmarks, see [`FSS_Minor_Project_Report.pdf`](FSS_Minor_Project_Report.pdf), [`research_papers/project_papers/FSS_RESEARCH_PAPER.md`](research_papers/project_papers/FSS_RESEARCH_PAPER.md), and [`research_papers/research_significance/IRL_SIGNIFICANCE.md`](research_papers/research_significance/IRL_SIGNIFICANCE.md).

# Failure Synthesis System (FSS) — Operational Runbook

This runbook documents how to operate, configure, verify, and troubleshoot the live Failure Synthesis System (FSS) running on Linux (validated on Fedora 44 with OpenJDK 25 / `--release 21`, Python 3.11–3.13, Ollama, and NVIDIA CUDA/CPU fallback).

---

## 1. Quick Start: Dual-Tab Query Dashboard

Start the dashboard and pre-flight checks with either launcher from the repository root:

```bash
./start.sh      # accepts --port, --address, -h
# or
./start_all.sh  # full environment + Java + Ollama orchestrator
```

Access the live dashboard at: `http://127.0.0.1:8501` (or pass `--port 8502` / `--address 0.0.0.0`).

### What `./start_all.sh` Performs Automatically
1. Sets `NO_PROXY="127.0.0.1,localhost"` and sources `fss_env.sh`.
2. Activates `.venv/` if present, checks Python 3.11+, verifies `import bridge; import fss_py` (running `pip install -e .` if missing), and verifies Java 16+ (targeting `--release 21`).
3. Compiles `fss-core` cleanly via `bridge/compile.sh` whenever `fss-core/target/classes/Retrieval/RetrievalMain.class` or `fss-core/target/dependency-classpath.txt` is missing/stale (or with `--rebuild`).
4. Checks Ollama (`http://127.0.0.1:11434/api/tags`) or `llama-server` (`http://127.0.0.1:8080/health`).
5. Cleanly terminates any stale Streamlit processes and frees port `8501` without orphaning external services, then starts `python -m streamlit run app.py` headless (`app.py` delegates to [`query_app.py`](query_app.py)).

---

## 2. Two Live Dashboard Modes (`app.py` / `query_app.py`)

### Tab 1: `Live / BlockStore RCA`
- **Backing Store**: Configured in [`storage.properties`](storage.properties) (`root=./test-data`, `envelopeConfig=./envelope.cfg`).
- **Telemetry Ingestion (Live MQTT / Synthetic)**:
  - `Ingestion.IngestionMain` consumes MQTT 5 frames on `localhost:1883` (`$share/failure-synthesis/fleet/telemetry`) into `IngestionStorageRuntime`.
  - `Ingestion.SyntheticDataMain` produces continuous 3-agent telemetry (`0x01 FORMATION_STATUS`, `0x02 NAVIGATION_AVOIDANCE_STATUS`).
- **Retrieval & Schema**:
  - Persistent Java IPC client ([`bridge/retrieval_ipc.py`](bridge/retrieval_ipc.py)) connects to `Retrieval.RetrievalMain ./storage.properties`.
  - Uses [`config/payload_schemas.yaml`](config/payload_schemas.yaml) (`drone_swarm_v1`).
  - Recursively indexes documents inside repository-root `knowledge_base/` using [`bridge/hybrid_rag.py`](bridge/hybrid_rag.py).
- **Investigation Constraints**:
  - Requires an explicit **local-time window <= 1 hour** (endpoints converted to inclusive Unix epoch `uint64` nanoseconds). Unbounded/missing/>1h windows return `needs_clarification` before calling Java.
  - Hard cap of **3 Java retrieval calls per query** (`max_records <= 5,000` latest events/call; duplicate `(source, start_ns, end_ns, event_type)` calls blocked).
  - Separate Planner -> Analyst -> Independent Reviewer -> 4-Tier [`CitationAuditor`](bridge/citation_auditor.py) passes; exports downloadable `evidence_provenance_*.json`, `java_retrievals_*.json`, and `fss_evidence_*.json`.

### Tab 2: `BIN + Manual RCA` (`bridge/bin_rag_session.py`)
- **Zero-Preselection Manual Upload or Selection**:
  - **Telemetry (`.bin`)**: Upload via `st.file_uploader` or select an existing file from `test_data_and_manuals/`, `fixtures/`, or `test_data/`.
  - **Company Manual (RAG)**: Upload `.pdf`, `.md`, `.txt`, or `.docx`, choose an existing manual from `test_data_and_manuals/` / `knowledge_base/`, or run **Telemetry-only**.
- **Format Auto-Conversion**:
  - ArduPilot DataFlash (`0xA3 0x95`) -> Contract v0 (`0x5A 0xF5`) -> Big-Endian `envelope.cfg` (`>IQII`) via [`scripts/convert_ardupilot_bin_to_fss.py`](scripts/convert_ardupilot_bin_to_fss.py) + [`bridge/java_retriever.py`](bridge/java_retriever.py).
  - Contract v0 (`0x5A 0xF5`) -> Big-Endian `envelope.cfg` (`>IQII`).
  - Native Big-Endian `envelope.cfg` streams validated directly.
- **Session Isolation**:
  - Provisions an isolated `tempfile.mkdtemp(prefix="fss_bin_session_")` with `store/`, `manual/`, and `storage.properties` (`fallbackToRepoDefaults=false`).
  - Invokes Java `Ingestion.FileIngestor` to build an isolated `blocks.dat` / `block-metadata.dat` / `segments/` store, starts a dedicated `Retrieval.RetrievalMain` IPC client, auto-detects the matching YAML schema across all 8 schemas (`config/payload_schemas.yaml` + `schemas/*.yaml`), indexes the manual into an isolated `HybridRetriever` corpus, pre-fills the detected local ISO-8601 span (`<= 1 h`), and renders inline provenance (`[D<src> · HH:MM:SS.mmm · <EVENT>]` and `[Manual · <filename> · p.<page>/<section>]`).

---

## 3. Java Core (`fss-core/`) & IPC Wire Protocols

### Compilation & Classpath Generation
`pom.xml` resides at the repository root (`edu.fss:fss-core:0.1.0-SNAPSHOT`, Maven `--release 21`):

```bash
bash bridge/compile.sh
# Equivalent:
mvn -q -DskipTests compile dependency:build-classpath "-Dmdep.outputFile=fss-core/target/dependency-classpath.txt"
```

### Key Java Entrypoints
- `Ingestion.FileIngestor <storage.properties> <file.bin> [--append]`: Streams Big-Endian `envelope.cfg` frames into `IngestionStorageRuntime` (`StorageWorker` + `TelemetryBuffer` + `SegmentManager` + `BlockStore`). Deletes `<root>` before ingestion unless `--append` is passed.
- `Retrieval.RetrievalMain [storage.properties]`: Opens `BlockStore`, `BlockMetadataStore`, and `SegmentMetadataStore`, writes `"Retrieval IPC server ready"` to `stderr`, and serves **4-byte Big-Endian length-prefixed UTF-8 JSON** requests (`<= 64 MiB` frame max) over `stdin`/`stdout`.
- `Ingestion.IngestionMain` / `Ingestion.SyntheticDataMain`: Live MQTT 5 subscriber (`localhost:1883`) and 3-agent swarm producer (`0x01`, `0x02`).

### IPC Limits & Framing Rules
- Framing: `[4B Big-Endian uint32 length][UTF-8 JSON]` (`bridge/retrieval_ipc.py` <-> `Retrieval.RetrievalIpcServer`).
- Dedicated `stdout` and `stderr` reader threads prevent 64 KiB OS pipe deadlocks.
- Java stores `8-byte Big-Endian CRC32` per frame in `blocks.dat` (`StandardOpenOption.DSYNC`) and 44-byte `CRC32`-checksummed metadata records in `block-metadata.dat` (truncating torn tails `< 44` B).

---

## 4. Environment Setup & Unified Python Dependencies

Install all dependencies from the single consolidated [`requirements.txt`](requirements.txt) plus editable package registration:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -e .

# Verify imports
python -c "import bridge, fss_py, streamlit; print('FSS runtime imports OK')"
```

### Local Model Backend Resolution (`LocalModelBackend.resolve()`)
Priority order in [`bridge/investigation.py`](bridge/investigation.py) & [`bridge/synthesizer.py`](bridge/synthesizer.py):
1. `llama-server` at `LLAMA_SERVER_URL` (default `http://127.0.0.1:8080/health`)
2. **Ollama** at `OLLAMA_URL` (default `http://127.0.0.1:11434/api/tags`), preferring `qwen3:4b` (resolving e.g. `qwen3:4b-instruct-2507-q4_K_M`) -> `qwen2.5:3b` -> `qwen2.5:1.5b` -> `qwen2.5:7b`
3. Local Hugging Face snapshot (`LOCAL_MODEL_PATH` / `QWEN_MODEL_SNAPSHOT` in `fss_env.sh`, offline `HF_HUB_OFFLINE=1`)

> Note: The active query dashboard (`query_app.py` / `bridge/investigation.py`) fails closed with `LocalModelUnavailable` if no model backend is reachable; it never emits fake deterministic answers as live RCA.

---

## 5. Ollama Service Configuration, Dynamic `num_ctx` & BPE Token Budget Guard

### Recommended Linux Systemd Environment (`/etc/systemd/system/ollama.service.d/override.conf`)
```ini
[Service]
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_NUM_PARALLEL=1"
```
Verify live systemd configuration:
```bash
systemctl show ollama --property=Environment
ollama ps
```

### Dynamic Context Sizing & CPU Fallback (`bridge/synthesizer.py`)
- `DEFAULT_NUM_CTX = 16384` (never allowing Ollama's 4,096 default to silently drop early telemetry with HTTP 200).
- `query_ollama()` computes conservative Qwen3 BPE token counts (`estimate_tokens`: counting digits, split subwords, underscores, punctuation) and rounds `prompt_tokens + response_headroom + 512` up through buckets `(2048, 4096, 8192, 12288, 16384, 24576, 32768)`.
- On CUDA out-of-memory / KV-cache HTTP errors, retries automatically with `num_gpu: 0` (CPU fallback) unless `OLLAMA_DISABLE_CPU_FALLBACK=1`.
- Before dispatch, `preflight_budget_guard()` preserves earliest stream anomaly onsets, transitions, and window endpoints while run-length compacting repeated steady-state records (`BUDGET_GUARD_COMPACTION` disclosed in `data_gaps`).

---

## 6. Legacy CLI & CRT UI Entrypoints

- **Legacy CLI Pipeline**: `./run_pipeline.sh --fixture fixtures/golden/scenario_298_474.bin --query "Why did drone 474 leave formation?"` invokes `bridge/pipeline_runner.py` (with `Stage 0` `sufficiency_gate.py`, `CitationAuditor`, 8-part stdout brief, and JSON-LD/HTML/PDF export).
- **Legacy CRT UI**: `./run.sh` launches [`streamlit_app.py`](streamlit_app.py) on port `8501`.

---

## 7. Docker Deployment & CI

### Docker
```bash
docker build -t fss:latest .
docker run -d --name fss-app -p 8501:8501 fss:latest
```
The multi-runtime [`Dockerfile`](Dockerfile) installs Eclipse Temurin JDK 21 + Python 3.11+ from unified `requirements.txt`, compiles Java via `bridge/compile.sh`, and runs `./start.sh` with a native `/_stcore/health` check on port `8501`.

### GitHub Actions CI (`.github/workflows/ci.yml`)
Runs on `push` / `pull_request` to `main`, `master`, `integration-bridge`, and `linux_integration` across Python `3.11` & `3.12` + Temurin Java 21:
1. `mvn -f pom.xml compile` & `bash bridge/compile.sh` (verifying `pom.xml` compilation)
2. `pip install -r requirements.txt && pip install -e .`
3. Runs core verification suites (`test_uint64_roundtrip.py`, `test_pipe_deadlock_64kb.py`, `test_timeout_orphan_cleanup.py`, `test_stdout_pollution.py`, `test_zero_event_contract.py`, `test_blockstore_concurrency.py`, `test_streamlit_rerun_delegation.py`, `test_context_budget_guard.py`, `test_qwen3_think_budget.py`, `test_adversarial_citations.py`) + headless Streamlit health probe.

---

## 8. Quantitative Evaluation & Verification Commands

```bash
# 1. Verify golden Contract v0 binary fixtures & vectors
python fixtures/generate_fixtures.py --check

# 2. Run active architecture test suites
pytest \
  tests/test_context_budget_guard.py \
  tests/test_bin_rag_tab.py \
  tests/test_retrieval_ipc.py \
  tests/test_storage_ipc_retriever.py \
  tests/test_qwen3_think_budget.py \
  tests/test_citation_auditor.py \
  tests/test_adversarial_citations.py \
  tests/test_whole_dataset_and_vendor_rag.py -k "not test_real_dataset" -v

# 3. Run unified Confusion Matrix & N=1,000-Log Evaluation Harness
python scripts/eval_metrics_matrix.py --n-logs 1000 --live-ollama-sample 4
```

See [`EVALUATION.md`](EVALUATION.md) for formal confusion-matrix definitions, live measurements, and marketplace comparisons.

# FSS Test Data & Vendor Error Manuals Directory (`test_data_and_manuals/`)

This directory provides **11 self-contained test bundles** pairing telemetry binaries (`.bin`, `.fss.bin`, `.dat`) with genuine company error-code manuals (`.md`, `.txt`, `.json`, `.csv`). Bundles **01–10** can be ingested directly inside the **`BIN + Manual RCA`** tab of the active Streamlit dashboard (`./start.sh` -> [`app.py`](../app.py) / [`query_app.py`](../query_app.py)) with automatic schema detection and session-isolated Java `BlockStore` + `HybridRetriever` RAG. Bundle **11** preserves a raw 64 KiB CRC-32C `BlockStore` `.dat` image for byte-level block inspection (`inspect_blockstore_blocks`).

---

## Master Quick-Reference Table

| # | Bundle Directory | Telemetry File | Format | Paired Vendor Manual | Manual Format | Domain | Key Fault Scenario | Expected Behavior |
|---|---|---|---|---|---|---|---|---|
| **01** | `01_real_ardupilot_log171` | `log171.bin` | ArduPilot DataFlash (`0xA3 0x95`) | `ardupilot_corp_errors.md` | Markdown | D1 Drones (`drone_v0`) | Real flight EKF / Compass variance failsafe (`SUBSYS_16_ECODE_2`) | Auto-converts to BE `envelope.cfg`, decodes fault events, cites manual |
| **02** | `02_real_px4_baro_dropout` | `px4_real_flight.fss.bin` | Contract v0 Little-Endian | `px4_autopilot_errors.txt` | Plain Text | D1 Drones (`drone_v0`) | Real PX4 flight diagnostic degradation (`DEGRADED`, `FAULT`) & baro drift | Grounded telemetry + manual rule match (`>= 2` chunks) |
| **03** | `03_real_rcaeval_microservices` | `rcaeval_boutique_cascade.fss.bin` | Contract v0 Little-Endian | `boutique_cloud_errors.json` | JSON | D2 Microservices (`microservices_v0`) | Online Boutique `DB_POOL_STATUS` exhaustion -> `HTTP_ERROR 504` cascade | Multi-source telemetry causal chain + manual grounding |
| **04** | `04_real_can_vehicle_bigendian` | `vehicle_can_bigendian.fss.bin` | Contract v0 (Big-Endian CAN payload) | `oem_ecu_can_errors.csv` | CSV | D4 Automotive (`autonomous_vehicle_v0`) | Big-endian CAN bus `ECU_FAULT` & `ABS_STATE DISABLED` + opaque ID `0x0499` | Exact big-endian decode + explicit `UNKNOWN_EVENT_TYPE` gap for `0x0499` |
| **05** | `05_real_loghub_cluster` | `loghub_distributed_ops.fss.bin` | Contract v0 Little-Endian | `cluster_ops_errors.md` | Markdown | D2 Microservices / Distributed | HDFS DataNode packet responder termination (`1002`) & quorum drop | Multi-node anomaly isolation + manual rule grounding |
| **06** | `06_custom_drone_swarm_298_474` | `swarm_298_474_opaque.fss.bin` | Contract v0 Little-Endian | `aerodrone_inc_manual.md` | Markdown | D1 Swarm (`drone_v0`) | Source 298 `LIDAR_TIMEOUT` -> Source 474 `AVOIDANCE` / `LEFT_FORMATION` + 8B opaque trailer | Cross-source evidence + `OPAQUE_BYTES` data gap preserved |
| **07** | `07_custom_industrial_plc_line` | `plc_spindle_interlock.fss.bin` | Contract v0 Little-Endian | `siemens_line_plc_errors.txt` | Plain Text | D3 Industrial (`industrial_plc_v0`) | Spindle thermal drift -> `INTERLOCK` trip -> `CONVEYOR_STATE` stopped | Deterministic thermal fault + safety interlock chain |
| **08** | `08_custom_warehouse_agv_skew` | `agv_clock_skew_chain.fss.bin` | Contract v0 Little-Endian | `logibot_agv_errors.json` | JSON | D5 Warehouse (`warehouse_robots_v0`) | AGV-12 `BATTERY` critical halting aisle; AGV-7 `REPLAN` under skewed clock | Unsynchronized clock caveat preserved across AGVs |
| **09** | `09_custom_blackout_data_gap` | `telemetry_42s_blackout.fss.bin` | Contract v0 Little-Endian | `aerodrone_inc_manual.md` | Markdown | D1 Swarm (`drone_v0`) | 42-second unrecorded blackout across failure window | Flags telemetry gap / avoids fabricated intermediate steps |
| **10** | `10_custom_hft_fix_storm` | `hft_fix_reject_storm.fss.bin` | Contract v0 Little-Endian | `apex_fix_gateway_errors.csv` | CSV | Financial HFT (`financial_hft_v0`) | FIX gateway `FIX_CANCEL_REJECT` storm under volatility | Quantified reject burst + manual threshold rules |
| **11** | `11_custom_persisted_blockstore_dat` | `recovered_blockstore.dat` | 64 KiB CRC-32C `BlockStore` image | `aerodrone_inc_manual.md` | Markdown | Core Storage Verification | Pre-persisted 64 KiB block store image of scenario `298/474` | Inspect via `inspect_blockstore_blocks` / `fss_py.wire` |

---

## How to Run Any Bundle in the Current Dashboard (`BIN + Manual RCA`)

1. Start the dashboard (`./start.sh`) and open `http://127.0.0.1:8501`.
2. Click the **`BIN + Manual RCA`** tab.
3. Under **Telemetry (.bin) source**, select either **Upload `.bin` file** or **Use existing `.bin` file**, and choose a bundle file from `test_data_and_manuals/` (Bundles **01–10**; `.bin` files must be Contract v0 `0x5A 0xF5`, ArduPilot DataFlash `0xA3 0x95`, or native Big-Endian `envelope.cfg`).
4. Under **Company Manual (RAG)**, select **Upload Company Manual**, **Use existing manual** (picking the matching `.md`/`.txt`/`.json`/`.csv` manual), or **Telemetry-only (no manual)**.
5. Leave **Payload decoder schema** on **Auto-detect from `.bin`** (or select the schema explicitly), verify the auto-populated local ISO-8601 window ($\le 1\text{ h}$), and click **Run Full RCA & FSS** (or ask a custom question).
6. Expand **Retrieved Knowledge Documents**, **Evidence Provenance JSON**, and **Download JSON** buttons to verify every Java IPC retrieval call (`max_calls = 3`), decoded event, and manual chunk citation.

> **Note:** In Bundle **11** (`recovered_blockstore.dat`), telemetry is stored as raw 64 KiB Contract v0 `BlockStore` `.dat` blocks (`inspect_blockstore_blocks` in `bridge/auto_unseen_simulator.py`), whereas Bundles **01–10** are converted automatically by `bridge/bin_rag_session.py` into an isolated session Java `BlockStore` via `Ingestion.FileIngestor` and queried through `Retrieval.RetrievalMain`.

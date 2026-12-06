# Real-World & Industry Significance of FSS

This directory documents the real-world operational incidents, aerospace/edge telemetry failures, and regulatory compliance drivers behind the **Failure Synthesis System (FSS)**.

- **Full Detailed Survey**: [`IRL_SIGNIFICANCE.md`](IRL_SIGNIFICANCE.md)

## Executive Takeaways

1. **The Root Cause Rarely Lives Where the Symptom Surfaces**:
   - **AWS `us-east-1` DynamoDB (Oct 2025)**: DNS automation race condition left `dynamodb.us-east-1.amazonaws.com` empty, manifesting as EC2, NLB, Lambda, ECS, EKS, and IAM outages ([AWS Postmortem](https://aws.amazon.com/message/101925/)).
   - **Cloudflare Global Outage (Nov 2025)**: A ClickHouse database permission change doubled Bot Management feature sizes past the proxy's 200-feature limit, triggering HTTP `5xx` errors misidentified initially as a DDoS ([Cloudflare Blog](https://blog.cloudflare.com/18-november-2025-outage/)).
   - **NPCI UPI Disruption (Apr 2025)**: Partner bank retry floods on status-check APIs manifested as central payment switch failures.
   - **FSS Design Response**: Mandatory cross-source retrieval (`source="all"`) within bounded time windows (`<= 1 h`) via `Retrieval.RetrievalMain`.

2. **Telemetry Dies With the Failing System Unless Decoupled & Persisted Locally**:
   - **Roblox 73-Hour Outage (Oct 2021)**: Internal telemetry depended on Consul, starving engineers of diagnostic signals while Consul was down ([Roblox Postmortem](https://about.roblox.com/newsroom/2022/01/roblox-return-to-service-10-28-10-31-2021)).
   - **AWS S3 (Feb 2017) & Kinesis (Nov 2020) & GCP Service Control (Jun 2025)**: Admin consoles/CloudWatch/Cloud Logging shared fate with failing subsystems (`INSUFFICIENT_DATA` metric gaps, blocked alerts).
   - **Alaska Airlines 1282 (Jan 2024) & Air India AI171 (Jun 2025)**: Overwritten 2-hour CVRs led to the **FAA 25-Hour CVR Rule (Feb 2026)**, while Air India AI171 proved the survival necessity of independent, power-isolated flight recorders (Forward EAFR with RIPS vs thermally damaged Aft EAFR).
   - **FSS Design Response**: Independent Java `BlockStore` (`DSYNC` positional channel + `CRC32` segment records) + Stage-0 `sufficiency_gate.py` explicitly flagging missing/blackout gaps instead of guessing.

3. **Binary Format Bounds & Clock Skew Must Never Be Handed to Unconstrained Text Models**:
   - **CrowdStrike Channel File 291 (Jul 2024)**: A 21-vs-20 field mismatch caused out-of-bounds memory reads crashing ~8.5M hosts globally.
   - **Ariane 5 Flight 501 (1996)**: Diagnostic bit-patterns were misinterpreted as flight attitude telemetry.
   - **Cloudflare Leap-Second Panic (Jan 2017)**: Wall-clock step backwards produced negative durations triggering a service crash.
   - **FSS Design Response**: Strict bounds-checked YAML binary decoders (`schemas/*.yaml`, `fss_py/decoder.py`), isolated opaque bytes (`PARTIALLY_DECODED`, `UNKNOWN_EVENT_TYPE`, `MALFORMED_PAYLOAD`), `uint64` nanosecond preservation, `clock_skew_compensator.py`, and 4-tier `CitationAuditor`.

4. **Regulatory Mandates Converge on Retainable, Clock-Grounded, Auditable Incident Records**:
   - **India**: **CERT-In Directions (2022)** (180-day ICT log retention, NIC/NPL clock sync, 6-hour incident reporting), **DPDP Rules (2025)**, **SEBI CSCRF (2024)**, **Bureau Veritas UAS Certification Guidelines**.
   - **Global**: **US OMB M-21-31** (tamper-evident logs, stoppage detection), **FAA 25-hr CVR Rule (Feb 2026)**, **EU AI Act** (Art. 12/19/26/73), **EU NIS2**.

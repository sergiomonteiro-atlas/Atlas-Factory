# Qwen4-35B-A3B — Intensive Workload Test Plan

**Document ID:** AF-QWEN4-LOAD-001  
**Date:** 2026-12-06  
**Status:** Planned — no model artefact downloaded, no benchmark executed  
**Owner:** Atlas Factory  
**Infrastructure source of truth:** [AtlasInfra](https://github.com/AtlasHub-Si/Atlas-Infra)

## 1. Objective

Determine whether Qwen4-35B-A3B, in a pinned and reproducible quantized configuration, can support Atlas engineering and Factory workloads under sustained, production-like demand.

This is an isolated validation programme. It does not authorize customer traffic, public exposure, provider abuse, or a production deployment.

The test must answer:
- Does the model produce sufficiently correct and useful results for Atlas tasks?
- What are cold-start, time-to-first-token and generation throughput?
- What is the real memory footprint at each context length?
- How does latency and quality change with concurrency?
- Can the runtime remain stable under sustained load?
- What are the recovery characteristics after timeout, process failure or host restart?
- What is the cost per successful task compared with approved free API routes?

## 2. Model under test

| Field | Initial value |
|---|---|
| Official model | Qwen/Qwen4-35B-A3B |
| Official repository | https://github.com/QwenLM/Qwen4 |
| Licence | Apache-2.0 per official model card; verify exact snapshot and all runtime components |
| Main parameters | 35B |
| Active parameters | Approximately 3.8B |
| Input capability | Text, image and video as documented by exact release |
| Output capability | Text |
| Candidate format | GGUF Q4_K_M |
| Approximate artefact size | 36 GB; verify exact file before transfer |
| Candidate local runtime | llama.cpp / compatible GGUF runtime, subject to official architecture support |
| Test profile | CPU-only 8 vCPU / 32 GiB host, pending AtlasInfra confirmation |

Pin the exact model repository revision, filename, quantization, tokenizer, runtime commit/release, launch parameters and SHA-256 checksum. Never use a mutable latest tag as the only reproducibility reference.

## 3. Infrastructure constraints and preflight

The AtlasBot-AWS inventory in AtlasInfra confirms the completed resize to m7i.2xlarge (8 vCPU / 32 GiB) on 2026-12-06. Post-restart SSM evidence confirms 8 guest vCPU and approximately 30 GiB visible memory. The instance is CPU-only.

### Storage gate

The post-resize host audit recorded approximately 58 GiB free on the existing 100 GB encrypted gp3 root filesystem (96 GiB usable). A separate 150 GB encrypted gp3 EBS data volume has now been created and mounted at /srv/atlas-ai. Its ext4 filesystem provides approximately 147 GiB usable and 140 GiB free. The original root volume remains unchanged. Exact volume ID, UUID, mount and validation evidence are recorded in [AtlasInfra](https://github.com/AtlasHub-Si/Atlas-Infra/blob/main/docs/operations/atlasbot-aws-lab.md).

**Storage gate: PASS for model staging capacity.** The new data volume provides a dedicated location for model artefacts, runtime assets, cache and benchmark outputs. This does not mean Qwen4 is downloaded or ready to load. Before transfer, the team must still define a snapshot/backup and retention policy for the new volume, create service-specific directories and permissions, confirm exact runtime compatibility, pin the model artefact and checksum, and verify memory/CPU headroom. Do not use the root filesystem for the model artefact.

### Memory gate

The published Q4_K_M resident-memory estimate is approximately 21.9 GB, not a complete host sizing guarantee. Actual peak includes runtime allocations, KV cache, context, OS, Docker, LiteLLM, AtlasBot-Core, Caddy and any worker processes.

Required preflight:
- [x] EC2 target type and guest CPU/RAM verified in AtlasInfra — m7i.2xlarge, 8 vCPU, approximately 30 GiB guest-visible memory.
- [x] Root/data volume capacity and free space verified — 100 GB encrypted gp3 root (~58 GiB free) plus dedicated 150 GB encrypted gp3 data volume at /srv/atlas-ai (~140 GiB free).
- [ ] At least 20% disk headroom remains after model artefact and runtime are staged.
- [ ] Memory baseline recorded with protected services running.
- [ ] Runtime compatibility confirmed against exact Qwen4 architecture.
- [ ] No heavy FFmpeg render or second large model runs concurrently.
- [ ] Snapshot/backup and rollback documented for the new data volume; no dedicated snapshot policy is active yet.
- [ ] Test budget, duration and automatic stop thresholds approved.

If memory headroom is insufficient, stop and change the test topology; do not force the model to load by disabling host safeguards.

## 4. Test phases

### Phase 0 — Artefact and environment validation

1. Verify official model card, repository owner, licence and usage notices.
2. Pin the model revision and exact GGUF file.
3. Verify file size and SHA-256 after download.
4. Pin the inference runtime version and build options.
5. Record host type, OS/kernel, Docker version, CPU flags, memory and storage.
6. Capture a redacted configuration manifest.

**Exit:** artefact provenance and runtime compatibility are documented; disk and memory gates pass.

### Phase 1 — Functional baseline

Run one request at a time with deterministic fixtures:
- Portuguese (PT-BR) and English instruction following;
- structured JSON extraction and schema adherence;
- repository/issue analysis and implementation plan;
- long technical document synthesis with source-grounding;
- code generation and test reasoning in a disposable repository;
- image understanding with authorized synthetic/public samples;
- video understanding with short, authorized clips and supported input path.

Record failures, hallucinations, unsupported modalities and any tool-call limitations. A model's advertised multimodal input does not prove the chosen runtime implements the full modality path.

**Exit:** functional suite completes and human quality rubric is scored.

### Phase 2 — Context scaling

Test fixed prompt fixtures at context targets:
- 4K
- 8K
- 16K
- 32K only if memory and runtime permit

Do not attempt the advertised 1M context on this 32 GiB CPU host as part of the initial plan. Measure actual tokenization, prompt processing time, peak RSS, KV-cache growth, output quality and latency.

**Exit:** maximum safe context for the target host is documented with memory headroom.

### Phase 3 — Controlled concurrency

Start with concurrency 1. Only increase after single-request memory and latency are stable.

| Step | Concurrent requests | Gate |
|---|---:|---|
| C1 | 1 | Mandatory baseline |
| C2 | 2 | Only if measured memory leaves safe reserve |
| C3 | 3 | Conditional; stop if swapping or latency instability appears |
| C4 | 4+ | Not in initial 32 GiB CPU profile; requires a new capacity decision |

For each step measure queue wait, TTFT, output tokens/sec, p50/p95 latency, error rate, peak RSS, swap, CPU saturation and task quality. Do not use a concurrency target as a pass criterion if the host cannot sustain it safely.

**Exit:** maximum safe concurrency and the limiting resource are established.

### Phase 4 — Sustained load / soak

Run a bounded workload mix for 30 minutes, then 2 hours only if the shorter run passes. A longer 8-hour soak is a separate approval gate.

Monitor:
- process RSS and host available memory;
- CPU utilization, load average and throttling;
- disk usage and I/O wait;
- queue depth and oldest job age;
- request success/error/timeout rates;
- latency and tokens/sec drift;
- runtime crashes, restarts and memory leaks.

Automatic stop conditions:
- available memory below the agreed reserve;
- sustained swap growth or OOM events;
- disk watermark reached;
- repeated inference failures/timeouts;
- service health degradation in AtlasBot-Core, LiteLLM or Caddy;
- budget/time ceiling reached.

**Exit:** no unhandled crash, resource exhaustion or protected-service degradation during the approved run.

### Phase 5 — Recovery and lifecycle

Test:
- graceful runtime stop and restart;
- model unload/reload;
- runtime process termination;
- host restart in a maintenance window;
- incomplete request handling;
- queue retry and idempotency if invoked through Factory;
- checksum verification after storage restore.

No job may be marked successful if its output manifest or artefact checksum is missing.

**Exit:** documented recovery procedure and successful repeatable recovery evidence.

### Phase 6 — Comparative evaluation

Use the same fixtures to compare local Qwen4 with approved API routes, where provider terms and privacy review permit. Free API candidates are rate-limited research routes, not load-test targets. Do not stress-test public free endpoints or attempt to bypass quotas.

Compare:
- quality score and human correction time;
- TTFT and end-to-end latency;
- throughput and concurrency;
- successful task cost;
- privacy/data handling and region;
- availability, rate limits and model identity;
- integration complexity and operational burden.

Amazon Bedrock is currently paused with zero request flow per AtlasInfra. It is not an active dependency for this comparison unless separately reactivated and approved.

## 5. Workload suite

| Workload ID | Workload | Expected output |
|---|---|---|
| QW-001 | Atlas Engineering Intelligence repository analysis | Evidence-backed technical assessment |
| QW-002 | Issue-to-implementation plan | Ordered plan, risks and acceptance tests |
| QW-003 | Code review in disposable repository | Findings with severity and file/line evidence |
| QW-004 | Structured extraction | Valid JSON matching supplied schema |
| QW-005 | Long technical documentation synthesis | Source-linked synthesis with uncertainty |
| QW-006 | PT-BR content analysis | Accurate Portuguese summary and task decomposition |
| QW-007 | Image comprehension | Grounded visual description and question answers |
| QW-008 | Video comprehension | Timestamped events/summary where runtime supports video |
| QW-009 | Factory job manifest generation | Schema-valid job manifest |
| QW-010 | Multi-step reasoning with tool contract | Correct bounded tool plan; no unauthorized action |

Each fixture must have a stable ID, input checksum, expected outcome/rubric, model revision, runtime revision and result record. Use synthetic, public or explicitly authorized content.

## 6. Metrics and report schema

Capture at minimum:

| Metric | Definition |
|---|---|
| TTFT | Time from request acceptance to first generated token |
| Prompt processing rate | Input tokens processed per second |
| Generation rate | Output tokens per second |
| End-to-end latency | Request start to completed response |
| p50 / p95 | Latency percentiles for completed requests |
| Success rate | Completed valid tasks / total accepted tasks |
| Quality score | Human rubric score by task category |
| Peak RSS | Maximum resident memory for model process |
| Host memory reserve | Minimum available host memory during run |
| CPU utilization | Average and peak CPU use |
| Swap / OOM | Swap growth and out-of-memory events |
| Disk peak | Maximum model, cache, log and temporary disk use |
| Queue wait | Time from queued to worker start |
| Recovery time | Time to restore readiness after failure |
| Cost per successful task | Infrastructure/API cost divided by successful tasks |

Every benchmark report must include timestamp, host, OS, model revision, quantization, runtime version, context, concurrency, sampling settings, fixture IDs, raw measurements, known limitations and reviewer.

## 7. Quality rubric

Score each task from 0 to 5:
- correctness;
- completeness;
- source-grounding;
- instruction adherence;
- structured-output validity;
- PT-BR language quality where relevant;
- tool-call correctness and safety;
- human correction effort.

Do not average away critical failures. A wrong answer involving permissions, secrets, destructive actions or invented evidence is a blocking failure regardless of average score.

## 8. Go / rework / no-go

**GO to a controlled internal pilot only if:**
- quality meets the task-specific threshold approved before the final run;
- memory and disk reserve remain safe;
- concurrency and sustained throughput are measured and repeatable;
- no protected AtlasBot service is degraded;
- recovery and rollback pass;
- licence and artefact provenance are complete;
- cost per successful task is understood.

**REWORK** if quality is promising but context, runtime, resource limits or recovery need adjustment.

**NO-GO** if the host cannot sustain safe inference, model quality is insufficient, runtime support is incomplete, licence/provenance is unclear or operating cost exceeds the approved envelope.

A GO decision from this test plan does not authorize customer traffic or external production deployment. It authorizes a separate deployment-readiness review.

## 9. Evidence and result locations

Proposed result structure:

benchmarks/qwen4-35b-a3b/YYYY-MM-DD/<run-id>/
- environment.json (no secrets);
- model-manifest.json;
- runtime-manifest.json;
- fixtures.jsonl (no sensitive source payloads);
- metrics.csv;
- quality-review.md;
- failures.md;
- summary.md;
- checksums.txt.

Do not commit model weights, private data, raw prompts containing confidential material, API keys or unredacted logs.

## 10. Related records

- [AtlasInfra current infrastructure inventory](https://github.com/AtlasHub-Si/Atlas-Infra/blob/main/docs/operations/atlasbot-aws-lab.md)
- [AtlasInfra AI Gateway state](https://github.com/AtlasHub-Si/Atlas-Infra/blob/main/docs/ai-gateway/README.md)
- [Qwen4 official model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Qwen4 official source](https://github.com/QwenLM/Qwen4)
- [Atlas Factory model portfolio update](10-MODEL-PORTFOLIO-UPDATE-2026-12-05.md)

---

**Atlas Factory · Qwen4 Intensive Workload Validation · AF-QWEN4-LOAD-001**

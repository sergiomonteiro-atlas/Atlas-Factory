# ATLAS FACTORY

**Qwen Model Validation & Intensive Workload Lab**

> One model portfolio. Reproducible workloads. Measured throughput. Controlled production-readiness gates.

- **Canonical platform Discovery:** [AI-000047 — Atlas Factory](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/47)
- **Technical assessment:** [AEI-RS-000004](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/issues/8)
- **Current focus:** Qwen4-35B-A3B evaluation and production-like intensive workload testing
- **Status:** DESIGN / TEST PLAN — not yet benchmarked or deployed

## What this repository owns now

Atlas-Factory is the dedicated engineering workstream for testing Qwen and selected open-weight models under repeatable, production-like workloads. It owns:

- exact model/revision/quantization records and licence evidence;
- inference runtime selection and reproducible deployment manifests;
- functional, quality, latency, throughput and concurrency benchmarks;
- stress, soak, recovery and failure-injection test plans;
- workload datasets/fixtures and evaluation rubrics;
- cost, resource and capacity analysis;
- production-readiness reports and go/no-go decisions;
- the relationship between model inference and Factory production pipelines.

The immediate priority is **Qwen4-35B-A3B**. The aim is not to declare it the Atlas default model, but to establish whether it can sustain demanding engineering, reasoning, document and multimodal workloads at an acceptable quality/cost/latency envelope.

## Repository boundary — important

| Repository / domain | Owns |
|---|---|
| [AtlasInfra](https://github.com/AtlasHub-Si/Atlas-Infra) | Actual infrastructure inventory, EC2/EBS/network, Docker host, LiteLLM gateway, provider state, credentials standards, observability and operational changes |
| **Atlas-Factory (this repository)** | Qwen/local model test programme, model/runtime benchmarks, stress harnesses, production-like workloads and evidence |
| [AtlasBot-Core](https://github.com/AtlasHub-Si/AtlasBot-Core) | Product/agent API and application behaviour |
| [AtlasCortex](https://github.com/AtlasHub-Si/Atlas-Cortex) | Knowledge and memory architecture |
| [Atlas-Intelligence](https://github.com/AtlasHub-Si/Atlas-Intelligence) | Canonical initiative and portfolio records |
| [Atlas Engineering Intelligence](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence) | Technology research and upstream assessments |

**Atlas-Factory does not own the AWS infrastructure source of truth.** Do not copy live infrastructure inventories into this repository. Link to AtlasInfra and record only the compute profile needed for a benchmark.

## Primary test target — Qwen4-35B-A3B

- Official model: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- Official source: [QwenLM/Qwen4](https://github.com/QwenLM/Qwen4)
- Model licence: Apache-2.0 according to the model card; retain notices and review all bundled/runtime components separately.
- Architecture: 35B main parameters, approximately 3.8B active; multimodal input capabilities as declared by the exact official revision.
- Candidate quantization: Q4_K_M GGUF; approximate file size 36 GB. Exact artifact and checksum must be pinned before download.
- Verified host profile (2026-12-06): EC2 m7i.2xlarge, 8 vCPU / 32 GiB, CPU-only, in eu-north-1. The resize is recorded in AtlasInfra.
- **Important capacity warning:** 32 GiB is a constrained test host, not a promise of safe high-concurrency serving. The quantized weights alone consume substantial memory; KV cache, runtime, OS, gateway and workers need headroom. A dedicated 150 GB encrypted gp3 EBS data volume is now mounted at /srv/atlas-ai, with approximately 140 GiB free. The original 100 GB encrypted gp3 root volume remains unchanged, with approximately 58 GiB free. Storage capacity is ready for staging; backup policy, runtime compatibility, model provenance and memory/CPU preflight remain open gates.

The test programme must compare:
1. functional correctness and quality;
2. time-to-first-token and generation throughput;
3. concurrency and queueing behaviour;
4. peak RAM, CPU saturation and disk I/O;
5. long-context degradation and KV-cache growth;
6. sustained load, soak stability and recovery;
7. model unload/reload and runtime failure behaviour;
8. cost per successful task and operator intervention.

No benchmark, stress result or production capacity claim is valid until it includes reproducible fixtures, exact revisions, environment metadata and raw measurements.

## Production-like test policy

"Production-intensive" means **production-like workload simulation in an isolated test environment**, not sending live customer traffic or claiming a production deployment.

- Use synthetic, public or explicitly authorized data.
- Start with one request and a single model process.
- Increase concurrency only after memory/latency baselines and guardrails are proven.
- Do not combine heavy FFmpeg rendering and Qwen inference until contention is measured.
- Do not expose the model runtime directly to the public internet.
- Keep secrets and customer data out of test fixtures and logs.
- Use explicit test budgets, stop conditions and rollback.
- Do not use unreviewed free API providers for confidential workloads.

## First execution sequence

1. Confirm the AtlasBot-AWS migration and current host capacity in AtlasInfra.
2. Confirm the dedicated /srv/atlas-ai volume, backup/retention policy and free-space watermark before downloading Q4 weights.
3. Select and pin the Qwen4 runtime/quantization artefact.
4. Run correctness and single-request baselines.
5. Measure context scaling and memory pressure.
6. Run controlled concurrency ramps with automatic stop thresholds.
7. Run sustained soak and restart/recovery tests.
8. Compare CPU local inference with approved API alternatives using the same fixtures.
9. Produce a benchmark report and explicit GO / REWORK / NO-GO decision.
10. Only then evaluate deployment behind the Atlas Intelligence Gateway or as a Factory worker.

## Documentation map

| Document | Purpose |
|---|---|
| [Qwen4 intensive workload test plan](docs/11-QWEN4-INTENSIVE-WORKLOAD-TEST-PLAN.md) | Primary execution plan, workload matrix, metrics and acceptance gates |
| [01 Strategy and scope](docs/01-STRATEGY-AND-SCOPE.md) | Shared Factory mission and boundaries |
| [02 Reference architecture](docs/02-REFERENCE-ARCHITECTURE.md) | Control plane, jobs, workers and queue |
| [03 Infrastructure and deployment](docs/03-INFRASTRUCTURE-AND-DEPLOYMENT.md) | Compute options and deployment constraints; AtlasInfra remains source of truth for actual state |
| [04 Models and licenses](docs/04-MODEL-AND-LICENSE-REGISTRY.md) | Model portfolio and licence review |
| [10 Model portfolio update](docs/10-MODEL-PORTFOLIO-UPDATE-2026-12-05.md) | Model comparison and candidate roles |
| [07 Hermes / OMH integration](docs/07-HERMES-OMH-INTEGRATION.md) | Orchestration boundary |
| [Research index](research/README.md) | Upstream projects and evidence |
| [Job manifest schema](schemas/job-manifest.schema.json) | Factory job contract |

## Current-state declaration — 2026-12-06

- Qwen4-35B-A3B is the primary model under evaluation, not yet a validated Atlas production model.
- No Qwen4 weights have been downloaded to AtlasBot-AWS as part of this test programme. The dedicated model-data volume is mounted and storage capacity is ready, but backup/retention, runtime compatibility and resource gates remain open.
- No local Qwen benchmark, throughput test or stress test has been completed.
- AtlasBot-AWS has been resized and verified in AtlasInfra as m7i.2xlarge (8 vCPU / 32 GiB). The original 100 GB encrypted gp3 root volume was preserved; a separate 150 GB encrypted gp3 data volume is mounted at /srv/atlas-ai.
- AtlasInfra reports Amazon Bedrock as paused with zero current request flow. Any Bedrock-based model idea in historical research is not an active route or current benchmark dependency.
- Current inference consumption is reported as free API access; exact routes require a live, redacted audit in AtlasInfra.
- The free API research repositories are discovery inputs only; they are not approved for sensitive or production workloads.
- No production deployment, customer traffic or autonomous publishing is active.

## Related projects and records

- Platform Discovery: [AI-000047](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/47)
- Technical assessment: [AEI-RS-000004](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/issues/8)
- Infrastructure current state: [AtlasInfra](https://github.com/AtlasHub-Si/Atlas-Infra)
- Model evidence: [Atlas Engineering Intelligence](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence)

## Repository licensing

No root LICENSE file has been added. Public visibility does not grant third parties permission to reuse Atlas-authored material. Decide the repository-level licence before accepting external contributions or publishing reusable code. Upstream model and project licences do not automatically apply to Atlas-authored material.

# Atlas Factory Research and Viability Index

This folder is the evidence-backed register for upstream projects, models, infrastructure, market hypotheses and production-line assessments.

## Rules

- Every candidate has a stable ID, exact source, intake date, analysis date, analyst, version/revision, license, status and report.
- Distinguish fact, inference, hypothesis and unknown.
- Do not mark a project adopted or validated because its README exists.
- Record whether code was inspected, installed, run, benchmarked or security-reviewed.
- Do not duplicate canonical Atlas initiative records; link to Atlas-Intelligence.
- Technical tool assessment IDs are owned by AEI; Atlas Factory stores architecture decision and summary.

## Current technical case

- [AEI-RS-000004 — Atlas Factory technical assessment](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/issues/8)
- [AI-000047 — Atlas Factory platform Discovery](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/47)

## Sub-indexes

- [Open-source engines and tools](open-source/README.md)
- [Models and inference runtimes](models/README.md)

## Candidate register

| ID | Candidate | Type | Initial decision | Status |
|---|---|---|---|---|
| AEI-OS-000043 | OpenShorts | Clipping platform | Evaluate first; check Remotion and core/cloud boundaries | Desk review |
| AEI-OS-000044 | PaunClip | Local-first clipping app/CLI | Compare as alternative; active development | Desk review |
| AEI-OS-000045 | PySceneDetect | Scene detection component | Useful deterministic building block | Desk review |
| AEI-OS-000046 | gpt-oss-20b | Reasoning LLM | First local batch reasoning candidate | Model desk review |
| AEI-OS-000047 | Qwen3.8-27B | Reasoning/vision LLM | Second benchmark; GPU preferred | Model desk review |
| AEI-OS-000048 | FLUX.2 Klein 4B | Image generator | GPU experiment, separate from LLM | Model desk review |
| AEI-OS-000049 | Wan2.2-TI2V-5B | Video generator | Experimental 24 GB GPU minimum | Model desk review |

No installation, performance test or security test has been performed as part of this desk review.


## 2026-12-05 — expanded model portfolio

The full comparison and revised role selection are in [Model Portfolio Update](../docs/10-MODEL-PORTFOLIO-UPDATE-2026-12-05.md). The four additional assessments are:
| ID | Model | Role | License | Status |
|---|---|---|---|---|
| AEI-OS-000050 | Liquid LFM2.5-24B-A2B | Efficient local reasoning and tool use | LFM Open License v1.0; US$10M annual revenue condition | Desk review |
| AEI-OS-000051 | Liquid LFM3-Omni-2B | Edge audio/image/video understanding and speech | LFM Open License v1.0; US$10M annual revenue condition | Desk review |
| AEI-OS-000052 | Qwen4-35B-A3B | Local multimodal reasoning and image/video understanding | Apache-2.0 | Desk review |
| AEI-OS-000053 | Amazon Ergo-1.0 | Frontier agentic coding and engineering | Amazon Ergo Open-Weights License; US$20M MaaS agreement trigger | Desk review |


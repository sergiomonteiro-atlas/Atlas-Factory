# ATLAS FACTORY

**Shared asynchronous production and execution platform for the Atlas ecosystem**

> One Factory. Multiple production lines. Governed execution. Measurable outputs.

- **Canonical platform Discovery:** [AI-000047 — Atlas Factory](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/47)
- **Technical assessment:** [AEI-RS-000004](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/issues/8)
- **Analyst / documentation baseline:** GPT.NeX · 2026-12-05
- **Status:** DISCOVERY / DESIGN BASELINE — not deployed

## What Atlas Factory is

Atlas Factory is a reusable internal platform for asynchronous production. It accepts authorized work, validates and queues jobs, dispatches specialized workers, records artifacts and costs, applies quality gates, and returns results to authorized Atlas products and teams.

It is **not** a new media venture, a single video editor, a large autonomous agent, or a requirement to run a large LLM at all times.

The Factory supports existing initiatives; it does not replace their canonical records or product repositories.

## First implementation direction

**Pilot 001 — Atlas Global Clip Engine**

Start with authorized long-form video, transcript/highlight analysis, candidate selection, FFmpeg rendering, QA and a review package. Preserve existing Atlas Media Studio engines and the mandatory human approval before any external publication.

Initial upstream candidates:
1. [OpenShorts](https://github.com/mutonby/openshorts) — first end-to-end clipping platform to evaluate; MIT core, but review its separate cloud folder and Remotion renderer licensing.
2. [PaunClip](https://github.com/paundrapf/PaunClip) — local-first CLI/campaign alternative; MIT, currently active development.
3. [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) — deterministic scene detection component; BSD-3-Clause.
4. Existing [Atlas Media Studio](https://github.com/AtlasHub-Si/atlas-media-studio) — current editorial engines, assets, channels and approvals remain authoritative.

No candidate is approved for installation or production merely by appearing here.

## Strategic production lines

| Line | Purpose | Initial relationship |
|---|---|---|
| Global Clip Engine | Transform owned/licensed long-form content into reviewed clips | Pilot 001 |
| Original Studio | Original serial stories, short dramas and editorial IP | Future pilot |
| Dev Factory | Repository analysis, tests, documentation and controlled PRs | Future capability |
| Industrial Knowledge Studio | Validated SOPs/manuals to training and operational content | B2B opportunity |
| Commerce Engine | Authorized product intelligence and affiliate content | Separate commercial validation |
| Learning Content Line | Curriculum-reviewed assets for Atlas Tutor | Supports AI-000044 |
| Intelligence / Model Lab | Local inference, model evaluation, adapters and batch tasks | Supports AI-000042 |
| Prospecting Intelligence | Public-source market signals and human-approved B2B research | Separate discovery |

## Documentation map

| Document | Purpose |
|---|---|
| [01 Strategy and scope](docs/01-STRATEGY-AND-SCOPE.md) | Mission, boundaries, consumers and production lines |
| [02 Reference architecture](docs/02-REFERENCE-ARCHITECTURE.md) | Planes, queue, workers, Hermes and contracts |
| [03 Infrastructure and deployment](docs/03-INFRASTRUCTURE-AND-DEPLOYMENT.md) | CPU/GPU options, AWS sizing, pilot deployment |
| [04 Models and licenses](docs/04-MODEL-AND-LICENSE-REGISTRY.md) | Reasoning, image and video models |
| [05 Production-line viability](docs/05-PRODUCTION-LINES-AND-VIABILITY.md) | Concrete opportunities and validation hypotheses |
| [06 Pilot 001](docs/06-PILOT-001-GLOBAL-CLIP-ENGINE.md) | First testable pipeline and acceptance criteria |
| [07 Hermes / OMH integration](docs/07-HERMES-OMH-INTEGRATION.md) | Supervisor, MCP/API and worker boundaries |
| [08 Security, rights and quality](docs/08-SECURITY-RIGHTS-AND-QUALITY.md) | Human gates, media rights, privacy and isolation |
| [09 Economics and metrics](docs/09-OPERATING-ECONOMICS-AND-METRICS.md) | Cost model, unit economics and dashboard metrics |
| [10 Model portfolio update](docs/10-MODEL-PORTFOLIO-UPDATE-2026-12-05.md) | Current Liquid AI, Qwen4, Amazon Ergo and gpt-oss comparison |
| [Research index](research/README.md) | Open-source, models and market research |
| [Job manifest schema](schemas/job-manifest.schema.json) | First canonical job contract |
| [Decision ADR-0001](DECISIONS/ADR-0001-FACTORY-AS-SHARED-PRODUCTION-PLATFORM.md) | Architecture decision record |

## Repository and ownership boundaries

- **Atlas-Factory** owns shared platform architecture, technical decisions, model/tool research, common job contracts and production-line viability.
- **Atlas-Intelligence** owns canonical initiatives, Discoveries, venture status and relationships. Atlas Factory is recorded as [AI-000047](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/47).
- **Atlas Engineering Intelligence** owns technology/repository assessments and capability evidence. The Factory assessment is [AEI-RS-000004](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/issues/8).
- **Atlas Media Studio** owns current editorial engines, channel configuration, asset registry and publication operation. Factory integration is documented separately in that repository.
- **Atlas Tutor** retains its product/pedagogical Discovery at [AI-000044](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/44). Factory may generate reviewed learning assets; it is not the Tutor runtime.
- **Atlas Cortex / GBrain** remains the existing memory and knowledge architecture. Factory must not create a duplicate memory system.

## Model portfolio update

The first gpt-oss-20b suggestion is now a benchmark baseline, not a preselected winner. Current candidates and selection roles are documented in [Model Portfolio Update — 2026-12-05](docs/10-MODEL-PORTFOLIO-UPDATE-2026-12-05.md).

## Current-state declaration (2026-12-05)

The GitHub documentation and Discovery records are being established. At this baseline:

- No new EC2 instance has been provisioned for Atlas Factory.
- No model has been downloaded by this initiative.
- No candidate upstream project has been installed or functionally tested.
- AWS account state and region were inspected read-only on 2026-12-05. m7i.2xlarge and g6.2xlarge are supported in eu-north-1; standard On-Demand quota is 16 vCPU with 4 currently in use; G/VT On-Demand quota is 0 vCPU; G6 is blocked until quota approval. Current Pricing API rates are recorded in the deployment document. Promotional credit balance remains unverified.
- No autonomous publishing or external customer workflow is active.
- No benchmark or throughput result is claimed.

All technical figures are planning estimates until measured in the chosen environment.

## First decision path

1. Inspect existing Atlas/GWD compute, storage, queue and Factory-related assets.
2. Build a local isolated OpenShorts proof-of-concept with authorized sample videos.
3. Verify licensing, especially Remotion usage eligibility.
4. Run the same benchmark fixtures through OpenShorts and one alternative.
5. Approve the CPU pilot only after a bounded budget, quality rubric and rollback plan.
6. Add local LLM inference and GPU generation only where measured value justifies them.

**No production deployment or spending is authorized by this README.**


## Canonical project links

- Platform Discovery: [AI-000047](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/47)
- Technical assessment: [AEI-RS-000004](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/issues/8)
- Existing media implementation: [Atlas Media Studio](https://github.com/AtlasHub-Si/atlas-media-studio) · [Factory integration note](https://github.com/AtlasHub-Si/atlas-media-studio/blob/main/00_Playbook_e_Aprendizados/05_ATLAS_FACTORY_INTEGRATION.md)
- Tutor product: [Atlas-Tutor](https://github.com/AtlasHub-Si/Atlas-Tutor) · [Factory asset-generation contract](https://github.com/AtlasHub-Si/Atlas-Tutor/blob/main/docs/FACTORY-ASSET-GENERATION.md)
- Atlas AI / memory architecture: [Atlas Cortex](https://github.com/AtlasHub-Si/Atlas-Cortex)
- Engineering research and numbered project register: [Atlas Engineering Intelligence](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence)

## Repository licensing

No root `LICENSE` file has been added. The repository is public, but public visibility alone does not grant third parties permission to reuse the documentation or future code. Decide the repository-level license before accepting external contributions or publishing reusable code. Upstream project/model licenses do not automatically apply to Atlas-authored material.

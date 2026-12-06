# Model Portfolio Update — 2026-12-05

**Purpose:** revise the first model shortlist after the 2026-12-04 Qwen4 and 2026-12-01 Amazon Ergo releases, and the Liquid AI LFM2.5/LFM3 family.

> **Operational correction — 2026-12-06:** Amazon Bedrock is currently **PAUSED with zero request flow** according to the AtlasInfra current-state record. The Amazon Ergo / Bedrock section below is retained as model research only. It is not an active provider route, live benchmark dependency, or approved spend path. Do not send requests to Bedrock unless it is separately reactivated and approved.

## Decision summary

The initial gpt-oss-20b recommendation was too narrow. Keep it as a baseline candidate, but do not preselect it as the Factory's default. Atlas should evaluate a portfolio of complementary models rather than look for one model that does everything.

| Model | Main role | License | Local footprint | Recommended route | Atlas priority |
|---|---|---|---|---|---|
| Liquid LFM2.5-24B-A2B | Reasoning + agentic tool use | LFM Open License v1.0; $10M commercial revenue threshold | Q4_K_M ~14.5 GB | m7i.2xlarge CPU test, one request | P0 local reasoning benchmark |
| Qwen4-35B-A3B | Reasoning/coding + image/video understanding | Apache-2.0 | Q4_K_M ~36 GB file; published resident RAM estimate ~21.9 GB | m7i.2xlarge controlled CPU test, small context; GPU later | P0 multimodal local benchmark |
| Liquid LFM3-Omni-2B | Text/image/video/audio understanding and speech response | LFM Open License v1.0; $10M threshold | Hugging Face snapshot ~4.5 GB | CPU/edge proof of concept | P1 perception/voice specialist |
| Amazon Ergo-1.0 | Frontier coding and long-running agentic work | Amazon Ergo Open-Weights License; $20M MaaS written-agreement trigger | MXFP4 626 GB; MXFP8 1.17 TB; BF16 2.22 TB | Bedrock route paused; research only | Deferred |
| gpt-oss-20b | Reasoning baseline / open-weight alternative | Apache-2.0 + published usage policy | Ollama package ~14 GB | Keep as baseline | P1 comparison |

Model records:
- [AEI-OS-000046 gpt-oss-20b](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/blob/main/research/open-source/AEI-OS-000046/README.md)
- [AEI-OS-000050 Liquid LFM2.5-24B-A2B](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/blob/main/research/open-source/AEI-OS-000050/README.md)
- [AEI-OS-000051 Liquid LFM3-Omni-2B](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/blob/main/research/open-source/AEI-OS-000051/README.md)
- [AEI-OS-000052 Qwen4-35B-A3B](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/blob/main/research/open-source/AEI-OS-000052/README.md)
- [AEI-OS-000053 Amazon Ergo-1.0](https://github.com/AtlasHub-Si/Atlas-Engineering-Intelligence/blob/main/research/open-source/AEI-OS-000053/README.md)

## 1. Liquid AI

### LFM2.5-24B-A2B
- 24B total / 2B active MoE, 131K context, reasoning and tool calling.
- Q4_K_M GGUF approx. 14.5 GB; QAD Q4_0 approx. 13.6 GB.
- This is a strong candidate for a CPU/32 GiB proof of concept; actual performance on Intel 8 vCPU is unknown.
- License is not Apache-2.0. LFM Open License v1.0 is Apache-based, permits proprietary fine-tunes, but free commercial use ends at US$10M annual revenue for the legal entity/group defined in the license. A separate commercial license is then required.

### LFM3-Omni-2B
- Single end-to-end multimodal model for text, images, video and audio, with text/speech responses.
- Approx. 4.5 GB repository snapshot.
- Potential media perception, spoken visual QA, audio/video understanding and multimodal tool calling.
- Not a frontier reasoning/coding model, and not an image/video generator.
- Same LFM Open License revenue condition. Treat as specialist rather than the only Factory LLM.

### LFM3-1.7B (additional small candidate)
- 1.73B dense model; 4-bit model approximately 1 GB; 256K context; native tool calling.
- Suitable for routing, simple structured tasks and specialist agents.
- Official docs explicitly caution it is not recommended for complex multi-step reasoning/agentic coding.
- Same LFM Open License.

Liquid official references:
- https://docs.liquid.ai/lfm/models/lfm25-24b-a2b
- https://docs.liquid.ai/lfm/models/lfm3-1.7b
- https://huggingface.co/LiquidAI/LFM3-Omni-2B
- https://www.liquid.ai/lfm-license

## 2. Qwen4-35B-A3B

- Official release date: 2026-12-04.
- 35B main parameters / ~3.8B active, plus ~20.5B PLE parameters (~56B total).
- Native text, image and video input; text output; 1M context in the model architecture.
- Apache-2.0 model card.
- Official GGUF Q4_K_M file ~36 GB; Q6_K ~51 GB; Q8_0 ~59.4 GB; BF16 ~111 GB.
- Published resident RAM estimates for Q4_K_M are ~21.9 GB. This is not complete host headroom and does not mean 1M context fits in 32 GB.
- This is the strongest candidate for a constrained local multimodal test on the proposed m7i.2xlarge. Start with 8K–16K context, one request and no concurrent FFmpeg render. Measure actual peak memory and throughput.
- It understands video/images; it does not generate images or videos.
- The dedicated execution plan is [Qwen4 Intensive Workload Test Plan](11-QWEN4-INTENSIVE-WORKLOAD-TEST-PLAN.md).

Official references:
- https://huggingface.co/Qwen/Qwen4-35B-A3B
- https://github.com/QwenLM/Qwen4
- https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF

## 3. Amazon Ergo-1.0 — research only, Bedrock paused

- Released 2026-12-01; 1.1T total / 55B active; MoE; 1M context; text in/text out.
- Purpose-built for agentic coding and professional work.
- Weights are downloadable and modifiable; license is Amazon Ergo Open-Weights License, not Apache-2.0.
- License permits commercial products subject to Acceptable Use Policy. For a Model-as-a-Service offering (hosted inference/fine-tuning endpoint), a separate written agreement is required only if combined gross revenue of the company and affiliates exceeds US$20M in any consecutive 12 months. Internal use and unrelated commercial activity are not included in that MaaS trigger.
- Self-host MXFP4 is 626 GB; MXFP8 1.17 TB; BF16 2.22 TB. It is an enterprise multi-GPU model. Not suitable for the current 32 GiB CPU host or single L4.
- Historical research identified Bedrock as a possible hosted access route. **That route is currently paused and has zero request flow.** No active Bedrock benchmark or spend is assumed.
- Revisit only after a separate business, privacy, data-residency and spend approval.

Official references:
- https://huggingface.co/Amazon-FMR/Ergo
- https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
- https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html

## 4. Updated selection for Atlas

Do not select a single "Atlas model" yet. Proposed roles:

| Atlas role | Candidate |
|---|---|
| Main local reasoning / agents | Benchmark LFM2.5-24B-A2B vs gpt-oss-20b |
| Local multimodal reasoning and media comprehension | Qwen4-35B-A3B |
| Lightweight multimodal perception / speech | LFM3-Omni-2B |
| Lightweight routing / simple agent tools | LFM3-1.7B |
| Complex engineering / agentic coding frontier | Amazon Ergo research only; Bedrock route paused |
| Image generation | FLUX.2 Klein 4B (separate generative model) |
| Video generation | Wan2.2-TI2V-5B (separate generative model) |

No reasoning model in this list replaces FLUX/Wan image/video generation. No text-to-text model is automatically a speech or vision model.

## 5. Pilot model benchmark (same task set)

Run the same test suite on:
1. LFM2.5-24B-A2B Q4_K_M.
2. Qwen4-35B-A3B Q4_K_M.
3. gpt-oss-20b.
4. LFM3-Omni-2B for multimodal tasks only.
5. Amazon Ergo only if a separate hosted-access route is explicitly reactivated and approved; not in the current active test set.

Measure:
- task success by human rubric;
- JSON/tool-call validity;
- PT-BR and English accuracy;
- source-grounded correctness;
- latency / TTFT / tokens/sec;
- peak RAM/VRAM;
- context used;
- token/API costs;
- repeated-run consistency;
- human correction time.

Initial tasks:
- AEI repo analysis and patch plan;
- Factory job-manifest validation and tool selection;
- PT-BR long-form video transcript highlight ranking;
- image/video comprehension of authorized AMS footage;
- audio+video comprehension and speech interaction;
- software-engineering issue-to-tested-patch in a disposable repository.

## 6. Updated recommendation

**CPU worker:** keep m7i.2xlarge as the first cloud compute candidate, but run a local PoC before provisioning. Benchmark Liquid LFM2.5-24B-A2B and Qwen4-35B-A3B at conservative context. Keep media rendering on a separate job window/worker to prevent memory contention.

**Hosted frontier:** Amazon Ergo is research only while Bedrock remains paused. Do not assume access, usage or spend.

**Small multimodal:** add LFM3-Omni-2B to the local edge test, especially for audiovisual understanding. Do not assume it replaces ASR/TTS until compared.

**gpt-oss-20b:** retain as the baseline control; no longer treat as the recommended winner.

No model has been downloaded or benchmarked by Atlas as part of this research update.

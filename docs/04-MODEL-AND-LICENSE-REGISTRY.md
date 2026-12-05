# 04 — Model and License Registry

**Status:** candidate registry, not a set of installed models.  
**Review date:** 2026-12-05.

## 1. First selection

### First local reasoning model: gpt-oss-20b

- Upstream: https://huggingface.co/openai/gpt-oss-20b
- Runtime candidate: Ollama, with OpenAI-compatible API; alternatively vLLM/llama.cpp where supported by the exact quantization.
- Parameters: ~21B total, ~3.6B active (MoE).
- Quantization/runtime package: Ollama's `gpt-oss:20b` package is approximately 14 GB; exact memory depends on runtime, context and KV cache.
- License: Apache-2.0 for the model weights/code release; also observe OpenAI's published model usage policy and repository notices.
- Strength: reasoning-focused text model, structured/tool use support.
- Limit: text model; it does not generate images or videos.
- Atlas fit: batch reasoning, classifying content, summarizing, preparing job plans, structured extraction and first API inference experiment.
- CPU: can be evaluated on 32 GiB RAM with conservative context, but inference may be slow. Not approved as a real-time multi-user chatbot backend until measured.

### Second reasoning/engineering benchmark: Qwen family — exact 27B candidate UNVERIFIED

- Candidate name/link from preliminary research: https://huggingface.co/Qwen/Qwen3.8-27B — exact official repository, release and revision have NOT been independently verified in this pass. Do not download this exact identifier until verified.
- Qwen model-family releases have different architectures, licenses and hardware requirements. Select an exact official model card first.
- The intended role is a stronger text/code reasoning model with visual understanding where the chosen model supports it. Visual understanding is not image/video generation.
- A 27B dense BF16 model would exceed 32 GiB RAM; quantized variants need separate provenance and memory tests.
- Atlas fit: AEI, engineering analysis, document/image understanding and research.
- Status: candidate family only; no second model download authorized.

## 2. Separate generative models

| Capability | Candidate | License | Hardware direction | Role |
|---|---|---|---|---|
| Text reasoning | gpt-oss-20b | Apache-2.0 | CPU 32 GiB for batch test; GPU improves serving | Plans, summaries, structured reasoning |
| Text/vision understanding | Qwen3.8-27B | Apache-2.0 | Quantized GPU preferred | Understands images/video, code and text |
| Image generation/editing | FLUX.2 [klein] 4B | Apache-2.0 | Approx. 13 GB VRAM class, exact pipeline dependent | Generate/edit still images |
| Video generation | Wan2.2-TI2V-5B | Apache-2.0 | 24 GB VRAM minimum with CPU offload for stated 720p/24fps workflow; 80 GB recommended without offload | Experimental text/image-to-video |
| Speech generation | Kokoro-82M | Apache-2.0 upstream; audit voices/packages | CPU possible; model-specific performance | TTS, subject to voice-quality review |
| Transcription | faster-whisper | MIT software; Whisper model terms separate | CPU int8 or GPU | Speech-to-text, timestamps |

**Do not confuse the roles:** an LLM does not automatically create images/video. A vision-language model may understand visual input without generating it. Image diffusion and video diffusion are separate model families and runtimes.

## 3. Can Atlas own a model based on Qwen or gpt-oss?

Yes, subject to the upstream license and each component's terms.

Under Apache-2.0, Atlas may generally download, use, modify, fine-tune, host commercially and distribute permitted derivatives, provided it satisfies license obligations (including retaining applicable license/notice and marking changed files where required) and observes any separate usage policies or third-party rights.

What Atlas may call its own:
- Atlas-authored datasets, evaluations, adapters/LoRA weights, prompts, tools, orchestration and special-purpose fine-tuned checkpoints;
- an Atlas system assembled from open-weight models, governed memory, tools, policies and workflows.

What Atlas must not claim:
- that the upstream Qwen/gpt-oss foundation weights were trained by Atlas;
- exclusive ownership of upstream architecture, weights, name or trademarks;
- freedom from all upstream conditions merely because the code/weights are downloadable.

Recommended naming:
- `Atlas-Reasoning-20B (fine-tune/adapter based on OpenAI gpt-oss-20b)`
- `Atlas-Engineering-27B (fine-tune/adapter based on Qwen3.8-27B)`

Retain upstream attribution, license, model card, exact revision, training-data provenance, evaluation reports and limitations. Before distribution, run a component-level license and data-rights review.

## 4. License policy

For every model and engine, record:
1. exact upstream URL and owner;
2. immutable commit/revision or model snapshot;
3. LICENSE and NOTICE files;
4. model card / usage policy;
5. tokenizer, encoder, VAE, TTS voice and other bundled-component licenses;
6. commercial use and redistribution rules;
7. restrictions on outputs, services, attribution and trademarks;
8. any separate hosted/cloud folder or paid service terms;
9. local Atlas modifications and provenance.

Open weights do not imply public-domain ownership. A permissive license permits defined activities; it does not transfer copyright or trademarks in the upstream work.

## 5. Recommended download order

1. Download no model until the runtime/host and storage are ready.
2. First test `gpt-oss:20b` locally on a controlled machine or CPU EC2, small context, one request at a time.
3. Compare quality, latency and RAM against one small instruct model; do not assume it is fastest.
4. Only after CPU measurements, provision a GPU worker for Qwen3.8-27B or FLUX.2 Klein.
5. Treat Wan2.2 as a separate experimental video-generation workload, not the first production dependency.

## 6. Official references

- OpenAI gpt-oss model: https://huggingface.co/openai/gpt-oss-20b
- Ollama gpt-oss: https://ollama.com/library/gpt-oss
- Qwen model: https://huggingface.co/Qwen/Qwen3.8-27B
- FLUX.2 Klein 4B: https://huggingface.co/black-forest-labs/FLUX.2-klein-4B
- Wan2.2 TI2V 5B: https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B
- Kokoro-82M: https://huggingface.co/hexgrad/Kokoro-82M
- Apache-2.0: https://www.apache.org/licenses/LICENSE-2.0

# Model Lab — Candidate Register

## Reasoning and multimodal understanding

### AEI-OS-000046 — OpenAI gpt-oss-20b
- Model: https://huggingface.co/openai/gpt-oss-20b
- Runtime package: https://ollama.com/library/gpt-oss
- License: Apache-2.0 for the model release; also observe OpenAI's published model usage policy and repository notices.
- Approx. 21B total parameters, ~3.6B active; Ollama package approximately 14 GB.
- Role: text reasoning, structured output and tool-use candidate for batch jobs.
- Does not generate images or video.
- Initial recommendation: first local reasoning model to benchmark on CPU 32 GiB with small context and one request at a time.

### AEI-OS-000047 — Qwen3.8-27B
- Model: https://huggingface.co/Qwen/Qwen3.8-27B
- License: Apache-2.0 at the model card revision; verify bundled components and notices.
- Role: reasoning, coding and image/video understanding.
- It understands visual input; it is not an image/video generator.
- 27B dense model; quantized CPU fit is possible only with careful memory/context management; GPU benchmark preferred.
- Recommendation: second benchmark, not first download on CPU pilot.

## Image generation

### AEI-OS-000048 — FLUX.2 [klein] 4B
- Model: https://huggingface.co/black-forest-labs/FLUX.2-klein-4B
- License: Apache-2.0 according to official model card.
- Role: text-to-image and image editing.
- Approx. 13 GB VRAM class for published pipeline; actual pipeline and resolution change requirements.
- Recommendation: GPU experiment after LLM/media pilot; separate service/worker.

## Video generation

### AEI-OS-000049 — Wan2.2-TI2V-5B
- Model: https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B
- License: Apache-2.0 according to official model card.
- Role: text/image-to-video, 720p / 24fps workflow.
- Published setup states 24 GB VRAM minimum with CPU offload, with much larger memory recommended without offload.
- Recommendation: research/experimental worker only. 24 GB L4 is a minimum-class test, not a high-throughput production guarantee.

## Model adoption rules

- Pin exact model snapshot and runtime version.
- Save model card, LICENSE, configuration, tokenizer/encoder/VAE components and upstream notices.
- Record quantization method, context length, RAM/VRAM, cold-start, tokens/sec and actual task quality.
- No child/customer/confidential source data sent to a provider without data policy approval.
- Do not call a derivative "trained from scratch by Atlas". Name the upstream foundation model and Atlas fine-tune/adapter relationship.

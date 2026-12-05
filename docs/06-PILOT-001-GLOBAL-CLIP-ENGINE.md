# 06 — Pilot 001: Atlas Global Clip Engine

**Status:** proposed pilot; not installed or executed.  
**Primary goal:** prove a single authorized source can be transformed into a professional review package.

## 1. Hypothesis

A self-hosted clipping platform combined with transcript analysis, deterministic media tools and a controlled QA stage can produce useful clips from authorized long-form material with predictable cost and repeatable quality.

The pilot is not to prove "viral prediction" or mass publishing.

## 2. Candidate stack

| Layer | First candidate | Alternative / note |
|---|---|---|
| End-to-end app | OpenShorts | PaunClip for local CLI/campaign comparison |
| Scene detection | PySceneDetect | Optional; scene boundaries are not semantic highlights |
| Speech-to-text | OpenShorts configured backend / faster-whisper | Benchmark Portuguese/English accuracy |
| Highlight selection | OpenAI-compatible LLM endpoint | First test gpt-oss-20b; do not assume CPU speed |
| Rendering | FFmpeg / upstream renderer | Remotion licensing must be verified |
| Storage | Local output for PoC; S3 in cloud pilot | Private bucket, lifecycle and checksums |
| Supervision | Hermes/OMH through narrow API/MCP | Event-driven; no shell/root execution |

## 3. Test corpus

Use at least 20 authorized fixtures covering:
- PT-BR podcast/interview, 10–30 minutes;
- English podcast/interview;
- gaming stream with clear action moments;
- video with little/no dialogue;
- multiple speakers and interruptions;
- noisy or low-quality audio;
- educational tutorial with complete procedural context;
- material with an explicit license/consent record.

For each fixture, humans mark interesting ranges and explain why the clip is useful. Include negative examples that must not be selected.

## 4. Workflow

1. Register source and rights/permission reference.
2. Ingest and validate format, duration, audio and video streams.
3. Extract transcript and timestamps when relevant.
4. Generate candidate intervals with context.
5. Rank candidates using agreed editorial criteria.
6. Avoid overlapping segments and awkward boundaries.
7. Render selected clips in 9:16 and/or 16:9 with subtitles.
8. Run technical QA (duration, frame rate, resolution, black frames, audio peaks, caption sync, file integrity).
9. Produce review manifest and evidence report.
10. Human approves/rejects/requests revision.
11. Deliver only to the authorized internal outbox; no public publishing in Pilot 001.

## 5. Quality rubric

Each candidate is scored 0–5 on:
- narrative completeness/context;
- standalone usefulness;
- audience relevance;
- hook clarity without deception;
- speech/caption accuracy;
- crop/framing;
- audio/video technical quality;
- rights and source provenance.

Minimum acceptance threshold should be calibrated during the baseline, not invented before reviewers see real samples. Record inter-reviewer disagreement and reasons for rejection.

## 6. Performance measures

Record per input and per accepted clip:
- source duration and file size;
- ingest/download time;
- transcription time and real-time factor;
- model cold-start and warm-start;
- prompt/context tokens and tokens/sec;
- candidate selection latency;
- render time and real-time factor;
- CPU/RAM/GPU peak and disk peak;
- model/API cost;
- number of candidates, accepted clips and rework cycles;
- human editing/review time;
- cost per accepted clip.

## 7. Functional acceptance criteria

- [ ] At least 20 fixtures processed in an isolated test environment.
- [ ] No source without a rights record is processed.
- [ ] Output timestamps remain within source duration.
- [ ] No accidental clip duplicates or overlapping selections beyond the allowed policy.
- [ ] Captions are checked on the actual rendered output.
- [ ] All outputs have checksums and source provenance.
- [ ] Failed uploads never trigger temp-file deletion.
- [ ] Retries do not create duplicate final artifacts.
- [ ] Every clip is marked `pending_human_validation`.
- [ ] No public publishing occurs.
- [ ] Resource ceilings and rollback are proven.
- [ ] Results include actual measurements, not estimates copied from upstream marketing.

## 8. Pilot exit decision

- **GO:** quality exceeds the agreed editorial threshold, unit cost is understood, licenses are cleared and retries/recovery are reliable.
- **REWORK:** quality is promising but model selection, rendering, licensing or operations need changes.
- **NO-GO:** candidate quality is poor, license or platform conditions are unacceptable, or unit economics cannot meet a defined buyer/internal value threshold.

No automatic scale decision follows from a successful small pilot.

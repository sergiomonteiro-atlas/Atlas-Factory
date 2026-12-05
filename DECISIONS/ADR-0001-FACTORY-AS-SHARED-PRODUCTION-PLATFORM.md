# ADR-0001 — Atlas Factory as a Shared Production Platform

- **Status:** Accepted as Discovery direction
- **Date:** 2026-12-05
- **Decision owner:** Atlas leadership
- **Technical author:** GPT.NeX

## Context

Atlas requires repeatable production across media, engineering, education, industrial knowledge, commerce and intelligence. A single-purpose video server or a single large agent would create duplication and operational coupling.

Existing products and canonical initiatives must remain authoritative: AI Media Studio, Atlas Tutor, Atlas AI Station, Atlas Workforce, Atlas Cortex and Atlas Media Studio repository.

## Decision

Build Atlas Factory as a shared asynchronous execution platform with multiple specialized production lines. Start with the Global Clip Engine as Pilot 001. Use deterministic engines for rendering/format conversion and models only for tasks that benefit from inference. Keep the supervisor separate from worker execution.

## Consequences

Positive:
- shared queues, artifacts, job contracts and metrics;
- multiple internal consumers can reuse a common worker platform;
- easier cost and quality measurement;
- gradual path to local inference and GPU workers.

Constraints:
- more emphasis on tenancy, policy, job idempotency and asset rights;
- each production line needs its own quality rubric;
- human approval remains mandatory at editorial/pedagogical/legal/customer-facing gates;
- deployment and spend must be independently authorized.

## Initial implementation direction

1. Local isolated proof of concept.
2. Validate OpenShorts core/Remotion license boundary and PaunClip alternative.
3. Use CPU-first EC2 only after local proof and AWS quota/budget check.
4. Start with one heavy job at a time.
5. Add GPU worker only when benchmark evidence justifies it.
6. Evaluate gpt-oss-20b for local batch reasoning; keep image/video generation separate.

## Rejected alternatives

- One giant Hermes agent directly executing FFmpeg and host commands.
- Permanent GPU instance 24/7 before usage and unit economics are measured.
- One large LLM as a mandatory dependency for all media jobs.
- Creating a second media production repository that replaces existing Atlas Media Studio.
- Autonomous public posting without human approval.

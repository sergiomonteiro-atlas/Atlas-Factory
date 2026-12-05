# 02 — Reference Architecture

**Status:** proposed target; current service connectivity is not yet verified.

## 1. Planes

### Control plane
Hermes / Oh My Hermes on the GWD VPS is the candidate mission supervisor. It interprets requests, selects an approved workflow, checks status, handles exceptions and reports. It is not the rendering engine and must not have unrestricted host/root access.

### Factory control and job plane
A small Factory API/control service validates job manifests, enforces tenant and operation permissions, stores job state, applies idempotency and dispatches to a queue. Before creating a new queue/database, inventory the existing Factory-related resources and the Atlas Media Studio/AtlasHQ backends.

### Worker plane
Isolated containers or processes execute deterministic and AI-assisted tasks. Begin with one heavy job at a time. Workers should be stateless where practical; progress and output metadata go to the job store.

### Artifact plane
Private object storage for ingress and output. EBS is temporary processing space, not the long-term asset registry. Every artifact has checksum, source rights reference, retention and owning project.

### Human governance plane
AtlasHQ / owning project receives review packages, approvals, rejection reasons and delivery status. Human gates remain mandatory where the owning project requires them.

## 2. Logical flow

```mermaid
flowchart TD
  A[AtlasHQ / AtlasBot / AMS / AEI / Ventures] --> B[Authenticated Factory API]
  B --> C[Validate manifest, tenant, rights and policy]
  C --> D[Durable job state / queue]
  D --> E[Worker scheduler]
  E --> F[Media worker]
  E --> G[AI / transcription worker]
  E --> H[Dev / document worker]
  F --> I[QA and artifact manifest]
  G --> I
  H --> I
  I --> J[Private Outbox / object storage]
  J --> K[Owning project review]
  K --> L{Human / policy approval?}
  L -->|Approved| M[Authorized downstream delivery]
  L -->|Rejected / revise| N[Revision queue]
  D <--> O[Hermes / OMH Supervisor]
  O --> P[Status, exception and webhook events]
```

## 3. Job lifecycle

`RECEIVED → VALIDATING → QUEUED → CLAIMED → PROCESSING → QA → REVIEW_REQUIRED → APPROVED → DELIVERED`

Additional terminal or exception states: `REJECTED`, `FAILED_RETRYABLE`, `FAILED_FINAL`, `CANCELLED`, `EXPIRED`.

Required guarantees:
- unique `job_id` and idempotency key;
- lease/visibility timeout for claimed work;
- max attempts and dead-letter handling;
- retries only for transient failures;
- no duplicate delivery on retries;
- artifact checksums and immutable source references;
- worker heartbeat and timeout;
- explicit cancellation semantics;
- durable job event history.

## 4. Queue strategy

**Pilot:** use the selected media engine's existing queue if it is suitable and isolate it to one worker. Do not install Redis and SQS automatically just because a blueprint lists them.

**Factory Core:** after current-state inventory, select one canonical durable queue:
- AWS SQS is a candidate for decoupled producer/worker operation, persistence while EC2 is stopped, visibility timeout and dead-letter queue.
- A managed database-backed queue or existing Atlas service may be preferable if it already provides required durability and observability.
- Redis may be a transient cache/coordination component, not the only durable source of truth unless specifically engineered and backed up.

Do not create competing job registries.

## 5. Worker isolation

- One heavy media job at a time initially.
- Separate CPU-heavy FFmpeg, transcription, inference and GPU workloads by worker profile.
- Do not run a large LLM continuously beside large renders on a 32 GiB CPU box without measured headroom.
- Set CPU, memory, disk and wall-time limits.
- Use per-job work directories and clean only after verified artifact upload.
- Workers must not receive general-purpose AWS or GitHub credentials.
- Do not mount the Docker socket into agents or untrusted workload containers.

## 6. Model gateway

A model gateway may expose OpenAI-compatible APIs to approved consumers, but it is a separate service from the media worker. It should implement:
- model allowlist and task profiles;
- per-project credentials/quotas;
- local vs external provider routing;
- streaming and request limits;
- data classification and egress policy;
- cost/latency tracing;
- provider failure handling;
- prompt/tool policy.

gpt-oss-20b is a first batch reasoning candidate; not a video/image generator and not presumed fast enough for concurrent chat.

## 7. Hermes / OMH boundary

Hermes may:
- submit an authorized job;
- inspect status and logs through bounded APIs;
- cancel or request retry where policy permits;
- receive completion/failure webhooks;
- summarize results and create review requests.

Hermes must not:
- use arbitrary shell commands as the normal production interface;
- access host root, Docker socket or unrestricted secrets;
- bypass job authorization or media-rights checks;
- publish externally without the owner’s approval gate.

See [07 — Hermes / OMH Integration](07-HERMES-OMH-INTEGRATION.md).

## 8. API surface (proposed, not implemented)

- `POST /v1/jobs` — submit validated job.
- `GET /v1/jobs/{job_id}` — inspect status.
- `GET /v1/jobs/{job_id}/artifacts` — list outputs.
- `POST /v1/jobs/{job_id}/cancel` — cancel where safe.
- `POST /v1/jobs/{job_id}/retry` — controlled retry.
- `GET /v1/workers` — worker health.
- `GET /v1/metrics` — operational metrics.
- `POST /v1/webhooks/test` — webhook diagnostics.

The initial implementation may use an upstream engine API rather than building all these endpoints immediately.

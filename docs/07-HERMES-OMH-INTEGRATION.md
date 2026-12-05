# 07 — Hermes / Oh My Hermes Integration

**Status:** target interface; runtime integration not implemented or verified.

## 1. Responsibilities

### Hermes / OMH supervisor (GWD VPS)
- receive a mission from an authorized Atlas workflow;
- choose a permitted production-line workflow;
- validate required inputs and approvals;
- submit/inspect jobs through Factory API or MCP;
- respond to completion/failure events;
- summarize results and request human review.

### Atlas Factory workers (dedicated compute)
- execute bounded media, AI, document or code tasks;
- enforce resource limits and timeouts;
- save artifacts and manifests;
- update job state and emit events;
- never make editorial, financial or safety approvals on their own.

### Owning product
- supplies authoritative brief, channel/customer/learner context and permissions;
- reviews and approves outputs;
- owns external distribution and customer communication.

## 2. Integration pattern

Prefer request/response only for job creation and status, then events/webhooks for completion. Avoid polling every few seconds from an LLM agent.

Example sequence:
1. Hermes calls an authorized `submit_job` tool with a manifest.
2. Factory returns `job_id`, status and expected next event.
3. Worker claims and processes the job.
4. Factory posts a signed webhook/event when state changes.
5. Hermes retrieves the final manifest/log summary.
6. Hermes creates a human review task.
7. After explicit approval, the owning product performs downstream delivery.

## 3. Initial MCP/API tool contract

- `factory_submit_job`
- `factory_job_status`
- `factory_job_artifacts`
- `factory_cancel_job`
- `factory_retry_job` (limited; policy checks)
- `factory_metrics`
- `factory_worker_health`

Read-only tools should be available before mutation tools. Retry/cancel actions must be scoped and audited.

## 4. Agent permissions

Hermes may use only a service identity with:
- allowed project/tenant;
- allowed job types;
- rate and spending limits;
- bounded retry count;
- expiry and revocation;
- audit trail.

The identity must not have:
- EC2 instance-admin privileges;
- root or unrestricted SSH;
- Docker socket access;
- direct S3 bucket-wide credentials;
- GitHub org-admin token;
- external publishing credentials unless specifically required by an approved downstream integration.

## 5. Skills and mission design

A production-line skill should contain:
- job schema and valid fields;
- required/optional inputs;
- allowed operations;
- rights/consent requirement;
- cost/time guardrails;
- quality rubric;
- failure and escalation handling;
- human approval point;
- output manifest format.

Do not put a second scheduler or durable queue inside the agent. Use the Factory control plane as the system of record for jobs.

## 6. Failure model

- If Hermes restarts, jobs continue and can be reconciled from job state.
- If a worker dies, lease expires and job becomes retryable or failed.
- If storage upload fails, retain local artifact and retry; never mark delivered.
- If a webhook fails, queue the event and retry; the consumer deduplicates by event ID.
- If the model provider is unavailable, deterministic stages continue where possible and AI stages are marked waiting/provider-failed.
- If authorization/rights is absent, fail closed before ingest.

## 7. Implementation order

1. Establish read-only Factory health/status tool.
2. Test a local no-publish job.
3. Implement scoped submit/status API.
4. Add signed webhooks.
5. Add cancel/retry under strict limits.
6. Add human review handoff.
7. Only later connect approved distribution.

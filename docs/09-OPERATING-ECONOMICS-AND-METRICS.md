# 09 — Operating Economics and Metrics

## 1. Economic principle

Measure **cost per accepted output**, not cost per generated file.

`Cost per accepted output = (compute + storage + network + model/API + license + human review + rework) / accepted outputs`

Report internal labor separately from cash cost but include both in full TCO.

## 2. Required metrics

### Platform
- job arrival rate and queue age;
- success/failure/retry rate;
- worker utilization and idle time;
- CPU, RAM, GPU VRAM/utilization, disk and network;
- artifact upload success and checksum verification;
- cost per worker-hour.

### Media
- source-minute processing rate;
- transcription real-time factor;
- render real-time factor;
- candidate acceptance rate;
- human correction/review time;
- caption/trim/crop error rate;
- cost per accepted clip/minute.

### AI
- time-to-first-token and tokens/sec;
- input/output tokens;
- cold/warm model load;
- peak memory;
- evaluation score by task;
- cost per 1,000 tasks;
- external provider fallback rate.

### Business lines
- client acquisition cost and conversion (where measured);
- revenue per accepted unit;
- gross margin after compute, license and review;
- retention/repeat jobs;
- rights/compliance incidents;
- time from brief to delivery.

## 3. Cost drivers

- CPU/GPU instance hours and scheduling efficiency;
- EBS and snapshots;
- S3 storage and request charges;
- transfer/NAT costs;
- model and API use;
- Remotion or other commercial licensing;
- support, monitoring and backups;
- human editorial, pedagogical and technical review;
- failed renders and retries.

Do not promise savings by assuming all workloads can be batched or all resources can be shut down; account for queue latency and customer service expectations.

## 4. Production scheduling

- Start with one heavy job per CPU worker.
- Use separate queues/priorities by line.
- Set maximum queue age and service-level objective by job type.
- Reserve resources for interactive services; don't starve bots because media rendering saturated CPU.
- Add concurrency only after peak memory and CPU tests.
- GPU worker should be demand-driven for restartable workloads.

## 5. Go / no-go thresholds

Define thresholds before each pilot:
- minimum quality acceptance score;
- maximum human review minutes per output;
- maximum cost per accepted output;
- max P95 queue wait and processing time;
- acceptable failure/retry rate;
- rights and security gates with zero tolerance for missing authorization.

Threshold values depend on target customer and must be set from baseline data rather than invented centrally.

## 6. Reporting

Each pilot report contains:
- environment and pinned versions;
- test sample and rights references;
- workload composition;
- raw measurements and failures;
- accepted/rejected output examples;
- quality scores and reviewer comments;
- unit cost and sensitivity analysis;
- decision, blockers and next step.

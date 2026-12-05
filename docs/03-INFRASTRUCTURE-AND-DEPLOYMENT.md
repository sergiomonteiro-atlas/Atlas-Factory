# 03 — Infrastructure and Deployment

**Region under consideration:** AWS Europe (Stockholm), `eu-north-1`  
**Status:** sizing recommendation; no AWS account/quota/credit inspection or provisioning performed.

## 1. Recommended phased deployment

### Phase A — local proof of concept (first)
Run OpenShorts or the selected candidate on an existing engineering workstation with Docker, using only owned/licensed sample videos. Verify install, license boundaries, API/MCP, job queue, rendering and review package. This avoids committing AWS credits before basic product fit is known.

### Phase B — CPU worker on AWS
Candidate: **EC2 m7i.2xlarge — 8 vCPU / 32 GiB RAM**, 150–200 GB gp3, Ubuntu LTS, private networking.

Use for:
- Dockerized media workflow;
- FFmpeg and PySceneDetect;
- CPU transcription at conservative concurrency;
- batch text processing with a small/quantized LLM;
- one heavy job at a time.

Do not assume that an 8-vCPU CPU instance can serve high-concurrency chat or generate video quickly.

### Phase C — on-demand GPU worker
Candidate: **EC2 g6.2xlarge — 8 vCPU / 32 GiB RAM / one NVIDIA L4 with 24 GiB VRAM**.

Potential uses:
- accelerated Whisper/ASR;
- local multimodal reasoning models, after fit checks;
- image generation with FLUX.2 Klein 4B;
- experimental short video generation with Wan2.2-TI2V-5B (tight 24 GiB minimum, offloading required).

Keep GPU workers scheduled/on-demand or use an interruptible option for restartable jobs. Do not hold a GPU instance 24/7 before workload evidence.

## 2. Indicative AWS compute costs

The following are planning references from third-party price indexes for `eu-north-1`, not a live AWS quote or account-specific price. Verify in AWS Pricing Calculator and the console before creation.

| Instance | Indicative rate | 730-hour month | 12h/day (365h) |
|---|---:|---:|---:|
| m7i.2xlarge | ~US$0.4284/hour | ~US$313 | ~US$156 |
| g6.2xlarge | ~US$1.0369/hour | ~US$757 | ~US$378 |

These figures exclude EBS, snapshots, S3, data transfer, NAT, public IPv4, CloudWatch, backups, taxes and support. Spot prices fluctuate and may interrupt work; use only for jobs with checkpointing/retry.

AWS credits do not imply quota approval. Verify:
- account eligibility and remaining credits;
- G-family vCPU service quota;
- instance availability in the target AZ;
- EBS and S3 policies;
- budget alerts and hard spend caps;
- whether the credit program covers each service.

## 3. Why CPU-first, not CPU-only forever

A CPU instance avoids GPU quota and always-on GPU cost and is useful for deterministic media work. It is a good first worker, not a universal AI server.

A reasonable progression:
1. Run the media pipeline without a large LLM.
2. Add gpt-oss-20b for batch text/moment ranking only after measuring CPU inference.
3. Add a scheduled L4 worker if ASR, vision or image-generation time is a bottleneck.
4. Consider larger GPU memory only when a measured model/workload requires it.

## 4. Storage and network

Initial sizing hypothesis:
- 150–200 GB gp3 EBS for Docker images, model cache and temporary video processing.
- Private S3 bucket for durable ingress/outbox and approved artifacts.
- Lifecycle retention for intermediate files and logs.
- Private subnet or private overlay (Tailscale/WireGuard); no public worker ports.
- Egress allowlist for model sources, object storage and required APIs.
- SSM Session Manager or another audited admin path; avoid permanent open SSH.

Do not place credentials in Git or in container images. Use SSM Parameter Store / Secrets Manager and IAM instance roles with least privilege.

## 5. Deployment checklist

### Before AWS
- [ ] Local OpenShorts pilot installs from pinned commit.
- [ ] Core MIT license and separate `cloud/` boundary reviewed.
- [ ] Remotion license eligibility confirmed for the actual Atlas legal entity/team.
- [ ] Existing Atlas Media Studio scripts and human approval path mapped.
- [ ] Fixture set and QA rubric approved.

### Before EC2
- [ ] Existing account, region, credits and quota inspected.
- [ ] Cost ceiling and AWS Budget alarms approved.
- [ ] Network and IAM threat model accepted.
- [ ] EBS encryption and S3 bucket policy configured.
- [ ] Docker image versions and model revision pinned.
- [ ] Worker concurrency set to 1.
- [ ] Disk watermark, memory limits, log retention and backup policy tested.

### Before production
- [ ] End-to-end job recovery and idempotency proven.
- [ ] Upload checksum verified before temp-file deletion.
- [ ] Rights and provenance recorded.
- [ ] Human approval test passed.
- [ ] Operational metrics and rollback runbook approved.

## 6. First local install path (not executed)

For an isolated proof of concept, the upstream OpenShorts README documents a Docker Compose self-host path:

```bash
git clone https://github.com/mutonby/openshorts.git
cd openshorts
cp .env.example .env
# Edit only the required local/test settings; do not add production secrets to Git.
docker compose up --build
```

The repository's Compose file starts backend, frontend and a separate renderer service. Its renderer uses Remotion; verify the applicable Remotion license before commercial use. Start with `MAX_CONCURRENT_JOBS=1` (or the equivalent setting in the pinned revision), private/local access and sample authorized footage. The exact configuration must be checked against the commit selected for the pilot.

## 7. Deployment status

**NOT DEPLOYED.** This is a runbook proposal. No EC2, S3 bucket, IAM role, VPC, queue or model has been created by this documentation action.

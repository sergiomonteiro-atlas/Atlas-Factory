# Atlas Factory — Genesis Infrastructure Event Log

**Record ID:** AF-GENESIS-001  
**Date:** 2026-12-06  
**Related infrastructure event:** ATLAS-GENESIS-001  
**Infrastructure source of truth:** [AtlasInfra](https://github.com/AtlasHub-Si/Atlas-Infra/blob/main/docs/history/atlasbot-genesis-episode-001.md)

## Purpose

This record captures the impact of the AtlasBot-AWS storage milestone on the Qwen4 test programme. It does not duplicate the live infrastructure inventory, which remains owned by AtlasInfra.

## Verified change

- AtlasBot-AWS remains m7i.2xlarge, 8 vCPU / 32 GiB, CPU-only.
- Original 100 GB encrypted gp3 root EBS volume preserved.
- New 150 GB encrypted gp3 EBS volume attached and mounted at /srv/atlas-ai.
- New ext4 filesystem: approximately 147 GiB usable, approximately 140 GiB free.
- Persistent mount configured by filesystem UUID and validated with mount -a.
- AtlasBot-Core and LiteLLM remained healthy; Caddy remained running.

## Effect on Qwen4-35B-A3B test plan

**Storage capacity gate: PASS for staging.** The Factory test plan can now use /srv/atlas-ai for the pinned model artefact, runtime assets, cache and benchmark output.

**Execution gate: NOT YET PASSED.** The following remain open:
1. Dedicated EBS snapshot/backup schedule, retention and restore test.
2. Directory structure and least-privilege permissions.
3. Exact Qwen4 architecture support in the selected runtime.
4. Model revision, exact GGUF filename and SHA-256 verification.
5. Host memory/CPU baseline and safe reserve.
6. Approved test budget, duration and automatic stop thresholds.

No model weights have been downloaded. No runtime has been installed. No benchmark or stress test has been executed. No customer traffic is authorized.

## Cross-repository ownership

- AtlasInfra owns EC2/EBS identity, host configuration, mounts, backup policy and operational evidence.
- Atlas-Factory owns model/runtime selection, artefact manifests, workload fixtures, benchmarks, quality evaluation and GO/REWORK/NO-GO decisions.

## Narrative continuity

For the Genesis series, this event is the transition from preparing the AtlasBot host to preparing a separate model laboratory. The disk is ready; the model has not yet arrived. Preserve that distinction in all technical and animated adaptations.

---
**Atlas Factory · AF-GENESIS-001**

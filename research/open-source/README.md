# Open-source production engines

## AEI-OS-000043 — OpenShorts

- Repository: https://github.com/mutonby/openshorts
- Type: self-hosted AI clipping platform
- License: MIT for the core repository at the reviewed upstream revision. The `cloud/` directory has a separate source-available/commercial license boundary; do not reuse it without a separate review.
- Capabilities to verify: Docker Compose services, API, MCP tools, webhooks, queue, transcript-based moment picker, rendering and storage.
- Atlas relevance: first candidate for the Global Clip Engine pilot.
- Critical issue: Compose includes a Remotion renderer. Remotion's free license eligibility depends on the actual organization/team and use case; commercial automated rendering may require a paid Automators license.
- Status: desk review only; not installed or benchmarked.

## AEI-OS-000044 — PaunClip

- Repository: https://github.com/paundrapf/PaunClip
- Type: local-first clipping workspace with campaign and CLI/headless modes.
- License: MIT according to upstream LICENSE/package metadata at review; dependencies retain their own licenses.
- Capabilities to verify: channel campaign ingestion, transcript-first highlight selection, review/render workflow, batch jobs and CLI JSON output.
- Atlas relevance: alternative benchmark and possible local operator tool.
- Risk: active development; pin release/commit and run smoke tests before relying on it.
- Status: desk review only; not installed or benchmarked.

## AEI-OS-000045 — PySceneDetect

- Repository: https://github.com/Breakthrough/PySceneDetect
- Type: video shot/scene boundary detection.
- License: BSD-3-Clause.
- Atlas relevance: deterministic candidate segmentation; does not understand story quality and does not replace editorial selection.
- Status: desk review only.

## Integration principle

Keep the Atlas Media Studio current engines and approval path as the production authority. Integrate via a bounded adapter only after the same authorized fixtures have been evaluated.

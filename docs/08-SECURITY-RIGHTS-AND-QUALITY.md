# 08 — Security, Rights and Quality Guardrails

## 1. Identity and isolation

- Private worker network; no public ports by default.
- Authenticate service-to-service requests.
- Authorize by tenant, project, job type and operation.
- Keep Atlas personal, GWD and client data separated.
- Use short-lived credentials and least-privilege IAM roles.
- Secrets belong in SSM/Secrets Manager, never Git, logs or prompts.
- Encrypt EBS, S3 and backups.
- Restrict outbound URLs to approved sources; protect against SSRF and malicious media/metadata.
- Treat video, transcript, subtitle, repository and model output as untrusted input.

## 2. Rights and media provenance

Every media job records:
- source URL or asset ID;
- owner/creator;
- permission/license reference;
- scope of permitted editing, derivative works and distribution;
- territory, duration and expiry where applicable;
- music/voice/image rights separately;
- attribution requirements;
- proof or approver.

A public URL is not a reuse license. Platform access or a successful download does not establish copyright permission. No automated extraction or reposting of third-party videos without rights/authorization.

For affiliate content, use platform-approved product information and media. Never fabricate product features, performance, ratings, testimonials or discounts. Show material affiliate relationships clearly.

## 3. Human gates

Mandatory human review before:
- public social publishing;
- client delivery of operational/safety content;
- educational content for children;
- financial/legal/customer-specific claims;
- production code merge/deploy;
- customer outreach or messages;
- any use of generated likeness/voice where consent is required.

The Atlas Media Studio rule remains: create a review package with `approval_status: "pending_human_validation"`; do not publish without explicit approval.

## 4. Child and educational data

Early Atlas Tutor content-generation tests use synthetic or public curriculum source data only. Do not include child names, profiles, voice, transcripts, images or learning records in Factory pilot jobs. Atlas Tutor owns child-facing interaction and safeguarding. Factory is only an asset-generation worker in this context.

## 5. AI and model safeguards

- Model output is a draft, not source truth.
- Cite source evidence for factual/news/educational outputs.
- Validate generated JSON against schemas.
- Limit tools and network access per task.
- Defend against prompt injection in webpages, transcripts and documents.
- Log model/revision, prompt templates (without secrets/PII), inference configuration and evaluator results.
- Keep human escalation for uncertain or high-impact decisions.

## 6. Artifact lifecycle

- Upload and verify checksum before deleting local temporary files.
- Separate ingress, work and outbox.
- Use retention per data class.
- Record delete requests and backup expiry.
- Do not expose public S3 bucket URLs or signed links beyond their intended TTL.
- Preserve source provenance for derivative assets.

## 7. OSS and model license controls

Review licenses at component level:
- application core;
- separate cloud/hosted source trees;
- rendering/codec dependencies;
- fonts, templates, images, audio and music;
- model weights, tokenizer, encoders, VAE and voices;
- APIs and platform terms.

No blanket assumption that MIT on the top-level repository covers all folders, assets, data, model dependencies or hosted services.

## 8. Incident and rollback

Every production line needs:
- kill switch;
- job cancellation;
- worker drain/restart;
- artifact quarantine;
- credential rotation;
- log/evidence preservation;
- owner escalation;
- tested rollback to last accepted revision.

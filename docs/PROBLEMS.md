# Problems

This is the canonical list of unresolved Enoch issues. Initial findings come from the [2026-10-03 review council](TASK_LOGS.md#2026-10-03-review-council) at application revision `cc2ef10`.

## Ownership

**Only the orchestrator agent may clear entries from this file.** Clearing includes marking resolved, closing, removing, or emptying the list. Implementers and reviewers may add findings and supporting evidence, but must leave resolution to the orchestrator.

Before clearing an entry, the orchestrator verifies its resolution and records the issue ID, implementation reference, verification results, and any remaining limitations in [TASK_LOGS](TASK_LOGS.md). Historical review evidence stays in the task log. Issue IDs remain stable and are not reused.

Entries in the review-defect and improvement-candidate tables below are open. P1 identifies urgent correctness or integrity defects; P2 identifies other functional or operational defects; P3 identifies lower-priority defects. Feature and quality gaps are listed separately from established bugs.

## Review defects

All defects from the 2026-10-03 review council are resolved; their evidence and
limits are recorded below. The open defects in this table come from the
[2026-12-02 independent review](TASK_LOGS.md#2026-12-02-independent-review-follow-up),
written against `ea3432e` and rechecked against `c11faeb`.

| ID        | Priority | Defect                                                                                                                                                                                                                                                                                                                                                        | Completion must establish                                                                                                                                                                                 |
| --------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ENOCH-032 | P2       | One directory under `runs/` whose name is not a valid run ID (for example `probe1.bak`) made `GET /api/v1/runs` return 400 `invalid_id`; one complete bundle with a malformed manifest made it return 500. A fix with retained regressions is in [PR #27](https://github.com/rothzeta/enoch/pull/27) (commit `779893e`) and awaits orchestrator verification. | The index lists every valid run beside foreign directories and damaged manifests, with an operator warning for each skipped entry; direct reads keep `invalid_id` and `storage_corrupt`.                  |
| ENOCH-033 | P2       | `AddArtifactAsync` streams the request body while holding the per-run lock, and `ListAsync` takes each run's lock in turn. The review measured a 3 MB upload throttled to 200 kB/s holding `GET /api/v1/runs` for 12.4 s; a 64 MiB upload over a slow link would freeze the index and every read in that lock stripe.                                         | Artifact bytes are received and hashed before the run lock is taken; a slow upload does not delay the index or reads of other runs, and the 64 MiB bound, retry identity and journal recovery still hold. |
| ENOCH-034 | P2       | Every project targets `net8.0`, `global.json` pins SDK 8.0.x and the Dockerfile uses the `sdk:8.0`/`aspnet:8.0` images. .NET 8 reached end of support on 2026-11-10, so the public service runs an unsupported runtime. Renovate offers only .NET 11, a short-support release.                                                                                | The solution, `global.json`, Dockerfile, CI and repository tooling target .NET 10 LTS, and `just check` plus the production-image operations check pass on it.                                            |
| ENOCH-035 | P3       | The production image has no `USER` and no `HEALTHCHECK`; the review observed the process running as `uid=0`.                                                                                                                                                                                                                                                  | The image runs as a non-root user that can write the mounted `/data/runs` tree, declares a health check against `/health`, and the deployment notes state the required volume ownership.                  |
| ENOCH-036 | P3       | README and CURRENT stated that Actions and container images are pinned by digest. They are not: the workflow uses version tags and the Dockerfile uses floating image tags, and Renovate's pin PR has stayed unticked under "Awaiting Schedule" in the Dependency Dashboard (issue #2). README now states this.                                               | Workflow actions and Dockerfile base images are pinned by digest on `main`, and Renovate keeps those digests current.                                                                                     |

## Feature, quality, and operations gaps

These are open improvement candidates; they do not establish accepted implementation scope.

| ID        | Gap                                          | Completion must establish                                                                                                                                                                                                                                                                                               |
| --------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ENOCH-022 | Human-readable publication sections          | Readable requests, plan revisions, results, and a semantic progress timeline.                                                                                                                                                                                                                                           |
| ENOCH-023 | CLI/client lifecycle coverage                | A supported way to use the existing wait/resume API actions.                                                                                                                                                                                                                                                            |
| ENOCH-024 | Complete bundle export and verification      | An export containing evidence bodies and artifact bytes, with checksum verification.                                                                                                                                                                                                                                    |
| ENOCH-025 | Run discovery at scale                       | Search, state/outcome filters, and pagination supported by the actual API and browser.                                                                                                                                                                                                                                  |
| ENOCH-026 | Local UI/API development wiring              | A documented working development setup with API routing from Vite.                                                                                                                                                                                                                                                      |
| ENOCH-027 | Protected-deployment CLI read authentication | A supported credential path under the documented human-auth read boundary. Originally inferred from configuration; on 2026-12-02 an unauthenticated live `GET /api/v1/runs` returned the proxy's 401, so `enoch read` cannot reach production reads ([evidence](TASK_LOGS.md#2026-12-02-independent-review-follow-up)). |
| ENOCH-029 | Persistence code reviewability               | Readable methods and clear validation, lifecycle, persistence, and recovery responsibilities; reconcile the unused application facade.                                                                                                                                                                                  |
| ENOCH-030 | Reader accessibility                         | Accessible section selection, associated panels, and readable timestamps.                                                                                                                                                                                                                                               |
| ENOCH-037 | Bundle format version and content contract   | `manifest.json` carries a `schemaVersion`; the meaning of request, plan, result and event bodies is defined, and readers handle each known version. Today `RunManifest` has no version and those bodies are untyped `object`.                                                                                           |
| ENOCH-038 | Publisher identity                           | Publishers are distinguishable: a per-publisher credential or recorded identity on each publication, and a rate limit on the proxy-bypassing publish route. Today one shared token can write to or finish any active run, choose any run ID, and leaves no record of who published.                                     |
| ENOCH-039 | Estate details in a public repository        | An owner decision on whether `docs/exploitation/deployment.md` keeps the internal address, host names, OpenBao secret path and Tinyauth-bypass routing in this public repository, and the note changed to match. No secret value is exposed.                                                                            |
| ENOCH-040 | Per-run history and payload bounds           | Explicit limits or paging for event count, evidence count and JSON body size per run. Today every `GET /api/v1/runs/{id}` re-reads all plans and events under the run lock and the browser repeats it every 7 seconds.                                                                                                  |
| ENOCH-041 | Browser security headers                     | A Content-Security-Policy, frame-ancestors or `X-Frame-Options`, and `Referrer-Policy` on the UI and API responses, set either by the application or by the documented proxy. None was present on `/` in the review probe.                                                                                              |

See [CURRENT](CURRENT.md) for implementation status and [Plans](plans/README.md) for accepted delivery scope.

The [2026-10-03 quality audit](TASK_LOGS.md#2026-10-03-quality-audit) reconfirmed
existing storage and browser defects at `6db50c0` despite a successful full check.
ENOCH-031 records the observed coverage gap separately from application defects.
No existing entry was cleared during that audit.

The [2026-12-02 independent review](TASK_LOGS.md#2026-12-02-independent-review-follow-up)
found all eight open gaps still valid and added ENOCH-032 to ENOCH-041. ENOCH-024
is reconfirmed by `/api/v1/runs/{id}/bundle` returning the ordinary run JSON, and
ENOCH-029 by `RunService` remaining unregistered. No entry was cleared.

## Resolved findings

- **ENOCH-012**: publication is gated by the full repository check.
  [Hosted verification](TASK_LOGS.md#hosted-ci-evidence-at-the-starting-revision)
  observed successful check and dependent container publication at baseline
  `6db50c098d565d6ae3fae8f2f44b492b308ecef4` in
  [Actions run 37144611803](https://github.com/rothzeta/enoch/actions/runs/37144611803).
  The [active stabilization sequence](plans/2026-10-03-954e0343-app-stabilization.md)
  preserves this gate. This closes the original CI omission; it does not claim
  hosted verification or publication of the modified stabilization candidate.

- **ENOCH-001, ENOCH-003, ENOCH-010**: new unsupported null publications,
  omitted/invalid finish outcomes and unknown-run mutations now reject without
  modifying published files. Valid publications remain readable after restart.
  [S1 evidence](TASK_LOGS.md#2026-10-03-stabilization-s1--publication-validation)
  records retained failing regressions and intentional nullable outcome semantics.
- **ENOCH-006, ENOCH-007, ENOCH-008, ENOCH-009, ENOCH-016**: evidence bodies
  are available through the actual reader download endpoint; terminal outcomes
  and summaries render; history and obsolete responses follow the current route;
  pending, empty and error states differ.
  [Reader/evidence evidence](TASK_LOGS.md#2026-10-03-stabilization-s5006--reader-state-and-evidence-access)
  records retained browser/HTTP regressions and the polling-starvation follow-up.
  The [coordinated gate](TASK_LOGS.md#coordinated-s1s2s5006-gate) passed
  `just format`/`just check`: 57 backend, 7 client/CLI and 17 browser tests.
  These early working-tree fixes did not repair historical null corruption or
  establish incremental interruption recovery, mounted Docker restoration or
  deployed proxy authentication. Later verified stabilization slices are recorded
  below and in the [active plan](plans/2026-10-03-954e0343-app-stabilization.md).

- **ENOCH-004**: creation stages a complete initial bundle inside the mounted
  run tree; incomplete legacy bundles are excluded from the index with operator
  diagnostics while direct reads remain corrupt.
  [S2 evidence](TASK_LOGS.md#2026-10-03-stabilization-s2--staged-creation-and-mounted-ownership)
  records creation-fault/restart/checksum and ownership regressions.
  The [coordinated gate](TASK_LOGS.md#coordinated-s1s2s5006-gate) passed, and
  [actual local Docker evidence](TASK_LOGS.md#actual-local-docker-and-restoration-evidence)
  proves creation and restored reads with only `/data/runs` mounted, plus rejection
  of a second API owner. The [active plan](plans/2026-10-03-954e0343-app-stabilization.md)
  keeps incremental recovery separate. This working-tree fix does not claim
  multi-writer, power-loss or deployed-estate support.

- **ENOCH-002, ENOCH-005, ENOCH-011, ENOCH-015, ENOCH-017**: replayable
  publication commits, immutable finish retries, plan/event identity, numeric
  ordering and accurate blob timestamps are verified by
  [S3](TASK_LOGS.md#2026-10-03-stabilization-s3--recoverable-plan-and-event-publication),
  [S4](TASK_LOGS.md#2026-10-03-stabilization-s4--remaining-mutations-and-terminal-recovery)
  and [actual Docker interruption/restoration](TASK_LOGS.md#complete-final-production-image-operational-rerun).
  Valid legacy layouts remain compatible; inconsistent history without an
  authentic intent fails explicitly without guessed repair.
- **ENOCH-013, ENOCH-014**: controlled transport/body-timeout/invalid-response
  failures and explicit finish replace the ignored result outcome option.
  [Retained real-process regressions](TASK_LOGS.md#2026-10-03-stabilization-clientcli--controlled-publication-failures)
  and [all-family final CLI proof](TASK_LOGS.md#preserved-local-instance-upgrade-and-actual-cli-verification)
  verify rejection before publication and result-only PUT behavior.
- **ENOCH-018, ENOCH-019, ENOCH-020, ENOCH-021**: 64 fixed lock stripes,
  bounded owned metadata caches, incremental events/checksums, streaming upload
  bounds and request/wait/precommit cancellation are verified by
  [resource regressions](TASK_LOGS.md#integrated-recoveryresource-checkpoint)
  and [real Kestrel exact/excess limits](TASK_LOGS.md#complete-final-production-image-operational-rerun).
  Warm publications avoid historical blob rehash/log rewrites; cold bootstrap,
  per-run inventory and checksum-index serialization still grow with history.
  HTTP body-limit override applies only to raw artifacts. TestServer cancellation
  proves route forwarding, not socket timing.
- **ENOCH-028**: [supported backup/restore recipes](exploitation/backup-and-restore.md)
  require a quiesced writer, fresh destination and exact hash/inventory checks.
  [Complete Docker restoration](TASK_LOGS.md#complete-final-production-image-operational-rerun)
  and [the preserved-instance upgrade](TASK_LOGS.md#preserved-local-instance-upgrade-and-actual-cli-verification)
  verify restored bundles/blobs and unchanged existing data, credentials and URL.
- **ENOCH-031**: retained read-after-write/recovery, browser outcome/history/race,
  real adapter and CLI regressions passed the
  [superseding canonical gate](TASK_LOGS.md#verified-empty-bundle-restoration-correction):
  125 backend, 21 client/CLI, 17 browser and 11 operations cases; zero
  failures/skips or build warnings/errors. Actual final-image interruption,
  restoration and consumer proof are recorded above. The
  [implemented stabilization plan](plans/2026-10-03-954e0343-app-stabilization.md)
  scopes these working-tree fixes to one active store owner and Linux Docker
  process interruption. Power-loss, simultaneous multiwriter, deployed proxy
  verification and hosted-candidate publication remain unclaimed.

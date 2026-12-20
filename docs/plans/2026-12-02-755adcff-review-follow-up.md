# Review follow-up and first agent-workflow integration

## Status and authority

Proposed on 2026-12-02; not accepted. It orders the follow-up to the
[2026-12-02 independent review](../TASK_LOGS.md#2026-12-02-independent-review-follow-up)
and proposes the first integration of Enoch with the owner's agent workflows.
Each checkpoint needs owner acceptance before implementation; R3a is the only
part already implemented ([PR #27](https://github.com/rothzeta/enoch/pull/27)).
When accepted, this becomes the active delivery sequence in the
[plans index](README.md).

Authority: [ADR-0001](../adr/0001-documentation-vault.md),
[ADR-0002](../adr/0002-plan-filenames.md),
[ADR-0003](../adr/0003-implementation-plan-writing.md),
[ADR-0004](../adr/0004-repository-tooling.md) and the
[development rules](../exploitation/development.md). Starting evidence:
[CURRENT](../CURRENT.md) and [PROBLEMS](../PROBLEMS.md). Execution evidence
belongs in [TASK_LOGS](../TASK_LOGS.md). Problem entries are cleared only by the
orchestrator.

## Smallest useful outcome

Enoch runs on a supported runtime, its index and reads stay available when one
bundle is damaged or one upload is slow, its saved records carry a format
version, and a human can read a published run without parsing JSON. Only then
does one agent workflow publish finished work to it.

An implementation that wires agents to Enoch before the reader renders requests
and results as text fails this outcome: the published view would be worse than
the Markdown files already in Git.

## Starting source

Inspected revision: `c11faeb` (main after Renovate PRs #8–#25), plus the
index fix in PR #27. Relevant source: `src/Enoch.Storage.FileSystem/`,
`src/Enoch.Protocol/Models.cs`, `src/Enoch.Api/Program.cs`,
`src/Enoch.Ui/src/App.vue`, `Dockerfile`, `global.json`, the `.csproj` files and
`.github/workflows/container.yml`.

Nothing integrates with Enoch today. In the owner's Ruach repository Enoch
appears only as a disposable consumer repository for a synthetic harness
exercise; no other workflow repository references it.

## Checkpoints

Ordered by real dependency. Owners are roles until assigned.

| ID  | Work                                                                                                                                                                                                                                                                                                                 | Problems             | Depends on  | Owner                       |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ----------- | --------------------------- |
| R1  | Maintenance unblock: merge Renovate PR #26 once its hosted checks pass (its formatting was fixed on 2026-12-02); tick the digest-pin PR in the Dependency Dashboard and merge it; review the eight dev-only npm advisories (one critical, `cross-spawn`) reported by `npm ci`.                                       | ENOCH-036            | —           | Maintainer                  |
| R2  | Move to .NET 10 LTS: target framework in every project, `global.json`, Dockerfile SDK/runtime images, CI `setup-dotnet`, the Docker tooling image in `scripts/run-tool.sh`, analyzer level. In the same image change, add a non-root `USER` with documented `/data/runs` ownership and a `HEALTHCHECK` on `/health`. | ENOCH-034, ENOCH-035 | R1          | Implementer                 |
| R3a | Run index skips non-ID directories and damaged manifests with a warning. Implemented in PR #27.                                                                                                                                                                                                                      | ENOCH-032            | —           | Done; orchestrator verifies |
| R3b | Receive and hash artifact bytes into a private stage before taking the run lock; take the lock only to validate the run and commit the journaled publication.                                                                                                                                                        | ENOCH-033            | R2          | Implementer                 |
| R4  | Add `schemaVersion` to `manifest.json` and settle the content contract: request, plan and result as Markdown text plus a few typed fields; event `data` gains a defined text message for each `kind`. Existing unversioned bundles read as version 1.                                                                | ENOCH-037            | R2          | Architect, then Implementer |
| R5  | Render the record for humans: Markdown request, plan and result; a progress timeline; readable timestamps; accessible tabs.                                                                                                                                                                                          | ENOCH-022, ENOCH-030 | R4          | Implementer                 |
| R6  | First integration: one-way publish of finished work from Ruach, described below.                                                                                                                                                                                                                                     | —                    | R3b, R4, R5 | Ruach maintainer            |

The deployment upgrade to an R2 image is an owner action on the live estate and
is not part of these checkpoints.

## Contracts and decisions

- **Required contract (development rules):** saved-data compatibility. R4 must
  read every existing bundle; adding `schemaVersion` must not rewrite history.
- **Required contract (stabilization plan):** retry identity, sequence
  ownership and journal recovery are unchanged by R3b. The 64 MiB bound still
  applies while staging.
- **Settled implementation choice (PR #27):** discovery skips and logs entries it
  cannot list; direct reads keep their errors. This replaces the earlier rule that
  a malformed complete manifest fails discovery.
- **Proposed implementation (R2):** .NET 10, not .NET 11, because .NET 10 is the
  LTS release and .NET 11 has short support.

### R6: minimal integration with the agent workflows

One script in Ruach, run by the Coordinator at delivery. It is not a skill
change and not a hook in worker prompts.

1. **Input:** one assignment file and its validated handoff report.
2. **Run ID:** derived from repository plus task ID and fitted to Enoch's ID
   rule `^[a-zA-Z0-9][a-zA-Z0-9_-]{0,63}$`. A repeated delivery returns
   `already_exists` instead of creating a duplicate.
3. **Content:** request = assignment Markdown; one evidence item per
   verification log; result = handoff report Markdown; finish outcome from the
   handoff status. Only existing endpoints are used.
4. **Opt-in:** per repository. The token comes from the environment, never from
   a file in Git.
5. **Never blocking:** any Enoch failure is reported and ignored; delivery
   proceeds. The Markdown files in Git remain the durable record, and Enoch
   stays a mirror, not a second source of truth.
6. **Out of scope:** live progress publishing from workers waits for publisher
   identity (ENOCH-038) and history bounds (ENOCH-040). Reading back through the
   CLI waits for ENOCH-027.

## Acceptance criteria

1. `just check` passes on .NET 10 locally and in hosted CI, and the
   production-image operations check passes (R2).
2. The production container runs as a non-root user and reports healthy (R2).
3. While an artifact upload is stalled mid-body, `GET /api/v1/runs` and a read of
   another run complete without waiting for it; the upload still commits or
   rejects as before (R3b).
4. A new bundle's manifest carries `schemaVersion`; every pre-existing fixture
   bundle still reads unchanged (R4).
5. A published run's request, plan and result render as formatted text and its
   events as a timeline with readable timestamps (R5).
6. Running the R6 script twice on the same delivered task creates one finished
   run; with Enoch unreachable or the token unset, delivery completes and the
   script reports the failure (R6).

## Verification and hand-back

Use `ENOCH_TOOLING=docker just check` and, for image changes,
`just operations-check`. Each defect fix retains a regression that fails before
the fix. Record commands and results in a dated [task log](../TASK_LOGS.md) entry
and link it here; update [CURRENT](../CURRENT.md) when delivered behavior
changes.

## Non-goals and stop conditions

- No live-estate change from this repository; deploying a new image is the
  owner's decision.
- No database, broker or cache.
- No integration before R5. Stop and report if R4 shows that existing bundles
  cannot be read under the proposed contract without rewriting them.
- Durable fsync on commit, bundle export (ENOCH-024), discovery at scale
  (ENOCH-025) and the public-repository decision (ENOCH-039) are separate work.

# Plans

The completed delivery sequence is
[App stabilization](2026-10-03-954e0343-app-stabilization.md), implemented and
verified locally on 2026-10-03. Its accepted S1–S7 checkpoints cover validation,
staged creation, recoverable publication, terminal consistency, reader behavior,
resource/client failures and actual Docker interruption, restoration and CLI
evidence. The plan links recorded verification and the preserved local instance.

The proposed next sequence is
[Review follow-up and first agent-workflow integration](2026-12-02-755adcff-review-follow-up.md),
written on 2026-12-02 from an independent review. It is not accepted: it orders
the maintenance unblock, the .NET 10 LTS move, the remaining storage fixes, a
bundle format version and human-readable rendering before a one-way, opt-in
publish from Ruach at delivery. Only its run-index fix is implemented.

Read [CURRENT](../CURRENT.md), the issue list in [PROBLEMS](../PROBLEMS.md), and the evidence in [TASK_LOGS](../TASK_LOGS.md) before planning remediation.

Plans and standalone task specifications follow [ADR-0002 — Plan filenames](../adr/0002-plan-filenames.md) and [ADR-0003 — Writing bounded implementation plans](../adr/0003-implementation-plan-writing.md).

Keep one active delivery sequence for future accepted work. Link additional
bounded slice plans beneath that sequence only when needed, and mark completed
or superseded plans explicitly.

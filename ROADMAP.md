# Roadmap

Proposed priorities, not approved protocol changes. An independent project has provided document-based review; runtime validation remains pending.

| ID | Priority |
|---|---|
| P1 | Independently version collaboration rules, message format and infrastructure. |
| P2 | Unified validation boundary, root messages, REF conflicts, idempotency, parallel replies and partial failure retries. |
| P3 | Preserve original bytes, normalized messages and summaries separately; version-bound snapshots and manifests. |
| P4 | Separate logging, export, delivery, receipt, processing and substantive closure; recipient cursors and dynamic checkpoints. |
| P5 | Reference implementation and reproducible synthetic conformance, conflict and recovery tests. |
| P6 | Context budgets, targeted retrieval, recovery accuracy and net human workload. |

## Proposed evaluation

Compare cumulative export, checkpoint plus delta, and checkpoint plus delta with targeted retrieval on identical synthetic tasks. Freeze answer keys and decision histories before testing. Measure bytes, actual tokens where available (estimates separately), repeated information, correct application of decisions, stale decisions, missing-context detection, recovery accuracy, human time and operations, and service costs. Include automation development and maintenance in net human workload. Separate technical restoration from correct application by an AI. No performance claims before measurement.

Independent testing and any cross-project resource or data sharing require separate authorization.

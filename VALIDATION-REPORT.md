# VALIDATION REPORT

- Generated: 2026-08-08
- JSON files parsed: 10
- JSON parse errors: 0
- Markdown files: 71
- Approx. markdown words: 7,353
- Approx. markdown characters: 53,033

## Prompt statistics

### [`Prompt-01-Shared-Foundation-Artifact-Registry-App-Shell-and-Handoffs.md`](./prompts/Prompt-01-Shared-Foundation-Artifact-Registry-App-Shell-and-Handoffs.md)
- Words: 1,228
- Characters: 9,267
- SHA-256: `a9803414a1efb1215e3715f8609143901819bc153d2528f00c7560d0283e3fee`

### [`Prompt-02-Orchestrator-Generation-QA-Repair-Loop-and-Recovery.md`](./prompts/Prompt-02-Orchestrator-Generation-QA-Repair-Loop-and-Recovery.md)
- Words: 1,467
- Characters: 10,801
- SHA-256: `6b46bdf248a41c00b3d1f878209419b291d70d700cba4596205a3da3bfde726b`

### [`Prompt-03-Production-Hardening-Migration-Release-and-Operations.md`](./prompts/Prompt-03-Production-Hardening-Migration-Release-and-Operations.md)
- Words: 1,690
- Characters: 12,389
- SHA-256: `56c762fd27eef3ed414c93a1535e46dc249ced9efd4a8d5477c1711852cd7380`

## Structural checks

- [x] T01→T09 integration architecture documented.
- [x] ProjectRun/ArtifactRegistry/GenerationRun/ReleaseReport schemas exist.
- [x] Generic handoff + manual transfer fallback exist.
- [x] Targeted stale propagation documented.
- [x] Closed-loop Generation→QA→Optimizer→Generation exists.
- [x] Every new generation requires new QA.
- [x] 9:16 end-to-end regression documented.
- [x] 4000-character hard boundary documented.
- [x] No raw prompt truncation.
- [x] No invented runtime API fields/methods.
- [x] Migration/version compatibility documented.
- [x] Release/rollback/incident/operations runbooks exist.
- [x] Acceptance/regression/adversarial/contract/E2E tests exist.

All JSON files parsed successfully.

# Pack 11 — Final Integration & Production Orchestrator

**Version:** 1.0.0  
**Scope:** Integrate T01→T09 into one production application/workflow.  
**Primary artifacts:** `ProjectRun.json`, `ArtifactRegistry.json`, `GenerationRun.json`, `ReleaseReport.json`

## Đây là Pack gì?

Pack 11 không tạo thêm một “director” mới. Nó là lớp tích hợp cuối cùng để biến toàn bộ chuỗi tool thành một hệ thống chạy được, có trạng thái, version, handoff, audit và closed-loop QA.

Pipeline:

T01 Asset Cleaner
→ T02 Product DNA
→ T03 Creative Director
→ T04 Camera Director
→ T05 Motion Director
→ T06 Environment Director
→ T07 Cinematic Director
→ Generation
→ T08 QA Vision
→ T09 Prompt Optimizer
→ Generation mới
→ T08 QA lại
→ PASS
→ Release

## Mục tiêu

- Một app duy nhất có thể điều phối toàn pipeline.
- Mỗi tool vẫn một responsibility.
- Không dùng một context/prompt khổng lồ làm “shared memory”.
- JSON artifact là contract chính.
- Mọi artifact có ID/version/hash/source refs.
- Thay đổi upstream làm downstream stale.
- Mỗi generation gắn với exact prompt hash + source artifacts.
- QA PASS không được tái sử dụng cho generation khác.
- Prompt cuối luôn <= 4000 chars.
- 9:16 hard constraint không được rơi về 16:9.
- Manual import/export fallback phải tồn tại nếu runtime không hỗ trợ native inter-tool wiring.
- Không invent Google Flow API.
- Tool Maker phải inspect code/runtime/types trước khi tích hợp.
- Production release phải có acceptance/regression/adversarial/contract checks.

## 3 prompt Tool Maker

1. [`Prompt-01-Shared-Foundation-Artifact-Registry-App-Shell-and-Handoffs.md`](./prompts/Prompt-01-Shared-Foundation-Artifact-Registry-App-Shell-and-Handoffs.md)
2. [`Prompt-02-Orchestrator-Generation-QA-Repair-Loop-and-Recovery.md`](./prompts/Prompt-02-Orchestrator-Generation-QA-Repair-Loop-and-Recovery.md)
3. [`Prompt-03-Production-Hardening-Migration-Release-and-Operations.md`](./prompts/Prompt-03-Production-Hardening-Migration-Release-and-Operations.md)

## Definition of Done

- T01→T09 đều có route/state trong app.
- Artifact registry hoạt động.
- Handoff validate trước khi chuyển tool.
- Stale propagation hoạt động.
- Generation run traceable.
- T08/T09 closed loop hoạt động.
- Manual JSON import/export fallback hoạt động.
- 9:16 regression protected.
- Prompt 4000-char regression protected.
- No unsupported API invention.
- Release report + production checklist hoàn chỉnh.

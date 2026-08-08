# 11 — QA/Repair Closed Loop

Generation succeeds
→ create T08 QA Report
→ PASS: release candidate
→ FAIL: T09 consumes QA
→ compile repaired prompt
→ new GenerationRun
→ new T08 QA.

Never overwrite the failed run or reuse its QA PASS state.

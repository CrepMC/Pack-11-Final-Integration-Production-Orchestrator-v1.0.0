# Acceptance Tests

1. New project creates registry.
2. T01→T02 handoff validates.
3. Each T02→T07 stage routes correctly.
4. Locked artifacts immutable.
5. Upstream change marks dependent artifacts stale.
6. Stale artifact blocks generation.
7. T09 package required for generation.
8. Exact prompt <=4000.
9. GenerationRun stores prompt hash.
10. GenerationRun stores source refs.
11. Generated video routes to T08.
12. QA FAIL routes to T09.
13. T09 new output creates new GenerationRun.
14. QA PASS creates release candidate.
15. New generation never reuses old QA PASS.
16. Manual import/export validates hashes.
17. Unsupported schema major blocks.
18. ReleaseReport only on current PASS lineage.

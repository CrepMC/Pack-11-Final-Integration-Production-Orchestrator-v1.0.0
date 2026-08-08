# End-to-End Tests

## E2E-01 Happy path
T01→T09→Generation→T08 PASS→Release.

## E2E-02 Neckline repair
Generation 1 FAIL → T09 minimal delta → Generation 2 PASS.

## E2E-03 Ratio failure
Requested 9:16 → output 16:9 → QA FAIL → no release.

## E2E-04 Prompt overflow
4043 outgoing chars → block before generation.

## E2E-05 Stale camera
Camera revision after Motion lock → downstream stale → generation blocked.

## E2E-06 Manual fallback
Export/import bundles across all tool stages using hashes.

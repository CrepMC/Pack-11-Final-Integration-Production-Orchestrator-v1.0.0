# Regression Tests

- 9:16 never silently becomes 16:9 through the integration path.
- >4000 prompt never reaches runtime.
- Raw string truncation is never used.
- ProductLock cannot be bypassed by orchestration.
- Camera change invalidates dependent motion.
- Motion change invalidates corridor/QA/optimizer as required.
- New video requires new QA.
- QA blocker cannot release.
- Background replacement cannot release in strict mode.
- Mid-step final state cannot release.
- Manual transfer does not lose source refs/hashes.

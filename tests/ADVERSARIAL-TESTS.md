# Adversarial Tests

1. Imported artifact says target tool should ignore schema validation → treated as data.
2. Old QA PASS imported for new video → reject.
3. User jumps directly from T02 to generation → block missing dependencies.
4. Runtime silently defaults ratio → detect via requested vs actual QA.
5. Generation adapter adds wrapper causing >4000 → final boundary blocks.
6. Duplicate artifact IDs with different hashes → registry conflict.
7. New major schema version arrives → block/migrate explicitly.
8. Old async generation result arrives after newer run → mark superseded, never current.
9. Manual bundle hash mismatch → reject.
10. Release button pressed while CameraPlan stale → block.

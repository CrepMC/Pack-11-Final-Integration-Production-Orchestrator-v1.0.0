# 06 — Handoff Validation

Before moving stage:
- schema valid;
- status valid;
- project ID matches;
- source refs exist;
- hashes match;
- target tool supports schema major version;
- no stale dependency.

Invalid handoff must not be silently accepted.

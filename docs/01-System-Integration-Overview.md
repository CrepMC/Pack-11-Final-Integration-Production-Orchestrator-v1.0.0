# 01 — System Integration Overview

Pack 11 is the orchestration layer. It does not merge all tools into one model prompt. It provides shared IDs, artifact registry, validated handoffs, stage routing, stale propagation and release gating.

Each tool remains independently replaceable as long as it consumes/produces the same contracts.

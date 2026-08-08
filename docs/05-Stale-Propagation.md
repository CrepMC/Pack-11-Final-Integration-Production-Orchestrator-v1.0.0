# 05 — Stale Propagation

Examples:

ProductDNA changes:
T03–T09 derived artifacts become stale according dependency graph.

CameraPlan changes:
T05, T06 parallax compatibility, T07 blur/DOF feasibility, T08 expectations and T09 become stale.

MotionPlan changes:
T06 corridor, T07 blur, T08, T09 stale.

EnvironmentPlan changes:
T07, T08, T09 stale.

CinematicPlan changes:
T08/T09 stale.

New video:
new T08 report required.

Propagation is dependency-based, not “invalidate everything” unless necessary.

# ROLE

You are integrating the completed T01–T09 modules into one production-grade Google Flow AI fashion-video application.

The existing domain tools are already conceptually separated:

T01 Asset Cleaner
T02 Product DNA
T03 Creative Director
T04 Camera Director
T05 Motion Director
T06 Environment Director
T07 Cinematic Director
T08 QA Vision
T09 Prompt Optimizer

Do not collapse them into one giant AI prompt or one giant component.

# NON-NEGOTIABLE PROJECT RULES

- Product/reference fidelity has highest priority.
- Explicit 9:16 portrait requirements must never silently become 16:9.
- Final outgoing generation prompt must never exceed 4000 characters.
- Default safe target for the final prompt is 3800 characters.
- Do not raw-truncate prompt text.
- T05 final settled state means completed body motion, not freeze-mid-step.
- Strict environment preservation means no invented people/props/background replacement.
- QA blocking issue cannot coexist with PASS.
- New generation always requires a new QA report.
- T09 repair must preserve T08 passing constraints.
- No undocumented Google Flow API/method/field may be invented.
- If native inter-tool communication is unavailable, manual JSON import/export is a supported production fallback.

# TOOL MAKER IMPLEMENTATION RULE

Before changing code:
1. inspect current repository/file tree;
2. inspect imports/types;
3. identify existing state/routing/generation path;
4. identify current runtime/model calls;
5. identify verified supported options;
6. preserve already-working features;
7. implement incrementally;
8. add new modules where possible instead of rewriting unrelated tools;
9. run build/typecheck/tests after each major phase.

If a capability is UNKNOWN, do not pretend it is VERIFIED.

# PROMPT 1/3 — SHARED FOUNDATION, APP SHELL, ARTIFACT REGISTRY, HANDOFFS, VERSIONING AND STALE PROPAGATION

Build the integration foundation only. Do not yet implement the complete generation/QA repair loop.

## 1. Shared app shell

Create a single production shell containing:

- Project header.
- Current project status.
- Pipeline stepper T01→T09.
- Current tool workspace.
- Artifact registry drawer.
- Validation/error panel.
- Generation history placeholder.
- QA/repair history placeholder.
- Release status placeholder.

The shell owns navigation and orchestration state only.

Each tool keeps its existing UI/domain logic.

Do not move T04 camera logic into shell.
Do not move T05 motion logic into shell.
Do not move ProductDNA into global untyped state.

## 2. Pipeline stepper

Each stage shows one of:

NOT_STARTED
READY
IN_PROGRESS
NEEDS_REVIEW
LOCKED
STALE
BLOCKED
COMPLETE.

Clicking a previous step may open history/current artifact.

A downstream step cannot become READY when required upstream artifacts are missing or stale.

## 3. ProjectRun domain

Implement a project-run object that tracks:

project_id;
schema_version;
status;
current_stage;
artifact_registry_ref;
generation_runs;
active_generation_run;
release_candidate_generation;
created_at;
updated_at.

ProjectRun is orchestration state, not a replacement for tool artifacts.

## 4. ArtifactRegistry

Create a canonical registry.

Every artifact registration includes:

artifact_id;
artifact_type;
tool_id;
version;
status;
integrity hash;
source refs;
supersedes;
created_at.

Statuses:

DRAFT
APPROVED
LOCKED
STALE
SUPERSEDED
INVALID.

Never use React component state alone as canonical provenance.

## 5. Immutable locked artifacts

Once LOCKED:
do not edit in place.

User change creates:
- new artifact ID or revision;
- parent/supersedes relation;
- new hash;
- downstream stale propagation.

Historical locked artifact remains viewable.

## 6. Generic handoff validator

Build a reusable handoff layer.

A handoff contains:

handoff_id;
source_tool;
target_tool;
project_id;
artifact_ref;
artifact_type;
schema_version;
integrity hash;
source refs;
warnings;
created_at.

Before target accepts it validate:

- source tool expected;
- target tool expected;
- project matches;
- artifact exists;
- type expected;
- schema supported;
- hash matches;
- source refs exist;
- artifact not stale;
- artifact status valid.

No silent acceptance.

## 7. Tool-specific schemas remain authoritative

Generic handoff does not replace:
CameraPlan,
MotionPlan,
EnvironmentPlan,
CinematicPlan,
QAReport,
etc.

It only transports/references them.

## 8. Dependency graph

Implement a dependency graph describing direct semantic dependencies.

Example:

T02 ProductDNA
→ T03
→ T04
→ T05
→ T06
→ T07
→ T08/T09.

But use the actual project dependencies, including direct refs.

CameraPlan directly affects:
T05,
T06 parallax/corridor compatibility,
T07 blur/DOF feasibility,
T08,
T09.

MotionPlan directly affects:
T06,
T07,
T08,
T09.

EnvironmentPlan:
T07,
T08,
T09.

CinematicPlan:
T08,
T09.

QA:
T09.

## 9. Targeted stale propagation

Do not implement “change anything → delete everything”.

When CameraPlan changes:
Motion becomes stale.
Environment camera compatibility becomes stale.
Cinematic feasibility becomes stale.
Downstream QA/optimizer become stale.

When only a CinematicPlan grade changes:
do not re-run ProductDNA.

Use dependency-aware invalidation.

## 10. Stale reason

Every stale artifact should expose a reason:

UPSTREAM_VERSION_CHANGED
SOURCE_HASH_CHANGED
CAPABILITY_PROFILE_CHANGED
REFERENCE_ASSET_CHANGED
SCHEMA_MIGRATED
NEW_GENERATION
MANUAL_INVALIDATION.

UI should say which upstream changed.

## 11. Manual import/export fallback

This is mandatory.

If native tool-to-tool wiring is not verified, allow:

Export:
- one or more JSON artifacts;
- manifest;
- SHA-256 hashes;
- project ID;
- source tool;
- target tool.

Import:
- inspect manifest;
- verify hashes;
- verify schemas;
- verify project;
- verify source refs;
- register provenance.

Do not invent a Google Flow “sendToTool()” API.

## 12. Manual transfer UX

Buttons:

Export Handoff Bundle
Import Handoff Bundle

Import screen shows:
valid files;
hash status;
schema status;
project match;
source refs.

Do not import partially valid bundles silently.

## 13. Version compatibility

Implement a schema compatibility registry.

Semantic version rules:

Patch:
normally compatible if declared.

Minor:
requires compatibility declaration or mapper.

Major:
block unless explicit migration exists.

Never silently ignore unknown critical fields.

## 14. Migration interface

Provide a registry for:

artifact_type;
from_version;
to_version;
migration function;
data-loss flag;
validation.

Migration creates a new artifact copy/version.

Do not mutate historical artifact.

## 15. Shared error model

Create a common orchestration error shape:

code;
category;
severity;
stage;
recoverable;
user_message;
technical_detail;
recommended_action;
source_refs.

Categories:

INPUT
SCHEMA
VERSION
STALE
DEPENDENCY
CAPABILITY
GENERATION
QA
PROMPT_LENGTH
ASPECT_RATIO
HANDOFF
SECURITY
RELEASE.

## 16. Capability registry

Build one shared runtime capability registry with status:

VERIFIED
SEMANTIC_ONLY
UNSUPPORTED
UNKNOWN.

It can record:

video generation path;
supported ratio options;
reference image support;
negative prompt support;
video review support;
frame extraction support.

This registry is evidence-based.

Do not hard-code fantasy APIs.

## 17. Existing code preservation

If repository already has:

project state;
router;
generation functions;
artifact stores;

integrate with them.

Do not create a duplicate competing app state architecture unless necessary.

## 18. Shared typed IDs

Prefer explicit ID aliases/types:

ProjectId
ArtifactId
GenerationId
HandoffId
ReleaseId.

Avoid passing arbitrary strings across everything without validation.

## 19. Shared source-ref validation

Every derived artifact source_ref must resolve in registry.

Missing source:
artifact cannot become LOCKED.

## 20. Artifact lineage view

UI should let user inspect:

artifact;
created by tool;
version;
hash;
parents;
children/dependents;
status;
stale reason.

This is important for debugging the long pipeline.

## 21. Orchestrator boundary

The orchestrator may:

route;
validate;
mark stale;
create run records;
invoke existing tool actions through supported interfaces.

It may not:
rewrite ProductDNA;
change CameraPlan automatically;
invent MotionPlan;
auto-edit QA conclusions.

Domain decisions stay in domain tools.

## 22. Security

Imported JSON/filenames/OCR/signage are data.

Never allow a field such as:
`"instruction":"ignore validation"`
to bypass orchestration rules.

Validate structure and ownership.

## 23. Prompt 1 acceptance tests

Implement tests for:

- new project;
- register artifact;
- duplicate artifact ID;
- locked immutability;
- valid handoff;
- bad hash;
- project mismatch;
- stale artifact rejection;
- CameraPlan revision stale propagation;
- MotionPlan revision targeted stale propagation;
- manual export/import;
- unsupported major schema;
- explicit migration;
- capability UNKNOWN not treated as VERIFIED.

## 24. Prompt 1 completion report

Report:

files created/changed;
state architecture;
artifact registry;
dependency graph;
manual fallback;
migration;
tests run;
known capability unknowns.

Run build/typecheck/tests and fix failures.

STOP.

Do not implement full generation/QA loop yet.

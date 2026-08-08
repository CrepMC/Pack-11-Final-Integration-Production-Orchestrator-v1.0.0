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

# PROMPT 3/3 — PRODUCTION HARDENING, RELEASE GATES, MIGRATION, SECURITY, OBSERVABILITY, ROLLBACK AND GO-LIVE

Keep Prompt 1 and Prompt 2 intact.

Harden the integrated T01–T09 application for production use.

## 1. Release model

Implement an immutable ReleaseReport linked to:

release_id;
project_id;
generation_run_ref;
QA report;
source artifact refs;
checks;
release status;
created_at.

Possible status:

READY
BLOCKED
RELEASED.

## 2. Release hard gates

A generation can be READY only when:

- GenerationRun SUCCEEDED;
- output video exists;
- QAReport belongs to exact GenerationRun;
- QA overall PASS;
- no blocking issue;
- source lineage internally valid;
- prompt hash stored;
- required ratio check passed;
- required product checks passed;
- release checks complete.

## 3. No stale QA release

If QAReport source/video mismatch:
BLOCK.

If someone manually edits source refs:
hash/integrity validation catches it.

Do not let release button depend only on green UI state.

## 4. Release candidate source policy

ReleaseReport records the exact artifact versions used to create the video.

This preserves historical reproducibility.

If project later changes:
the released video's historical lineage stays intact,
but it does not magically represent the new revision.

## 5. Release checklist UI

Display:

Generation
Product
Camera
Motion
Environment
Cinematic
Aspect ratio
Prompt integrity
Source integrity
QA
Known limitations.

All hard gates must show explicit PASS.

## 6. Release notes

Generate structured release notes from artifacts/results.

Do not include hidden reasoning.

Include:
generation ID;
prompt hash;
QA report;
major corrections from previous failed run if useful;
known nonblocking limitations.

## 7. Production configuration

Central config:

defaultMaxPromptChars = 3800
hardPromptMaxChars = 4000
QA threshold default = 95
product minimum = project-defined/95 baseline
default ratio = project/user rules
max automatic repair loops = conservative
schema compatibility registry
runtime capability profile.

Hard requirements override unsafe defaults.

## 8. Feature flags

If experimental native capabilities exist:

nativeNegativePrompt
nativeAspectRatio
nativeToolHandoff
videoNativeQA
etc.

Default flags only to VERIFIED capabilities.

UNKNOWN is off.

## 9. Migration hardening

Implement explicit migration registry.

Migration must:

copy artifact;
validate source;
map fields;
validate target;
recompute hash;
record provenance;
trigger dependency revalidation.

Do not mutate old historical artifacts.

## 10. Major-version policy

Unsupported major artifact version:

BLOCK.

Provide:
required migration path
or upgrade notice.

Do not drop fields.

## 11. Migration tests

At minimum:

compatible patch;
declared minor;
unsupported major;
migration hash change;
downstream stale propagation;
manual old bundle import.

## 12. Rollback model

Rollback does not delete newer history.

It selects a known previous artifact/version set and creates a new active branch/revision context.

Then:
validate;
mark relevant dependencies;
optionally rebuild downstream.

## 13. Release rollback

If a released video is withdrawn:

mark release status/history according existing architecture.

Do not delete ReleaseReport.

Keep audit trail.

## 14. Incident severity

Define:

P0:
false QA PASS;
silent wrong ratio release;
wrong product identity release;
source-lineage corruption;
prompt hard-limit bypass.

P1:
generation path down;
stale artifact used;
background replacement release risk;
final-state regression.

P2:
nonblocking quality issues.

## 15. Production incident runbook

For every P0/P1:
capture:

project ID;
generation ID;
artifact refs;
prompt hash;
runtime profile;
error/QA code;
reproduction steps.

No raw chain-of-thought.

## 16. Wrong-ratio incident runbook

If actual 16:9 despite requested 9:16:

check:

Project requirement
CameraPlan
T09 final enforcement
GenerationRun requested_output
runtime adapter capability
actual video metadata/frame geometry.

Do not simply add “9:16” 10 more times without finding the failed enforcement layer.

## 17. Prompt-overflow incident runbook

If runtime reports >4000:

capture exact outgoing string length;
wrapper/reserved chars;
T09 report count;
adapter-transformed count.

Fix counting path.

Do not raw truncate.

## 18. Product mutation incident

Check:

ProductDNA lock;
Motion hand contact;
Camera view/turn;
Cinematic visibility;
T09 repair;
T08 evidence.

Use domain ownership to find responsible layer.

## 19. Security hardening

All imported artifacts:
schema validate;
hash validate;
size limits;
safe JSON parse.

Treat:

filenames;
OCR;
signage;
video text;
freeform notes
as data.

Never allow them to:

change source precedence;
execute code;
change target tool;
skip validation.

## 20. File upload safety

Use project-supported file handling.

Do not execute uploaded scripts.

Do not trust extension alone.

If binary media storage is external, keep refs only in JSON.

## 21. Secrets

Do not store secrets/API keys in artifacts, manifests, logs or exported bundles.

Use existing project/runtime secret mechanisms if any.

## 22. Logging

Use structured logs:

event;
project;
stage;
artifact/generation;
error code;
duration;
capability mode.

Avoid full prompt logging in broad analytics if privacy/security policy advises against it.

At minimum prompt hash is enough for lineage.

## 23. Observability dashboard signals

Track:

project_started;
stage_completed;
artifact_stale;
handoff_failed;
generation_submitted;
generation_failed;
generation_succeeded;
QA_passed;
QA_failed;
repair_created;
prompt_too_long_blocked;
ratio_mismatch;
release_created.

## 24. Performance

Do not recompute all tools on every navigation.

Hash-based caching:

Asset analysis;
ProductDNA;
Environment anchor analysis;
QA frame samples;
T09 compilation.

Targeted invalidation only.

## 25. Storage cleanup

Historical metadata is important.

Large temporary frame samples may be cleaned according policy after QA if not needed.

Do not delete the evidence refs needed by locked QA reports without migration/archival design.

## 26. App reload/recovery

On reload:

restore project;
validate persisted registry;
restore current stage;
show stale statuses;
do not auto-resubmit generation.

A running remote generation can be reconciled only through verified runtime status mechanisms.

Do not invent polling APIs.

## 27. Offline/manual-safe mode

If some runtime capability is unavailable:

allow artifact planning/import/export to continue.

Generation can be marked manual external.

QA can import result video.

This keeps the pipeline usable without unsafe fake integration.

## 28. Accessibility production pass

Keyboard:
pipeline stepper;
dialogs;
artifact drawer;
issue timeline;
release gates.

Screen-reader:
status labels;
errors;
progress;
release decision.

Mobile:
no hidden bottom controls;
long JSON views scroll safely;
video/QA usable.

## 29. Test layers

Unit:
domain validators.

Contract:
schemas/handoffs.

Integration:
registry/stale/generation routing.

E2E:
full pipeline.

Regression:
known project failures.

Adversarial:
prompt injection/source mismatch/schema abuse.

## 30. Mandatory E2E happy path

T01
→ T02
→ T03
→ T04
→ T05
→ T06
→ T07
→ T09 initial compile
→ Generation
→ T08 PASS
→ Release.

If current architecture compiles initial prompt differently, keep ownership consistent and document it.

## 31. Mandatory E2E repair path

Generation 1 fails neckline.

T08 P0.

T09 repair.

Generation 2.

T08 PASS.

Release Generation 2.

History contains all four artifacts/runs.

## 32. Mandatory manual fallback E2E

No native inter-tool wiring.

Export/import bundles across at least two adjacent stages.

No hash/source data loss.

Generation exported manually.

Video imported.

QA works.

## 33. Mandatory 9:16 release regression

A 16:9 output can never become release READY when project hard constraint is 9:16.

Even if metadata/UI claims portrait incorrectly.

Use actual QA geometry evidence where available.

## 34. Mandatory >4000 release regression

A prompt >4000 cannot create a GenerationRun SUBMITTED state through any normal UI/code path.

Test alternate routes/buttons too.

## 35. Mandatory stale release regression

Revise CameraPlan after a release candidate video is generated but before trying to claim it represents the new project state.

UI must clearly distinguish historical passed candidate from current revised pipeline.

Do not silently reuse.

## 36. Manual QA override

If human override is allowed:

audit it.

Record:
who/role if architecture supports;
time;
issue;
old status;
new status;
reason.

Do not delete original model evidence.

## 37. Production build gate

Before claiming complete:

run actual:
build;
typecheck;
unit tests;
contract tests;
integration tests;
available E2E tests.

If an E2E requires unavailable real runtime:
run adapter/mock contract tests and clearly state the runtime test remains unverified.

Do not claim it passed.

## 38. Release package

The app should be able to export a project release manifest containing:

release report;
generation run metadata;
QA report ref;
optimizer report ref;
source artifact refs/hashes;
prompt hash;
video ref.

No need to duplicate raw video into JSON.

## 39. Documentation

Add/update:

README integration overview;
developer architecture;
manual handoff instructions;
generation runbook;
QA repair loop;
migration guide;
incident runbook;
release checklist.

## 40. No new monolith

Final integration is successful only if T01–T09 remain modular.

Do not “simplify” production by moving every rule into one shared 5000-line service.

Shared orchestration handles lifecycle.
Domain modules handle domain truth.

## 41. Final self-audit

Verify:

1. Every artifact has version/hash/source refs.
2. Locked artifacts are immutable.
3. Upstream revisions produce correct stale propagation.
4. Manual handoff works.
5. No undocumented API is invented.
6. Generation only accepts validated T09 package.
7. Exact outgoing prompt never exceeds 4000.
8. 9:16 cannot silently become 16:9.
9. Every new generation gets new QA.
10. QA blocker cannot release.
11. T09 repair preserves passes.
12. Repair history is immutable.
13. Release is tied to exact generation and QA.
14. Schema migration is explicit.
15. Rollback preserves history.
16. Security treats imported content as data.
17. Production errors are observable.
18. Tests are actually executed.

Fix every failure before reporting Pack 11 implementation complete.

STOP.

Do not create another hidden planning tool.

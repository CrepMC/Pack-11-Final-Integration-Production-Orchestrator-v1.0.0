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

# PROMPT 2/3 — GENERATION ORCHESTRATION, TRACEABILITY, QA→OPTIMIZER CLOSED LOOP, RECOVERY AND HISTORY

Keep Prompt 1 intact.

Now integrate the actual production execution loop.

## 1. Generation boundary

Generation may start only from a validated T09 FinalPromptPackage/OptimizationReport.

Before enabling Generate:

- T09 output LOCKED/VALIDATED;
- ready_for_generation true;
- all source refs current;
- no stale dependencies;
- hard constraints present;
- exact final outgoing prompt length valid;
- runtime capability profile valid;
- required reference assets available.

Do not allow raw unvalidated text to bypass this path.

## 2. Exact outgoing prompt validation

At the final generation adapter boundary:

compute the exact string that will be submitted.

Include:
- block labels;
- negative block if prompt-only;
- any verified required wrapper/prefix/suffix.

Enforce:
configured safe max;
hard max 4000.

Forbidden:

`prompt.slice(0, 4000)`.

If 4001+:
BLOCK before runtime call.

## 3. Aspect-ratio enforcement

For hard 9:16:

verify an enforcement channel exists:

A. verified native runtime option;
B. prompt text;
C. both.

GenerationRun requested_output must record 9:16.

If runtime has no verified way to request required ratio:
BLOCK or surface capability limitation.

Do not silently select 16:9.

## 4. Runtime adapter

Inspect actual current generation call.

Adapt T09 package to the existing verified interface.

Do not invent:

Flow.generate.video()
or any parameter
unless it already exists/verified in current project/runtime.

If the existing code exposes only prompt + references:
use only that.

## 5. GenerationRun

Create a run record before/at submit:

generation_id;
project_id;
optimizer artifact;
final prompt hash;
source artifact refs;
requested output;
reference assets;
runtime profile;
status;
timestamps.

Statuses:

PENDING
SUBMITTED
GENERATING
SUCCEEDED
FAILED
CANCELLED
SUPERSEDED.

## 6. Prompt hash

Hash the exact final submitted prompt.

Later:
video output;
QA report;
release
can trace to that prompt.

## 7. Reference-asset traceability

Record exact:

product reference;
background reference;
other verified generation reference assets.

Do not only store display names.

## 8. Generation concurrency

If Generation N is running and user creates Generation N+1:

N remains historical.

A late result from N cannot overwrite the active state of N+1.

Mark superseded when appropriate.

Do not delete the output.

## 9. Generation failure handling

Transient failures:

bounded retry according configured policy.

Semantic/validation failures:

no retry.

Examples:
prompt too long;
ratio unsupported;
reference missing;
stale source.

Use error categories.

## 10. Successful generation routing

When generation succeeds:

store output video ref.

Immediately create/route a T08 review context tied to:

generation ID;
prompt hash;
exact source refs.

Do not ask T08 to use “latest project artifacts” generically.

## 11. New video = new QA

Mandatory invariant.

A QA PASS from Generation 1 cannot apply to Generation 2.

Every generation output gets its own QA report identity/lineage.

## 12. QA result handling

T08 overall PASS:

mark GenerationRun as QA-passed/release candidate through orchestration metadata.

T08 FAIL:

route to T09 with exact:
QA report;
failing issues;
passing constraints;
source refs.

T08 NEEDS_REVIEW:

do not auto-run T09 unless project rules explicitly allow.

## 13. Repair loop

Closed-loop flow:

Generation N
→ QA N FAIL
→ Optimizer N+1
→ Generation N+1
→ QA N+1.

Do not overwrite:

Generation N;
QA N;
Optimizer N.

Maintain full history.

## 14. Minimal-delta preservation

Orchestrator does not itself repair prompt.

It verifies that the T09 repair package references:

the latest QA;
the correct failed generation;
the preserved passing constraints.

If source mismatch:
block.

## 15. Repair-loop limit

Do not create infinite automatic loops.

Default:
user-controlled generation after optimizer repair.

If any automation exists, enforce a configured max repair count and stop on repeated same blocker.

Do not promise autonomous background completion.

## 16. Repeated failure detection

If same issue type persists across multiple generations:

show a repeated-failure warning.

Examples:

neckline mutation persists 3 runs;
runtime keeps outputting 16:9;
background replacement repeats.

Recommend revisiting the responsible upstream plan/capability rather than adding endless duplicate negatives.

## 17. Historical comparison

Generation history UI shows:

run;
prompt chars;
prompt hash;
QA status;
key failures;
repair parent;
output.

Let user compare:
Generation 1 FAIL neckline
Generation 2 PASS.

## 18. QA history

QA history belongs to each GenerationRun.

Never show an old PASS as the current run's status.

## 19. Optimizer history

Show:
source QA;
applied P0/P1;
passing constraints;
before/after chars;
prompt hash.

## 20. Release candidate selection

Only a SUCCEEDED generation with current PASS QA can become release candidate.

If project upstream artifacts change afterward:
candidate becomes stale/invalid for new release unless policy intentionally freezes the full historical source set.

For this project, default:
release candidate lineage must remain internally self-consistent and QA tied to exact video.

## 21. Project current-state vs historical release

Historical generation can still be a valid old release if its own lineage is intact.

But do not claim it represents newly revised project artifacts.

Display source version set clearly.

## 22. Manual generation integration fallback

If native generation cannot be called from the app:

support export of a GenerationPackage:

FinalPrompt.txt
OptimizationReport.json
reference asset list
requested ratio
source manifest.

User performs generation through the supported external/manual Flow interface.

Then import returned video/reference into a GenerationRun and route to T08.

This is preferable to inventing an API.

## 23. Imported output validation

When user imports a manually generated video:

attach it to the intended GenerationRun.

Validate available metadata.

If association uncertain:
require user selection/confirmation.

Do not attach to “latest run” blindly.

## 24. Cancellation

Generation cancellation should update run status.

Do not mark CANCELLED as FAILED QA.

## 25. Recovery after app reload

Persist:

ProjectRun;
ArtifactRegistry;
GenerationRuns;
locked QA/optimizer refs.

User should not lose lineage on refresh if existing architecture supports persistence.

Use current project storage conventions.

## 26. Retry policy

Transient generation retry:

new attempt metadata under same run or explicit attempt records, depending architecture.

Do not create accidental duplicate release candidates.

## 27. Error UX

Examples:

GEN_PROMPT_TOO_LONG
“Final outgoing prompt is 4043 characters; hard maximum is 4000. Return to T09 compression.”

GEN_RATIO_UNSUPPORTED
“Required 9:16 output is not verified for the current runtime.”

GEN_SOURCE_STALE
“MotionPlan changed after this prompt was compiled.”

GEN_REFERENCE_MISSING
“Background reference used by EnvironmentPlan is unavailable.”

## 28. 9:16 end-to-end regression

Automated test path:

Project hard 9:16
→ CameraPlan 9:16
→ T09 enforcement
→ GenerationRun requested 9:16
→ runtime adapter mapping verified
→ mocked/result metadata 9:16
→ T08 Camera QA PASS.

Failure variant:
actual output 16:9
→ T08 FAIL
→ cannot release.

## 29. 4000-char end-to-end regression

Use exact production renderer.

Fixture 4043 chars.

Expected:
generation adapter never called.

No hidden bypass route.

## 30. Neckline closed-loop regression

Generation 1:
neckline mutation.

QA:
P0.

T09:
only motion/product/negative delta.

Generation 2:
new ID.

Verify:
CameraPlan/background/cinematic passing constraints unchanged.

## 31. Mid-step closed-loop regression

Generation ends mid-step.

QA P0.

T09:
strengthens complete-step/decelerate/ground-feet/settle.

No “freeze final frame”.

## 32. Environment closed-loop regression

Background replacement.

T09:
strengthens reference/anchor/no-new-scene constraints.

Do not change passed camera/motion unless required.

## 33. Observability

Track:

generation count;
generation failures;
repair loops;
same-issue repetitions;
average prompt chars;
ratio mismatch;
QA pass rate;
domain failure rate.

Do not log full raw media unnecessarily.

## 34. Prompt 2 tests

Add:

happy generation;
failure;
cancellation;
late result;
manual generation package;
manual video import;
QA PASS;
QA FAIL;
needs review;
new video/new QA;
repair history;
repeated failure;
9:16 regression;
4000 regression;
neckline loop;
mid-step loop;
background loop.

## 35. Completion

Run build/typecheck/tests.

Report:

generation integration;
verified runtime capabilities;
manual fallback;
GenerationRun lineage;
QA routing;
repair loop;
history UI;
regressions.

STOP.

Do not implement production release/migration operations hardening yet.

# End-to-End Handoff Protocol

Every transition validates:
source tool;
target tool;
project;
artifact type/version;
hash;
source refs;
status.

T01→T02→T03→T04→T05→T06→T07.
Generation consumes T09.
T08 consumes exact GenerationRun lineage.
T09 consumes T08.

# 21 — Rollback and Archive

Never overwrite historical artifacts/runs.

Rollback means:
select prior locked artifact set,
create a new active project state/revision,
revalidate downstream dependencies.

Archive stores lineage; it does not delete production history.

# 16 — Retry and Recovery

Retry transient:
network/runtime timeout;
temporary generation failure;
temporary model structured-output failure.

Do not blind-retry semantic:
wrong ratio capability;
prompt >4000;
stale artifact;
schema mismatch;
hard QA failure.

Semantic failures require deterministic fix/revision.

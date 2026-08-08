# 04 — Project State and Stages

Project state should reflect the real pipeline stage.

Downstream actions are disabled when required upstream artifacts are missing/stale.

The UI may allow navigating backward, but a changed upstream artifact invalidates affected downstream artifacts.

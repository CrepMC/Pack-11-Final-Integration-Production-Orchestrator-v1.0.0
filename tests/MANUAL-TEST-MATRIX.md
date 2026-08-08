# Manual Test Matrix

| Flow | Expected |
|---|---|
| happy path | release |
| QA fail | repair loop |
| 16:9 | fail |
| >4000 | blocked |
| stale artifact | blocked |
| manual handoff | works |
| old QA/new video | rejected |
| unsupported schema | migration/block |

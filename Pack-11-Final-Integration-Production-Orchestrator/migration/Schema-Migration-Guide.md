# Schema Migration Guide

1. Detect schema version.
2. Check supported migration path.
3. Copy artifact; never mutate original historical file.
4. Map fields deterministically.
5. Recompute hash.
6. Validate target schema.
7. Mark source superseded only when appropriate.
8. Revalidate downstream artifacts.

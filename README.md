# gha-guards

Reusable GitHub Actions guard workflows shared across repos.

## node-deprecation

Fails a push/PR if any action used in the caller's `.github/workflows/` runs
on a deprecated Node.js runtime (node12/node16/node20). Instead of a
hardcoded deny-list of action versions, it resolves each `uses:` spec's
`action.yml` at its pinned ref and reads the actual `runs.using` runtime —
so it stays correct as actions release new majors. Composite and Docker
actions pass; local (`./`) and `docker://` specs are skipped.

Add to any repo as `.github/workflows/node-guard.yml`:

```yaml
name: node-guard
on:
  push:
  pull_request:

jobs:
  node-guard:
    uses: ismayc/gha-guards/.github/workflows/node-deprecation.yml@main
```

When GitHub deprecates the next Node runtime, add it to `DEPRECATED` in
`node-deprecation.yml` here — every caller repo picks it up automatically.

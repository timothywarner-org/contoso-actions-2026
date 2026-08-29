# contoso-actions-2026

**This is a fictional Contoso sample.** It was built to demonstrate GitHub Actions patterns for a
training course. It is not production code, it ships no product, and Contoso is not a real company.

## What is in here

Two workflow files, meant to be read rather than run.

| File | What it demonstrates |
| --- | --- |
| `.github/workflows/release.yml` | Typed `workflow_dispatch` inputs, least-privilege `permissions`, a matrix that generates jobs, SHA-pinned third-party actions, untrusted event data handled through `env:`, and a job summary written to `GITHUB_STEP_SUMMARY` |
| `.github/workflows/reusable-build.yml` | A `workflow_call` contract that declares its inputs, secrets, and outputs explicitly |
| `.github/actions/setup-toolchain/action.yml` | A composite action that packages repeated setup steps into one step |

## Patterns worth copying

- **Every third-party `uses:` is pinned to a full 40-character commit SHA**, with the human-readable
  release tag in a trailing comment. The tag tells you what you meant. The SHA is what actually runs.
- **The workflow default is `permissions: contents: read`.** Only the `deploy` job elevates, and it
  elevates to exactly one thing: `id-token: write`.
- **`id-token: write` is declared and never used.** Requesting an OIDC token grants no cloud access
  by itself. The trust policy on the cloud side decides that. The permission is the request, not the
  grant.
- **Event-controlled values reach shell scripts through `env:`**, never through direct expression
  substitution into a `run:` block. A pull request title is data, not code.

## Running it

The `Release` workflow is triggered manually from the Actions tab. Every input has a safe default
and `dry_run` defaults to `true`, so a run builds and reports without publishing anything.

## License

MIT. See `LICENSE`.

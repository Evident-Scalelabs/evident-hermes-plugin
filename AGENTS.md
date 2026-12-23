# Evident evidence plugin

A standalone Hermes plugin (`evident-evidence`): anonymous website reviews with highlighted
evidence. Users install it from this repository with `hermes plugins install`, so what is on
`main` ships.

Start with the [technical reference](docs/REFERENCE.md): setup, limits, privacy and the checks.
[README](README.md) is the user-facing overview, [plugin.yaml](plugin.yaml) owns tools and
defaults, and `skills/` is what a running agent reads.

## Work and verify

Task-owned worktree from fetched `origin/main`, then a PR to `main`. There is no CI here.
Run `python -m unittest discover -s tests -p 'test_*.py' -v` once before merging a code change.
The integration fixtures are listed under [checks](docs/REFERENCE.md#reproduce-the-checks).
Docs-only changes need a link check and `git diff --check`.

No sign-ins, purchases or form submissions in a review. Keep the private Evident factor
registry, weights and evaluation method out of this public-facing plugin.

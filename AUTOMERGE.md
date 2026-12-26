# Automerge

Mergify merges a pull request to `main` once the `test` job of `ci` (the per-change gate) has passed (see `.github/mergify.yml`). Draft PRs never merge; merge conflicts block. Until 2026-12-26 the gate produced no runs and an owner's PR merged on sight; that rule is gone now that the gate runs.

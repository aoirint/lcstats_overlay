# Agent Instructions

Repository-local Agent Skills are deployed to `.agents/skills/` by
[APM](https://github.com/microsoft/apm). Do not edit that generated directory
directly.

## APM-managed Skills

- Keep this unpublished APM project at `version: 0.0.0` until its distribution
  and versioning design is explicitly decided.
- Use APM CLI 0.35.0 for lock operations.
- A maintainer may explicitly waive the normal seven-day wait for a directly
  selected `aoirint/skills` main commit. Record the waiver and exact
  full commit SHA in the pull request.
- That waiver applies only to the direct `aoirint/skills` commit selection. It
  does not cover dependencies of `aoirint/skills`; review those dependencies
  and enforce their cooldown independently.
- To update Skills, review source and license changes, update the full commit
  pins in `apm.yml`, and preserve exact owned outputs before rebuilding the
  ledger with APM 0.35.0. Complete and review the ledger with `apm install`,
  verify with `apm install --frozen` and `apm audit --ci`, then commit the manifest,
  lockfile, notices, and generated `.agents/skills/` changes together.

## Documentation

Use the [documentation index](docs/README.md) to find the owning guide or
maintenance procedure. Run the [Markdown check](docs/operations/maintain-dependencies.md#check-markdown)
after editing documentation.

## Pull Request Merges

- Merge pull requests with squash merge.
- Set the squash commit title to `<pull request title> (#<number>)`, including
  the pull request number.

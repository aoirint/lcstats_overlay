# Agent Instructions

Repository-local Agent Skills are deployed to `.agents/skills/` by
[APM](https://github.com/microsoft/apm). Do not edit that generated directory
directly.

## APM-managed Skills

- Keep this unpublished APM project at `version: 0.0.0` until its distribution
  and versioning design is explicitly decided.
- For lock operations, use the APM CLI pinned in
  [repository source checks](.github/actions/check-repository-source/action.yml).
- Record a direct Skill cooldown exception once, immediately above its `ref:`
  in `apm.yml`. Review and enforce dependency cooldowns independently.
- To update Skills, review source and license changes, update the full commit
  pins in `apm.yml`, and preserve exact owned outputs before rebuilding the
  ledger with the pinned CLI. Complete and review it with `apm install --no-frozen`,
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

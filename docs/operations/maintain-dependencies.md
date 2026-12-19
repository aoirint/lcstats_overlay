# Maintain dependencies

This overlay uses browser JavaScript and the managed Apps Script runtime;
there is no npm application dependency graph or repository-pinned JavaScript
runtime.

Apply the seven-day cooldown when updating workflow dependencies. Preserve
immutable action pins and update their version comments together.
Use the APM CLI pinned in the
[repository source checks](../../.github/actions/check-repository-source/action.yml)
for shared Skill updates. See the
[APM manifest](../../apm.yml), [lockfile](../../apm.lock.yaml), and
[third-party notices](../../THIRD_PARTY_NOTICES.md).
These dependency updates do not redeploy Apps Script or change the OBS source.

## Check Markdown

Use pnpm 11 or newer. Keep the exact package pin and all fail-closed cooldown
settings when reproducing the Markdown check locally:

```shell
pnpm \
  --config.minimumReleaseAge=10080 \
  --config.minimumReleaseAgeStrict=true \
  --config.minimumReleaseAgeIgnoreMissingTime=false \
  --config.minimumReleaseAgeExclude= \
  dlx markdownlint-cli2@0.22.0 \
  --config .markdownlint-cli2.yaml \
  '**/*.md'
```

Add `--fix` after the package version to apply supported automatic fixes, then
run the normal command again. Some rules, including prose line length, still
require a meaning-preserving manual edit.

# renovate-config

The shared [Renovate](https://docs.renovatebot.com/) preset for EchoZuluPapa
repositories (`default.json`).

## Using it

Pin a release in the repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>EchoZuluPapa/renovate-config#v1.0.0"]
}
```

Releases are listed under [Releases](../../releases). There is no moving `v1`
tag: repositories move to a new release by changing the pinned version.

## Changing the preset

Any PR that changes `default.json` needs, before it can merge (required check
`version-label`):

- **exactly one** version label:
  - `major`: breaking change (e.g. removes or narrows a setting repos rely on)
  - `minor`: new behaviour that existing repos can take without changes
  - `patch`: fix
- **a PR description**: it becomes the release notes
- a `default.json` that passes `renovate-config-validator --strict`

When it merges, the `Release` workflow bumps the latest `vX.Y.Z` tag
accordingly, creates an annotated tag on the merge commit and publishes a
GitHub Release with the PR description as notes. PRs that don't change
`default.json` need no label and create no release.
\nQuestions or changes: open a PR.

# Dependabot automerge

[`dependabot-automerge.yml`](../.github/workflows/dependabot-automerge.yml)
lets a Dependabot pull request merge itself once the repository's required
checks pass. The checks are the gate; the workflow only switches GitHub's
auto-merge on.

## What merges itself

| Update | Merges itself |
|---|---|
| patch or minor version | yes |
| update without a version (digest, commit) | yes |
| major version | no |
| a pin of a workflow in `grxgo/.github` | no |

Pins of the shared workflows move by hand. The pin of `release-chart.yml` is
the identity the cluster verifies chart signatures against, and it only moves
for all callers at once.

## Requirements in the calling repository

- "Allow auto-merge" is on, and the ruleset for `main` requires the checks
  that must pass. Without required checks a pull request merges at once.
- The GitHub App `grxgo-dependabot-automerge` is installed on the repository,
  with read and write access to contents, pull requests and workflows.
- The organisation's Dependabot secrets `DEPENDABOT_AUTOMERGE_APP_ID` and
  `DEPENDABOT_AUTOMERGE_APP_PRIVATE_KEY` are visible to the repository.
  Workflows started by Dependabot read Dependabot secrets, not Actions
  secrets.

The merge is made as the app, not with `GITHUB_TOKEN`: a merge by
`GITHUB_TOKEN` does not start the release pipeline on `main`.

A pull request that already has auto-merge switched on is left alone. A commit
someone else pushes onto it starts the workflow with Actions secrets, and the
app's credentials are not among them.

## Caller

```yaml
name: Dependabot automerge

on:
  pull_request:
    branches: [ main ]

permissions:
  contents: read

jobs:
  automerge:
    permissions:
      contents: read
      pull-requests: read
    uses: grxgo/.github/.github/workflows/dependabot-automerge.yml@<commit> # main
    secrets:
      DEPENDABOT_AUTOMERGE_APP_ID: ${{ secrets.DEPENDABOT_AUTOMERGE_APP_ID }}
      DEPENDABOT_AUTOMERGE_APP_PRIVATE_KEY: ${{ secrets.DEPENDABOT_AUTOMERGE_APP_PRIVATE_KEY }}
```

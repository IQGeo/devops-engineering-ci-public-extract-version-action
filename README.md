# devops-engineering-ci-public-extract-version-action
Reusable composite action to extract version from tag used to run build. Will also define the list of tags to pass downstream for retagging based on the build version.

## Tagging rules

| Strategy | Trigger | Primary tag | Extra tags |
|---|---|---|---|
| `final` | git tag `vX.Y.Z.final` | `X.Y.Z` | `X.Y`; `X` and `latest` if newer than or equal to the latest release in the registry |
| `pre-release` | git tag `vX.Y.alphaN`, `vX.Y.betaN`, `vX.Y.rcN` | `X.Y.alphaN` etc. | `pre-release` if `X.Y` is newer than the latest release in the registry |
| `patch-rc` | git tag `vX.Y.Z.rcN` | `X.Y.Z.rcN` | none |
| `patch` | PR from branch `patch/vXY/TICKET` | `X.Y.TICKET` | none |
| `unknown` | anything else | raw ref name | none |

Every build also gets a unique `<primary tag>-<YYYYMMDD>.<run number>` build ID tag.

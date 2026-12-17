# devops-engineering-ci-public-extract-version-action
Reusable composite action to extract version from tag used to run build. Will also define the list of tags to pass downstream for retagging based on the build version.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ref_name` | yes | `github.ref_name` | Git ref name used to pick the tagging strategy |
| `registry_username` / `registry_password` | yes | | Credentials used to list existing tags in the registry |
| `acr` | no | | Azure container registry name |
| `module` / `image_reference` | no | | Image used to look up the latest released tag |
| `engineering_prefix` | no | `devops_sandbox_engineering` | Registry project prefix |
| `pr_version` | no | empty | Product `major.minor` version (e.g. `7.6`) prefixed to `pr` strategy tags. Must match `^[0-9]+\.[0-9]+$` when set |

## Tagging rules

| Strategy | Trigger | Primary tag | Extra tags |
|---|---|---|---|
| `final` | git tag `vX.Y.Z.final` | `X.Y.Z` | `X.Y`; `X` and `latest` if newer than or equal to the latest release in the registry |
| `pre-release` | git tag `vX.Y.alphaN`, `vX.Y.betaN`, `vX.Y.rcN` | `X.Y.alphaN` etc. | `pre-release` if `X.Y` is newer than the latest release in the registry |
| `patch-rc` | git tag `vX.Y.Z.rcN` | `X.Y.Z.rcN` | none |
| `patch` | PR from branch `patch/vXY/TICKET` | `X.Y.TICKET` | none |
| `pr` | `pull_request` event from any branch not starting with `patch/` | `<pr_version>.<ticket>` (e.g. `7.6.PLAT-123`), or `<ticket>` without `pr_version` | none |
| `unknown` | anything else | raw ref name | none |

Every build also gets a unique `<primary tag>-<YYYYMMDD>.<run number>` build ID tag.

For the `pr` strategy the ticket is taken from the branch name (`feat/PLAT-123` or
`story/PLAT-123-desc` give `PLAT-123`), falling back to `pr-<PR number>` (e.g. `7.6.pr-1234`).
`major_version`, `minor_version` and `shortened_version` are derived from `pr_version` (e.g. `7`,
`6`, `v76`). Without it, major/minor are empty and `shortened_version` is `v` (no language pack
matches). `is_release` is `false` and `namespace` is empty. Patch
branches always use the `patch` strategy, even when `pr_version` is passed.

## Example

```yaml
- name: Read product version
  id: product
  run: echo "version=$(sed -n 's/^version = "\([0-9]\+\.[0-9]\+\).*/\1/p' WebApps/pyproject.toml)" >> "$GITHUB_OUTPUT"

- name: Extract version
  id: version
  uses: IQGeo/devops-engineering-ci-public-extract-version-action@main
  with:
    ref_name: ${{ github.ref_name }}
    acr: ${{ vars.ACR }}
    module: platform
    registry_username: ${{ secrets.REGISTRY_USERNAME }}
    registry_password: ${{ secrets.REGISTRY_PASSWORD }}
    # Optional: prefixes pr strategy tags (pull requests from non-patch branches)
    pr_version: ${{ steps.product.outputs.version }}
```

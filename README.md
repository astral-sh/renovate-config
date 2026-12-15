# renovate-config

Org-wide Renovate presets for Astral.

Both the shared GitHub Actions and workflow tool updates below use custom regex managers. If your repository restricts [`enabledManagers`](https://docs.renovatebot.com/configuration-options/#enabledmanagers), include `"custom.regex"` in that list. Your repository's list replaces any inherited values, so the preset cannot add it for you.

## Shared actions and reusable workflows

For `astral-sh/github-actions`, keep the full `YYYY.MM.DD.N` release tag in a comment after the commit SHA. The last number distinguishes releases made on the same day.

```yaml
- uses: astral-sh/github-actions/rust-workspace-cache@114670ce49a10b432d3fc6282dd9fcc5cfec6643 # 2026.12.14.0
```

Renovate's built-in GitHub Actions manager drops the last number when reading the comment. The custom manager reads all four parts and updates the SHA and comment together. It can also pin a bare release tag to its SHA. References pinned to a SHA without a version comment are left alone.

## Workflow tool versions and checksums

The preset includes a custom regex manager for annotated tool versions in `.github/workflows/*.yml` and `.yaml` files. It can update a version and its release-asset checksum together, using Renovate's [`github-release-attachments` datasource](https://docs.renovatebot.com/modules/datasource/github-release-attachments/).

For example, to update uv and its checksum in an `astral-sh/setup-uv` step:

```yaml
with:
  # renovate: datasource=github-release-attachments depName=astral-sh/uv
  version: "0.13.5"
  checksum: "f68d291c75783122dad58ab77def0e13f3233f358731db5d6d7e8715603b928f"
```

Keep the annotation, double-quoted version, and double-quoted checksum on consecutive lines in that order. The example checksum is for uv's `x86_64-unknown-linux-gnu` archive; use the correct checksum for your runner. Renovate uses the existing checksum to identify the release asset whose checksum it should update.

The preset disables Renovate's built-in updater for uv version inputs in workflow files because it leaves checksums unchanged. Annotate every uv version pin that Renovate should update; unannotated uv inputs will no longer receive updates from the built-in manager. The custom manager must also be enabled. Updates to the `astral-sh/setup-uv` action itself remain enabled.

Also remove or exclude any other custom managers that update the same version pins independently.

For tools without a checksum, omit the `checksum` line and use an appropriate datasource such as `github-releases`. For tools other than uv, disable any overlapping built-in updates in your repository's configuration.

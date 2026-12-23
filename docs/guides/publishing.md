# Publishing a package

Packages in `packages/<name>/` are published as `@haco-studio/<name>` to GitHub Packages when a release PR is merged. The release workflows are [colophon](https://github.com/x7c1/colophon)'s; nothing is published by hand.

All packages share one version, the version of the repository's release.

## Releasing

1. Every push to `main` opens or refreshes a draft PR titled `Release v<next>`. It writes the version into every package and lists the changes.
2. Choose the version by editing the title. After a pre-release the default is the next pre-release (`0.1.0-next.1` → `0.1.0-next.2`), otherwise the next patch.
   - `Release v0.1.1-next.0` starts a pre-release, for a version a consuming project needs to try first
   - `Release v0.1.0` settles `0.1.0-next.N`
3. Write the release summary in the PR body, above the `<!-- changelog:auto -->` marker, and delete the `<!-- release-summary:todo -->` comment.
4. Mark the PR ready for review, and squash-merge it when the checks pass. A push to `main` or a title edit in between turns it back into a draft.

When CI passes on the merge commit, the [Release workflow](../../.github/workflows/release.yml) builds and publishes the packages, tags the commit `v<version>`, and publishes the GitHub Release. If it fails partway, re-run the failed jobs: a package that is already published is skipped.

A published version cannot be replaced. To correct one, release the next version.

## Dist-tags

- A pre-release version (`0.1.0-next.2`) is published under the dist-tag `next`.
- Any other version is published under `latest`.

A plain `npm install @haco-studio/<name>` resolves `latest`, so a consuming project installs a pre-release with `npm install @haco-studio/<name>@next` or by its exact version.

## First publication

After a package's first publish, check its visibility in the package settings on GitHub. A new package can start out private; others can install it only once it is public.

## Repository settings

- Settings › Actions › General: allow GitHub Actions to create pull requests. The release PR is opened with `GITHUB_TOKEN`
- `validate / release-pr` is a required check of `main`, next to `all-green`

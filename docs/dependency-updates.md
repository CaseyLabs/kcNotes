# Dependency Update Guide

Self-hosted Renovate opens every dependency update pull request for this
repository. Dependabot alerts stay on for detection only; Renovate reads them and
opens vulnerability-fix PRs. Dependabot version updates are not used.

## What Renovate Updates

Renovate is configured in `.github/renovate.json` and runs through
`make renovate` from `.github/workflows/renovate.yml`.

- `custom.regex`: image and tool selectors in `config/project.cfg`, plus the npm
  selector for the vendored HTMX browser asset
- `gomod`: Go modules in `src/go.mod` (with `go mod tidy`)
- `npm`: Tailwind build packages in `src/package.json`
- `github-actions`: SHA-pinned actions in `.github/workflows/`
- `dockerfile`: fallback base images in `Dockerfile` (the locked images come
  from `config/project.cfg`)

Each manager gets one grouped PR.

## When PRs Open

- The workflow runs daily, so vulnerability fixes and rebases happen promptly.
- Routine updates are only created on Mondays (UTC), and only after a release
  has been public for 7 days (`minimumReleaseAge`).
  - This cooldown gives yanks, malicious releases, and incident reports time to
    surface before adoption.
  - `internalChecksFilter: strict` and `prCreation: not-pending` keep a PR from
    opening until the cooldown check passes.
- Vulnerability-fix PRs skip the schedule and cooldown.

## Auto-Merge Flow

1. Renovate opens or updates a PR and enables GitHub native auto-merge
   (`platformAutomerge`, squash merge).
2. The `default-branch-protection` ruleset requires the `test-code` and
   `scan-repo` checks, with the branch up to date with `main`.
3. When both checks pass, GitHub merges the PR. No human approval is needed.
4. When a check fails, the PR stays open for a maintainer to review and fix.

Vulnerability-fix PRs follow the same flow.

## Releases Stay Manual

Merging a dependency PR never publishes a release. `build.yml` only runs when a
maintainer pushes a `v*` tag. The `release-tag-protection` ruleset blocks
updating or deleting existing `v*` tags.

## Lock Refresh

For `custom.regex` updates, Renovate is allowed to run:

```sh
sh scripts/update.sh config/project.cfg
sh scripts/vendor-assets.sh config/project.cfg
```

Those commands refresh immutable locks in `config/lockfile.cfg`, sync related
generated references, refresh `src/package-lock.json`, and copy the pinned HTMX
asset into `src/web/static/js/vendor/`. Keeping selectors and generated outputs
together makes dependency changes easier to review.

## GitHub App Token

The Renovate workflow mints a short-lived GitHub App token instead of using a
broad personal access token. The app needs these repository permissions:

- `contents`, `pull-requests`, `checks`, `statuses`: write (open PRs, report
  status, enable auto-merge)
- `workflows`: write (update pinned actions in `.github/workflows/`)
- `vulnerability-alerts`: read (open vulnerability-fix PRs)
- `administration`, `metadata`: read

If the app is missing a permission, add it in the app's settings and accept the
updated permissions on its installation; otherwise the token step fails.

To disable self-hosted Renovate, set this in `config/project.cfg`:

```sh
DEV_SCAN_ENABLE_RENOVATE=false
```

## Review Expectations

Auto-merge relies on the required checks. When a dependency PR stays open, or
when reviewing merged updates:

- confirm the version selector changed for the intended dependency
- confirm `config/lockfile.cfg` changed when a locked image was updated
- confirm vendored browser assets changed when their npm selector changed
- keep full-SHA action pins and reviewed tag comments intact
- pay extra attention to updates for build, release, scan, and credentialed
  workflow tools

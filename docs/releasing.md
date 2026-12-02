---
title: Releasing
weight: 6
---

## Set up each generated crate

The configurator creates `.github/workflows/release.yml` for `{{crate_name}}`. The skeleton only contains a `.stub` template and must not be published.

1. If the crate does not exist on crates.io, make an explicitly authorized initial manual publication with a crates.io API token. Trusted publishing cannot create a new crate. The workflow also requires an existing stable registry version.
2. In `{{crate_name}}`'s crates.io settings, add a GitHub trusted publisher with repository owner `{{owner}}`, repository name `{{repository}}`, workflow filename `release.yml`, and environment `release`. Use the actual generated repository, not the skeleton repository. Every generated crate needs its own trusted publisher.
3. In `{{owner}}/{{repository}}`, create a protected GitHub environment named `release`. Require a trusted maintainer's review, disable administrator bypass, and use a custom deployment policy allowing only tags matching `v*`, not branches. For Spatie packages, use reviewer `freekmurze` and allow self-review. Environment protections are not copied when creating a repository from a template.
4. Require green CI on `main` and review the package contents with `cargo package --list`. Keep Cargo.lock committed. If the manifest has `publish = false`, leave it disabled until publication is explicitly authorized, then remove it before the initial publication.

No long-lived registry token is needed in GitHub Actions. Only the publish job has `id-token: write`; `rust-lang/crates-io-auth-action@v1` exchanges OIDC credentials for a short-lived crates.io token after validation, tests and a dry run succeed.

The job also uses `actions: read` to verify the environment through GitHub's API before authentication. It requires a reviewer, administrator bypass disabled, and exactly one custom deployment policy, a tag rule named `v*`. Missing protections, extra branch or tag rules, and API access failures stop the release. If your credential cannot create these protections, an administrator must configure them manually or provide a credential with Environments: write access. Do not release until setup is complete; the workflow does not create protections for you.

## Release a patch

After release authorization, update Cargo.toml, Cargo.lock and CHANGELOG.md, run the documented checks, and merge to `main`. Tag that reviewed commit with `v` followed by its exact manifest version, then push the tag and approve the protected environment deployment.

The workflow permits only the next stable patch of the highest stable version returned by crates.io, including yanked versions. For example, after `1.4.8`, only `v1.4.9` is allowed. It rejects major or minor bumps, skipped or repeated patches, prereleases, build metadata, tag/manifest mismatches and commits outside `main` before authentication or publication. Registry lookup failures, missing crates and crates without stable versions also stop the workflow. There is no manual dispatch trigger.

Major and minor releases need a separately reviewed and authorized release process; this workflow will not publish them.

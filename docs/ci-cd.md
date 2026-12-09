# CI/CD

GitHub Actions builds and tests on pushes and pull requests. Publishing a GitHub release triggers package publication and attaches standalone executables to the release.

## Workflows

<div class="wt-reference" markdown>

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `ci.yml` | Push and pull request to any branch | Installs dependencies, builds, and runs Vitest on Node 22 and 24 |
| `release.yml` | Published GitHub release | Publishes to npm and GitHub Packages and uploads standalone executables for Windows, Linux, and macOS |
| `docs.yml` | Push to `main` or `master` affecting docs, or manual dispatch | Builds and deploys the MkDocs site |
| `docs-lint.yml` | Pull request affecting docs or config | Runs the shared docs lint and strict build |

</div>

## Release process

Publishing a GitHub release triggers `release.yml`. The workflow checks that the release tag matches the version in `package.json`, installs dependencies, builds, runs the test suite, then publishes the package to npm and GitHub Packages.

A separate job uses Bun to bundle the CLI and its runtime into x64 and ARM64 executables for Windows, Linux, and macOS. It uploads all six files to the GitHub release.

The first npm version must use the `NPM_TOKEN` repository secret because npm requires the package to exist before you can configure trusted publishing. After the first version is published, configure npm trusted publishing for this repository and `.github/workflows/release.yml`; later runs use that OpenID Connect connection when `NPM_TOKEN` is absent. GitHub Packages uses the workflow's `GITHUB_TOKEN`.

{{ support() }}

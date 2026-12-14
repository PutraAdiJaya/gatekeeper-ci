# Gatekeeper CI

Drop-in security and code-quality checks for your CI pipeline. One template, language-agnostic
(Node, .NET, Python, Go, Java and more), with ready-to-copy setups for **GitLab**, **GitHub
Actions** and **Bitbucket Pipelines**.

Author: 𝒲𝒾𝒿𝒶𝓎𝒶𝒹𝒾 𝒮𝒶𝓅𝓊𝓉𝓇𝒶 · License: MIT · Bahasa Indonesia: [README.id.md](README.id.md)

## What it checks

| Check | Tool | Finds | Default |
|---|---|---|---|
| Secret scan | Gitleaks v8.30.1 | Passwords, tokens, API keys in git history | **block** |
| Dependency scan | Trivy 0.76.2 | HIGH/CRITICAL CVEs that have a fix; license report; CycloneDX SBOM | warn |
| SAST | Semgrep 1.187.0 | SQL injection, `eval`, `shell=True`, unsafe deserialization | warn |
| IaC scan | Trivy config | Dockerfile / Kubernetes / Compose / Terraform / Helm misconfiguration | warn |
| Repo hygiene | shell | Committed `.env`, binaries, files > 5 MB, IDE/build folders, merge-conflict markers | warn |
| Code quality | Lizard + jscpd | Complex or long functions, too many parameters, copy-pasted code | report |

`block` fails the pipeline on a finding, `warn` prints it and lets the pipeline pass, `report`
never fails. Every tool image is pinned by version **and** `sha256` digest, so a tag cannot be
swapped under you.

## Platform support

| | GitLab | GitHub Actions | Bitbucket Pipelines |
|---|---|---|---|
| Secret scan | yes | yes | yes |
| Dependency, license, SBOM | yes | yes | yes |
| SAST | yes | yes | yes |
| IaC scan | yes | yes | yes |
| Repo hygiene | yes | - | - |
| Code quality (+ MR widget) | yes | - | - |
| Reuse by `include` from one place | yes | copy the file | copy the file |

## Repository layout

```
gitlab/security.gitlab-ci.yml                  the GitLab template (all six jobs)
examples/gitlab/.gitlab-ci.yml                 how a project includes it
examples/github/.github/workflows/gatekeeper.yml
examples/bitbucket/bitbucket-pipelines.yml
```

## Setup

Replace `PutraAdiJaya` with the account that hosts this repository, and pin a release tag (`v1.0.0`),
not `main`.

### GitLab

Add to the project's `.gitlab-ci.yml`:

```yaml
include:
  - remote: 'https://raw.githubusercontent.com/PutraAdiJaya/gatekeeper-ci/v1.0.0/gitlab/security.gitlab-ci.yml'

variables:
  GATEKEEPER_MR_PIPELINES: "true"   # only if you use merge request pipelines
```

Alternatively mirror this repo into your GitLab and use
`include: - project: 'your-group/gatekeeper-ci'` with `ref: v1.0.0` and
`file: 'gitlab/security.gitlab-ci.yml'` (good for air-gapped instances; the user running the
pipeline needs read access to that project). Jobs run in the `.pre` stage with no runner tags
needed. A full file is in [examples/gitlab/.gitlab-ci.yml](examples/gitlab/.gitlab-ci.yml).

Tuning: set the `GATEKEEPER_*` variables in Settings > CI/CD > Variables or in `variables:`
(see the header of the template for the full list). For example `GATEKEEPER_DEPSCAN_MODE=block`.

### GitHub Actions

Copy [examples/github/.github/workflows/gatekeeper.yml](examples/github/.github/workflows/gatekeeper.yml)
to `.github/workflows/gatekeeper.yml` in your repository. It runs on pull requests, pushes to
`main`, manually, and weekly (full history). Change modes under Settings > Secrets and variables
> Actions > Variables (`GATEKEEPER_GITLEAKS_MODE`, `GATEKEEPER_DEPSCAN_MODE`,
`GATEKEEPER_SAST_MODE`, `GATEKEEPER_IAC_MODE`). To make a check mandatory, add the job to a
branch protection rule or ruleset as a required status check.

### Bitbucket Pipelines

Copy [examples/bitbucket/bitbucket-pipelines.yml](examples/bitbucket/bitbucket-pipelines.yml) to
the repository root (or merge its `definitions:` and steps into your own file). Set modes as
Repository variables (Repository settings > Pipelines > Repository variables). Create a weekly
schedule for the `custom: full-scan` pipeline under Repository settings > Pipelines > Schedules.

## Scan scope

- **Secrets and SAST:** pull/merge requests and pushes check only the new commits or changes, so
  old findings do not block new work. Scheduled, manual and API runs scan the whole repository
  and history. A weekly scheduled run is recommended.
- **Dependencies, licenses, IaC, hygiene:** always the whole current tree.
- Trivy reads lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `requirements.txt`,
  `poetry.lock`, `go.sum`, `pom.xml`, `packages.lock.json`, ...).
- **.NET:** Trivy cannot read a bare `.csproj`. Enable NuGet lock files
  (`<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>`), run `dotnet restore`, and
  commit `packages.lock.json`.
- **Maven:** the scan runs offline to avoid Maven Central rate limits, so versions inherited from
  a parent POM are not scanned. Generate a CycloneDX SBOM during build for full coverage.

## False positives

| Check | How to exclude (file in your project) |
|---|---|
| Secrets | `.gitleaksignore` (fingerprints from the log) or `.gitleaks.toml` |
| Dependencies, IaC | `.trivyignore` (CVE or rule IDs, one per line, with a comment saying why) |
| SAST | `# nosemgrep: <rule-id>` comment, or `.semgrepignore` |
| Hygiene (GitLab) | `.gatekeeper-hygiene-ignore` (one glob per line, e.g. `tools/*.exe`) |
| Code quality (GitLab) | `.gatekeeper-quality-ignore` (e.g. `public/pdfjs/**`) |

**If a real secret is found:** deleting it from the code is not enough, it stays in git history.
Revoke or rotate it at the service that issued it.

## Updating tool versions

```bash
docker pull aquasec/trivy:<new-version>
docker inspect --format '{{index .RepoDigests 0}}' aquasec/trivy:<new-version>
```

Replace the tag and digest in all three platform files, then bump the version and add a line to
[CHANGELOG.md](CHANGELOG.md).

## Security note

Anyone who can change the template can run commands in every pipeline that uses it. Pin a tag,
review changes before upgrading, and restrict who can push to this repository.

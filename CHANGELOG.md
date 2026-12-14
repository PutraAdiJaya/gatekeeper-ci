# Changelog

Versions follow `MAJOR.MINOR.PATCH`: PATCH = tool upgrades and fixes, MINOR = new jobs or
variables with unchanged defaults, MAJOR = changes that can fail pipelines that passed before.

## 1.0.0

First public release.

- GitLab template `gitlab/security.gitlab-ci.yml` with six jobs: `gatekeeper-secret-scan`
  (Gitleaks v8.30.1), `gatekeeper-dep-scan` (Trivy 0.76.2, license report, CycloneDX SBOM),
  `gatekeeper-sast` (Semgrep 1.187.0), `gatekeeper-repo-hygiene`, `gatekeeper-iac-scan`,
  `gatekeeper-code-quality` (Lizard 1.26.1 + jscpd 5.4.3).
- Examples for GitLab, GitHub Actions and Bitbucket Pipelines (secret, dependency/license/SBOM,
  SAST and IaC checks).
- All tool images pinned by version and `sha256` digest.

# `satisium/.github` — Public Community Health & Reusable Workflows

This repository is **PUBLIC**. It holds organization-wide community health files (`CODEOWNERS`, `SECURITY.md`, `CONTRIBUTING.md`) and `@v1`-versioned reusable GitHub Actions workflows (`ci.yml`, `release.yml`).

## Hard Invariants

- **Never push private strategy here.** All business plans, ADRs, roadmaps, and internal specs belong strictly in private `satisium-org`.
- **Always SHA-pin third-party actions.** Every `uses: owner/repo@...` in `.github/workflows/*.yml` must use a full 40-char commit SHA with a `# vX.Y.Z` comment, kept fresh via `.github/dependabot.yml`.
- **Declare minimal `permissions:`.** Every workflow and job must declare explicit least-privilege `permissions:`.
- **Release versioning:** On any reusable workflow change, cut a semantic tag (`v1.x.x`) and fast-forward the floating `v1` tag so downstream callers (`@v1`) stay stable.
- **Git boundary:** Never run `git commit`, `git push`, or `git tag` autonomously.

## AI Session & Issue-Linkage Protocol

- **PR Issue Linkage (CI-enforced):** Every PR body must include `Closes #N`, `Fixes #N`, or `Refs #N` (or apply the `no-issue` label for standalone maintenance).
- **Model / Effort Gate:** Before each new slice, recommend switching thinking effort (`Low` for git/docs/verification, `Medium` for bounded refactors, `High` for architecture/debugging).
- **Session Receipt:** After merging a slice, print a 5-line receipt: Merged PR, Key Changes, Verification, Next Step, and Recommended Effort.

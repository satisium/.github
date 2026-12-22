# `satisium/.github` — Public Community Health & Reusable Workflows

This repository is **PUBLIC**. It holds organization-wide community health files (`CODEOWNERS`, `SECURITY.md`, `CONTRIBUTING.md`) and `@v1`-versioned reusable GitHub Actions workflows (`ci.yml`, `deploy-pages.yml`).

## Hard Invariants

- **Never push private strategy here.** All business plans, ADRs, roadmaps, and internal specs belong strictly in private `satisium-org`.
- **Always SHA-pin third-party actions.** Every `uses: owner/repo@...` in `.github/workflows/*.yml` must use a full 40-char commit SHA with a `# vX.Y.Z` comment, kept fresh via `.github/dependabot.yml`.
- **Declare minimal `permissions:`.** Every workflow and job must declare explicit least-privilege `permissions:`.
- **Release versioning:** On any reusable workflow change, cut a semantic tag (`v1.x.x`) and fast-forward the floating `v1` tag so downstream callers (`@v1`) stay stable.
- **Git boundary:** Branch off `main` (`chore/`, `feat/`, `fix/`); Conventional PR titles; squash-only merges (`PR_TITLE`, blank body); never push directly to `main`.

## Canonical Rules

- PR issue linkage (`Closes #N` / `Fixes #N` / `Refs #N` or `no-issue` label), effort gates, and session receipts are governed by the private `satisium/satisium-org` repository (`AGENTS.md`, `CANON.md`, `DECISIONS.md`).

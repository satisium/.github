## Linked Issue
<!-- Required unless labeled `no-issue` (or Dependabot). Use `Refs #N` for multi-PR work & parent/`STRAT-*` issues (never auto-close prematurely). Reserve `Closes #N` / `Fixes #N` strictly for the final PR completing every acceptance criterion. -->
Refs #

## Summary
<!-- Describe what changed and why in 1–3 concise bullet points. -->
- 

## SemVer Impact
<!-- Must match the Conventional Commit prefix in the PR title (`feat:`, `fix:`, `chore:`, or `!:` for breaking). -->
- [ ] **Patch** (`fix`, `perf`, `refactor`, `docs`, `ci`, `chore`, `test`)
- [ ] **Minor** (`feat`)
- [ ] **Major** (`!:` / `BREAKING CHANGE`)

## Verification
- [ ] `pnpm lint && pnpm typecheck && pnpm test && pnpm build` passed locally
- [ ] If present in `package.json`, DS v2.0 gates (`verify:design`, `verify:surface`, `surface:check`, `typeset:check`) passed locally
- [ ] Zero secrets or `vercel` references introduced

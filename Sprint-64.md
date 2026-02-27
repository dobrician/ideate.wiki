# Sprint 64 — Infrastructure & Quality: DB Indexes, CVE Fixes, WCAG AAA, CI & Bundle Optimization

**Date:** 2026-02-27
**Status:** IN PROGRESS
**Focus:** Database index migration, dependency CVE fixes, WCAG AAA accessibility completion, CI pipeline optimization, bundle size reduction

## Goals

- [x] **Goal 1: Database Index Migration** — Add indexes on 7 missing FK columns: teams.ownerId, webhookDeliveries.webhookId, proposalWorkflowState.currentStageId, permissionRules.createdBy, resourceAcls.grantedBy, aiInsights.dismissedBy, integrations.createdBy.

- [x] **Goal 2: Dependency CVE Fixes** — Run `npm audit fix` to address 9 vulnerabilities (jsPDF, minimatch, rollup). Verify no breaking changes.

- [x] **Goal 3: WCAG AAA Completion** — Add `aria-busy` to skeleton loaders, apply `prefers-reduced-motion` to Skeleton pulse animation, wire `prefersHighContrast()` in UI, ensure all dialogs have 44px close buttons.

- [x] **Goal 4: CI Pipeline Optimization** — Share `.next/` build artifact between jobs (eliminate 2 redundant builds), cache Playwright browsers, gate docker-push on e2e-tests.

- [ ] **Goal 5: Bundle Optimization** — Expand `optimizePackageImports` for recharts/radix/sonner/zod, add dynamic imports for heavy admin routes.

## Results

*(updated after each goal)*

## Commits

| Hash | Description |
|------|-------------|
| `bb450a3` | feat(db): Goal 1 — 7 FK indexes + 10 tests |
| `fc0afc7` | fix(deps): Goal 2 — resolve 5 dependency CVEs |
| `af42305` | feat(a11y): Goal 3 — WCAG AAA (aria-busy, motion-reduce, 35 tests) |
| `eb5c0d6` | perf(ci): Goal 4 — shared artifacts, Playwright cache, E2E gate |

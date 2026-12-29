# Aster Roadmap

Aster is the personal portfolio and development record for professional experience and independent software work. This roadmap tracks the portfolio's own scope; individual application roadmaps remain in their respective repositories.

**Current status: Core scope complete · Maintenance mode; dependency audit and Pages deployment verified on latest main, manual accessibility follow-ups remain**

The active collection contains six project cards across six repositories: Aster, AgentForge, Solution Studio, OpsFlow, ClientPulse, and FinTrack. That is Aster plus five independent software projects. FinTrack's current card links to its standalone repository and live browser-local demo.

---

## Phase 1 — Foundation

**Status: Complete**

- [x] Build and deploy the React, TypeScript, and Vite portfolio.
- [x] Create responsive sections for About, Projects, Experience, Toolkit, and Contact.
- [x] Establish reusable components and structured project data.
- [x] Configure GitHub Pages hosting and GitHub Actions deployment.

## Phase 2 — Professional Profile & Portfolio Accuracy

**Status: Lint, build, high-severity dependency audit, and Pages deployment passed on latest main · Manual verification remains open**

- [x] Present professional roles, employers, locations, dates, responsibilities, tools, and approximate impact metrics.
- [x] Align About with Revenue Operations, Business Operations, CRM, Customer Success, and Analytics.
- [x] Keep the detailed seven-group skills catalogue in the Toolkit section.
- [x] Keep credentials and language levels aligned with the professional resume.
- [x] Maintain direct contact links for email, LinkedIn, GitHub, Upwork, and Fiverr.
- [x] Remove FinTrack from the active Aster project collection and retire its obsolete case study.
- [x] Reconcile the remaining project cards with their current repositories.
- [x] Distinguish project maturity and validation limitations instead of implying production readiness.
- [x] Maintain README, roadmap, changelog, and case-study consistency.
- [x] Run lint and production-build checks through GitHub Actions before deployment.
- [x] Provide a skip link, semantic landmarks, visible focus styles, reduced-motion support, and keyboard-aware mobile navigation.
- [x] Improve muted-text contrast against the near-black background at source level (approximately 8.1:1 for the corrected neutral text classes).
- [x] Prevent custom cursor animation and decorative motion when reduced motion is requested.
- [ ] Manually test desktop, tablet, and mobile layouts in a real browser.
- [ ] Verify rendered contrast, full keyboard operation, and screen-reader behavior across all sections.

## Phase 3 — Active Project Collection

**Status: Current collection established · Maintenance mode**

- [x] Aster — portfolio and development record.
- [x] AgentForge — controlled Go model/tool runtime and read-only Sales Operations workflow.
- [x] Solution Studio — modular business-solutions workspace.
- [x] OpsFlow — operations dashboard with Supabase-backed task and exception workflows.
- [x] ClientPulse — deployed browser-local customer-success dashboard; separate tested HubSpot OAuth/read-only backend foundation is not deployed or connected to the public frontend.
- [x] FinTrack — browser-local personal-finance workspace with account-linked ledger balances, exact-precision money arithmetic, reviewed CSV imports and reconciliation, import audit history, spreadsheet-safe exports, paired transfers, and recurring-rule controls.
- [x] Maintain a repository and live-demo link where one exists.
- [x] Keep project descriptions grounded in implemented functionality and known limitations.
- [ ] Add further case studies only when they provide meaningful evidence for a selected project.

## Phase 4 — Development Journal

**Status: Ongoing, as meaningful work occurs**

- [x] Maintain a roadmap and changelog.
- [x] Document Aster's implementation and selected project work.
- [ ] Record major technical discoveries and architectural decisions when they add lasting value.
- [ ] Document difficult bugs, solutions, and lessons learned when relevant.

## Phase 5 — Integrations & Automation

**Status: Optional future consideration · Not a completion requirement**

- [ ] Evaluate repository metadata automation only if manual updates become a real maintenance burden.
- [ ] Consider additional integrations only when there is a clear use case.
- [x] Keep lint and production-build checks in the deployment workflow.

---

## Maintenance review — 2026-12-29

- [x] Merge the grouped portfolio dependency remediation after a separate verification branch passed lint, production build, high-severity npm audit, and GitGuardian.
- [x] Verify main commit `f0a0477d4edb3209d5018d4281abb39886214191`: CI [run #35](https://github.com/matteojose3112-bit/aster/actions/runs/52522276271) passed and Pages deployment [run #168](https://github.com/matteojose3112-bit/aster/actions/runs/52522276385) succeeded.
- [x] Close the duplicate grouped npm PR and older individual npm PRs superseded by the merged dependency update.
- [x] Refresh the Aster project cards to reflect Solution Studio's 86-test automated suite and fresh QA gate, and OpsFlow's hosted migration/validation boundaries.
- [ ] Complete the documented live desktop/tablet/mobile, keyboard, rendered-contrast, and assistive-technology QA.
- [ ] Review the separate GitHub Actions dependency updates in PRs #17 and #18; do not merge without appropriate workflow verification.

Aster remains feature-frozen and in maintenance mode. The dependency audit is no longer blocked; manual accessibility QA remains the outstanding portfolio release gate.

## Closeout standard

Aster should remain in maintenance mode. Reopen work only for a concrete correction, meaningful new evidence, or a clearly valuable improvement. Do not add features for their own sake.

## Final QA closeout — 2026-11-19

**Decision: Ready for maintenance; planned portfolio scope complete.** The final review covered the default-branch source and documentation, page landmarks, navigation and mobile-menu behavior by code inspection, contact destinations, active project descriptions, accessibility implementation, Vite base path, package lockfile, and deployment workflow configuration. No additional code defect was confirmed, so no application source changes were necessary.

- [x] Review the final source and documentation state on `master`.
- [x] Confirm the corrected muted-text color has approximately 8.1:1 source-calculated contrast against the page background.
- [x] Confirm reduced-motion handling is present in the stylesheet and custom cursor effect.
- [x] Confirm the GitHub Pages workflow is configured to install dependencies, lint, build, and deploy.
- [x] Confirm GitHub Actions dependency/security audit, lint, and production build on commit `82f52b2` (run #12); confirm GitHub Pages deployment (run #126).
- [ ] Test the live site at desktop, tablet, and mobile sizes.
- [ ] Verify rendered contrast, full keyboard operation, screen-reader behavior, and live project/contact links.

The 2026-11-27 GitHub Actions runs verified dependency installation, security audit, lint, production build, and GitHub Pages deployment. Manual live viewport, rendered accessibility, keyboard, and assistive-technology checks remain explicit follow-ups; automated CI is not represented as a substitute for those checks.

A successful automated build or deployment is not a substitute for manual browser and accessibility verification.

**Guiding principle:** Build real things. Understand what you build. Learn from what breaks. Keep improving.

Review date: 2026-12-29

Latest accessibility refinements and documentation closeout are committed on `master`. Aster's core scope is complete and it remains in maintenance mode.


## Project collection refresh — 2026-11-24

- [x] Restore FinTrack as the sixth Section 02 project card with repository and live-demo links.
- [x] Align the card and README with FinTrack v0.4.8 capabilities and explicitly document its browser-local demo boundaries.
- [x] Keep the shared ProjectCard component and structured project-data pattern; no separate card implementation is needed.


## FinTrack card refresh — 2026-11-25

- [x] Expand the Section 02 card to reflect the implemented ledger, CSV review/reconciliation, import audit trail, paired transfers, and recurring-rule workflows.
- [x] State that recurring rules are reminders rather than automatic postings.
- [x] Keep the browser-local demo and unavailable production integrations clearly distinguished.
- [x] Synchronize the structured project data, README, and changelog.
- [x] Run fresh lint/build and verify the GitHub Actions deployment on commit `82f52b2` (CI run #12; Pages deployment run #126, both successful). The subsequent 2026-12-07 documentation refresh also passed lint and production build in deployment run #131; its Pages publication was still processing at the time of review.


## Maintenance review — 2026-12-07

The current collection is six project cards across six repositories (Aster plus five independent projects). Project cards and README descriptions were reconciled with the latest verified repository status:

- AgentForge: authenticated CSV inspection and Sales Operations report generation are both verified through the deployed workspace; live provider validation remains blocked by API credits.
- Solution Studio: manual production browser QA for all five studios, including Data and Documents file-picker workflows, completed on 2026-12-01.
- OpsFlow: multi-workspace access, ownership protections, and account-management application code are merged to `main` and deployed; hosted account-schema activation and multi-identity validation remain outstanding.
- FinTrack: the public demo remains browser-local and illustrative; newer financial-platform capabilities are tracked separately in the repository's active feature work.
- Aster: the latest reviewed commit passed the dependency/security audit, lint, production build, and GitHub Pages deployment. Manual viewport, keyboard, rendered contrast, and assistive-technology checks remain unverified.

Aster remains in maintenance mode. This update corrects portfolio claims and records evidence; it does not add product features or imply production certification.


## Maintenance follow-up — 2026-12-20

- [x] Align Dependabot's npm directory with the actual `portfolio/` application root.
- [x] Confirm Dependabot resolves the npm manifest and lockfile from `/portfolio`; the 2026-12-20 npm update workflow completed successfully.
- [ ] Keep manual responsive, keyboard, contrast, and assistive-technology verification open until actually completed.


### Dependency automation verification — 2026-12-20

- [x] Confirm npm Dependabot update workflow for `/portfolio` completed successfully on current `master` head `c806997`.
- [x] Confirm GitHub Actions Dependabot update workflow completed successfully on the same head.
- [x] Confirm GitHub Pages deployment completed successfully on the same head.
- [ ] Review the eleven open Dependabot pull requests individually for compatibility before merging.
- [ ] Complete manual responsive, keyboard, rendered-contrast, and assistive-technology checks; automated CI does not replace these.

No application source, deployment configuration, or production data was changed in this maintenance pass.


## Maintenance review — 2026-12-21

- Reviewed the React/TypeScript portfolio entry point, structured six-project data, Vite deployment path, CI, and GitHub Pages workflow.
- Hardened `.github/workflows/ci.yml`: reduced repository permissions from write to read-only, removed the CI step that ran `npm audit fix`, and removed automatic commits/pushes of generated lockfile changes to pull-request branches. Dependency updates now remain explicit and reviewable.
- The previous portfolio Pages deployment succeeded on commit `5a9005b`; the new CI hardening and documentation commits require their own workflow confirmation.
- Eleven Dependabot PRs remain open for individual review. No dependency PRs were merged.
- Manual responsive, keyboard, rendered-contrast, screen-reader, and assistive-technology checks remain open. No project application features or production data were changed.

## Dependency audit follow-up — 2026-12-21

The hardened CI workflow correctly retains `npm audit --audit-level=high` as a blocking check. Its run on the updated `master` workflow failed at the audit step before lint/build, reporting the same critical `cross-spawn` advisory and vulnerable `minimatch` and `semver` versions observed in ClientPulse. This is a dependency-tree issue, not evidence of an application build failure. Keep the audit gate enabled and review the existing Dependabot update PRs or a dedicated lockfile remediation before treating CI as green; do not auto-commit `npm audit fix` output from CI.

- [ ] Resolve the audited `cross-spawn` and `minimatch` advisories (and the moderate `semver` advisory) through reviewed dependency changes, then rerun audit, lint, and build.


## Maintenance review — 2026-12-28

Aster remains in maintenance mode. This review focused on the latest dependency-audit failure and the outstanding manual portfolio QA gate; no product features or hosted settings were changed.

- [x] Confirm the latest `master` CI run installed dependencies, passed ESLint, and built the production bundle.
- [x] Capture the exact blocking audit findings from CI: critical `cross-spawn` 7.0.0–7.1.0, vulnerable `minimatch` 11.0.6–11.0.9, and moderate `semver` 6.0.0–6.3.1.
- [x] Review the grouped dependency candidate in [PR #21](https://github.com/matteojose3112-bit/aster/pull/21); its lockfile resolves `cross-spawn@7.1.2`, `minimatch@11.0.19`, and `semver@6.3.2`.
- [ ] Obtain and pass the required PR workflow checks for PR #21 before merging or treating the audit as resolved.
- [ ] Complete the [manual QA checklist](docs/MANUAL_QA.md), recording real browser/device results for responsive layout, keyboard access, rendered contrast, screen-reader labels, and project/contact links.

At this review, eight pull requests are open. The grouped npm update overlaps with several individual dependency PRs; review the grouped candidate first and avoid merging overlapping updates independently. GitHub Pages deployment succeeded on the current main head, but it does not establish a clean dependency audit or completed manual QA.

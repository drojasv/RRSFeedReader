<!--
Sync Impact Report
- Version change: none → 1.0.0
- Modified principles: (added) Security, Maintainability, Code Quality, Test-First, Simplicity
- Added sections: Additional Constraints (Tech Stack & Ports), Development Workflow
- Removed sections: none
- Templates requiring updates: .specify/templates/plan-template.md ✅ updated
	.specify/templates/spec-template.md ⚠ pending (review for constitution links)
	.specify/templates/tasks-template.md ✅ aligned
- Follow-up TODOs: none remaining. All bracketed placeholders filled.
-->

# RRSFeedReader Constitution

## Core Principles

### 1. Security-By-Default (NON-NEGOTIABLE)
All code MUST treat security as a first-class requirement. Sensitive operations MUST follow the principle of least privilege. Input that originates from network, file, or user UI MUST be validated or sanitized before use. Security-critical changes require a short threat assessment in the PR description and automated checks where feasible (dependency-scan, secret-scan, basic SAST).

Rationale: Even small demo apps become public examples; embedding minimal security expectations prevents accidental exposure and scales to production readiness.

### 2. Test-First & Verifiable (NON-NEGOTIABLE)
Every new user-facing feature or public API MUST include an automated test (unit or integration) that demonstrates the intended behavior. Tests MUST be added or updated before code changes are merged. Tests are the primary safety net; failing or missing tests for critical functionality MUST block merging.

Rationale: The project values correctness and reproducibility. Test-first practices make requirements explicit and speed up future changes.

### 3. Code Quality & Maintainability (MUST)
Code merged into main MUST follow established style/format rules, pass linters, and include concise documentation for non-obvious decisions. Functions or classes larger than a single responsibility MUST be refactored. Complex changes MUST include a short rationale and a maintenance note in the PR.

Rationale: Small, well-documented code is easier to review, test, and maintain—especially important for educational demo projects.

### 4. Simplicity & Incremental Complexity (SHOULD)
Prefer the simplest implementation that satisfies the requirement (MVP-first). Additional complexity (caching, background jobs, persistence) MUST be added only when an explicit acceptance criterion requires it. Architectural changes MUST be proposed as a plan (see `.specify/templates/plan-template.md`) and reviewed as separate changes.

Rationale: Keeps the codebase approachable and reduces accidental over-engineering.

### 5. Observability & Traceability (SHOULD)
Delivered code SHOULD include minimal observability: structured logs (or equivalent) for key operations, error messages that aid debugging, and traces or metrics where cost-effective. PRs MUST explain how to reproduce and diagnose failures locally.

Rationale: Even demonstration apps benefit from clear runtime signals to speed debugging and onboarding.

## Additional Constraints (Tech Stack & Runtime)

- Primary stack: ASP.NET Core backend + Blazor WebAssembly frontend as described in `StakeholderDocuments/TechStack.md`.
- MVP constraints: in-memory storage, no feed fetching or parsing, cross-platform support (Windows/macOS/Linux).
- Porting & config rules: Backend and frontend ports MUST be coordinated (`launchSettings.json` and `wwwroot/appsettings.json`), and CORS policy MUST allow the configured frontend origin during local development.
- Template cleanup: Before implementing UI pages, remove Blazor template demo pages (`Home.razor`, `Counter.razor`, `Weather.razor`) to avoid ambiguous route errors.

## Development Workflow & Quality Gates

- Branching: Feature work MUST occur on short-lived branches named `feat/<short-desc>`; work-in-progress commits are allowed but PRs MUST be squashed or cleaned before merge.
- Reviews: All PRs require at least one approving reviewer and passing CI (lint, unit tests). Security or data changes require an explicit second reviewer.
- CI gates: Linting, unit tests, and dependency vulnerability scanning MUST succeed before merges.
- Releases & versioning: Use semantic versioning for public artifacts. Internal constitution changes follow the Governance section.

## Governance

Amendments to this constitution MUST be documented in a PR describing the change, rationale, and migration steps. Approval requires one maintainer approval and at least one additional reviewer. The `CONSTITUTION_VERSION` follows semantic versioning:

- MAJOR: Backwards-incompatible governance changes (remove or redefine non-negotiable principles).
- MINOR: Addition of new principles or material expansion of guidance.
- PATCH: Wording clarifications, typo fixes, or non-semantic refinements.

Compliance reviews: Periodic reviews (quarterly or before major releases) SHOULD check alignment between templates and this constitution. The `Constitution Check` in plan templates references this file and MUST be completed for new features.

**Version**: 1.0.0 | **Ratified**: 2026-01-30 | **Last Amended**: 2026-01-30

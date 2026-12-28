# Changelog

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

### Fixed
- **diff_summary Accuracy**: Fixed `n_added`/`n_removed` counting in `backend/app/services/optimizer.py` to properly count added and removed lines from `difflib.unified_diff` output instead of using net line count differences. The previous logic could never show both additions and removals simultaneously since `n_added` and `n_removed` were mutually exclusive net differences. Now correctly reports "Modified X lines across strategy (Y added, Z removed)" when both occur, or "Added N lines" / "Removed N lines" when only one type occurs.

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

### Fixed
- **Diff Summary Accuracy**: Improved `diff_summary` in optimizer to accurately report added, removed, or modified lines across strategies instead of always stating "Added".

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

### Fixed
- **Optimization Rerun Logic**: Fixed `overrideUseLlm` parameter handling in `OptimizeView.handleOptimize` — explicit `false` values are now correctly respected instead of falling back to current state.
- **History Refresh Race Conditions**: Added `await` to history refresh calls after optimization/evaluation in both `OptimizeView` and `EvaluateView` to ensure UI consistency.
- **Rerun Visual Feedback**: Added per-item loading indicator (⟳) and button disable state in history lists for both optimization and evaluation workflows, improving UX during rerun operations.

Partial code published for continued development. Known issues: STATUS.md.
## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

### Added
- **Optimization History Rerun**: "Rerun" button (↻) on each history item in the Optimization workflow to re-run a previous optimization with the same prompt, strategy, and domain settings in one click. Includes loading state during rerun.

## 1.0.0 — work-in-progress checkpoint

### Added
- **Domain Evaluation Engine**: Multi-dimensional scoring across 8 core heuristic dimensions (clarity, specificity, structure, constraints, output specification, role definition, examples, safety) with actionable weakness diagnosis.
- **Domain Alignment Analysis**: Contextual keyword matching and domain alignment diagnostics across cybersecurity, machine learning engineering, software engineering, and data analysis domains.
- **Optimization & Mutation Engine**: Deterministic prompt optimization pipeline with rule-based structural enhancement and optional grounded LLM advisory synthesis.
- **A/B Testing & Benchmarking Suite**: Comparative evaluation harness executing test cases with deterministic assertion matching and multi-model performance profiling (latency, tokens, compliance).
- **Prompt Template Library**: Full persistent CRUD with SQLite, tag indexing, domain filtering, version tracking, and bulk JSON import/export workflows.
- **Enterprise Authentication & RBAC**: Dual-mode auth with Keycloak OIDC Authorization Code Flow + PKCE for production, and zero-credential localhost demo mode with role hierarchy (`viewer`, `operator`, `admin`).
- **Audit Logging**: Tamper-evident operational audit trail recording user mutations, prompt updates, and security events with automatic credential redaction.
- **React + TypeScript Dashboard**: Responsive single-page application featuring distinct workflows for evaluation, optimization with diff inspection, A/B benchmarking, prompt management, and admin audit inspection.
- **Containerization & CI**: Multi-stage non-root Dockerfiles, `compose.yaml` with Keycloak 24 and persistent volume orchestration, and GitHub Actions CI workflow covering pytest, typecheck, Vitest, and container builds.

### Fixed
- **Frontend Test Alignments**: Resolved placeholder and modal title text discrepancies in `EvaluateView` and `LibraryView` components.
- **API Response Duplication**: Refactored evaluation API response serialization helper to streamline endpoint responses.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)

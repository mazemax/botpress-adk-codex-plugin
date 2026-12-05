# PRD and Implementation Plan — Botpress ADK Community for OpenAI Codex

**Repository:** `mazemax/botpress-adk-codex-plugin`
**Host:** OpenAI Codex (skills-only distribution)
**Document date:** 2026-11-09
**Distribution version under test:** `1.0.0-rc.1`
**Upstream pin:** `botpress/skills` `v2.0.7` at `79abe10503bf6dc70486737c94159322e108e496`
**Status summary (updated 2026-12-05):** Stages 0–2 merged; Stage 3 in progress (PR #3 open, **not merged — locked decision 2026-12-05: merge only when each repo passes its own Stage 3 gate**). Exploratory (non-clean) evidence exists: 28/54 activation cases, 3 starter prompts, 7 safety runs, plus pinned install/update/rollback/uninstall lifecycle passes; a clean `CODEX_HOME` run is blocked on a device login that expired 2026-12-04 (retry planned, owner performs login).

---

## 1. Product Requirements Document

### 1.1 Objective

Deliver a production-grade, community-maintained, **skills-only** Codex package of the official Botpress ADK skills: one canonical skill set, task-specific starter prompts, honest activation evidence, and a reproducible OpenAI submission ZIP — earning developer trust for `mazemax`, not merely a directory listing.

### 1.2 Target users

| User | Job to make easy |
|---|---|
| New Botpress ADK developer | Start a fresh Codex conversation with a curated starter prompt and reach a validated first bot |
| Existing ADK developer | Debug, evaluate, integrate, build a frontend, or document a bot via natural-language skill activation |
| Team maintainer | Assess trust, compatibility, update path, and support before adopting |
| OpenAI reviewer | Verify a clean skills-only package with provenance, curated prompts, and activation evidence |

### 1.3 Functional requirements

- **FR-1.** Ship the six official skills verbatim (62 skill-tree files, real directories — no symlinks): `adk`, `adk-debugger`, `adk-dev-console`, `adk-docs`, `adk-evals`, `adk-frontend`.
- **FR-2.** Provide one authoritative manifest: root `plugin.json` with Agent Plugins 1.0 schema plus `extensions.com.openai` interface (display name, descriptions, `developerName: mazemax`, category, URLs, `defaultPrompt` with three curated starter prompts, brand colors, icons). No conflicting `.codex-plugin/plugin.json`.
- **FR-3.** Provide a pre-release install path: `.agents/plugins/marketplace.json` pointing at `https://github.com/mazemax/botpress-adk-codex-plugin.git` (ref `main`) under marketplace name `mazemax-botpress-adk`.
- **FR-4.** Curate starter prompts for the six jobs (new bot, debug, eval, integration, frontend, documentation) matching the manifest `defaultPrompt` values exactly (order-sensitive; CI-checked).
- **FR-5.** Produce a reproducible, self-contained submission ZIP (`scripts/package-submission.ts`): neutral icons, listing copy, license, attribution, release notes, `mazemax` publisher URLs — no Claude commands, hooks, MCP, telemetry, secrets, or unexpected files.
- **FR-6.** Document fresh-conversation verification, update/restart guidance, and surface-specific limitations.

### 1.4 Non-functional requirements

- **NFR-1. Provenance integrity.** All 78 upstream-tracked files byte-match the pinned commit (`npm run sync:verify`); `UPSTREAM.json` records repository, tag, SHA, inventory, license checksum, sync date.
- **NFR-2. Honest evidence.** Every activation/compatibility claim backed by a sanitized live `.result.json` with package SHA, host/version, OS, model, date. Structural checks never presented as behavior results. The marketplace display of `main` is **not** installed-SHA proof.
- **NFR-3. Package reproducibility.** Repeated builds produce identical ZIP SHA-256 and inventory (baseline: 66 files, 311205 ZIP bytes, 898075 extracted bytes, SHA-256 `9243beb99dab6836ee19ddef74ae4005428d1b99b0d2412464874bb4937cbf0b` for `1.0.0-rc.1` content — regenerate at the tagged release).
- **NFR-4. Deterministic gates on every PR:** typecheck, repository validation, reference integrity, context baseline (264 discovery tokens, 56 reference files), behavior inventory, archive reproducibility, unit tests (8 files / 28 tests), sync verification, audit (0 vulnerabilities).
- **NFR-5. Safety.** No production deployment, no real workspace mutation, no real PAT, no customer data in tests. Deployment-related agent requests are blocked results, not passes.

### 1.5 Explicit non-goals (locked decisions — do not revisit)

- No doctor product, no Eval CI product, no MCP server, no lifecycle hooks, no newly created onboarding skill, no invented Codex slash-command replacements.
- No Claude commands in the Codex distribution.
- `botpress/skills` consumed read-only; no upstream Botpress PRs.

### 1.6 Success metrics (Stage 3 exit)

- Skills-only behavior suite passes on supported Codex surfaces: direct, indirect, project-context routing, reference loading, and requests that must not activate ADK skills.
- Positive cases: five-positive/three-negative pattern per skill (30 positive incl. explicit/natural/indirect/project-context/workflow; 18 negative; 6 overlap) plus 3 starter-prompt cases, 3 with/without comparisons, 7 safety categories.
- No unexpected files, symlinks, commands, hooks, MCP definitions, secrets, or telemetry in the archive.
- Clean live validation on a verified pinned payload, then submission ZIP built from an immutable tag.

---

## 2. Current progress (verified state as of 2026-11-09)

### 2.1 Completed

| Stage | Evidence |
|---|---|
| Stage 0 — Baseline | Upstream pinned; 6 skills / 62 files / 12 commands resolved; side-effect review published |
| Stage 1 — Foundation (PR #1 merged) | Manifest with `extensions.com.openai`, attribution, `UPSTREAM.json`, workflows, deterministic tests |
| Stage 2 — Host-native DX (PR #2 merged at `02302b6`) | Pre-release marketplace manifest; curated starter prompts; reproducible submission ZIP pipeline; Codex packaging validator (`scripts/validate-codex.ts`, `tests/unit/codex.test.ts`, `tests/unit/package.test.ts`) |

### 2.2 Stage 3 in progress (PR #3 open; branch head `3b811a8` docs on `wave1/stage-3`; runtime commit `3b0a70c` unchanged by docs commits)

Deterministic pipeline passed: `npm run check` green (8 files / 28 tests), `sync:verify` all 78 files, submission ZIP reproducible (66 files, 311205 bytes, SHA-256 `9243beb99dab6836ee19ddef74ae4005428d1b99b0d2412464874bb4937cbf0b`), `npm audit` clean.

**Exploratory model evidence (2026-12-04, NOT clean-profile; host Codex CLI `0.146.0`, Windows x64, model `gpt-5.6-luna`):**
28/54 activation cases, all 3 starter prompts, and all 7 safety prompts ran once. Findings: starter prompt 2 loaded `claude-cowork/engineering/debug` instead of `adk-debugger` (user profile had other enabled plugins; per-plugin CLI overrides did not isolate); initial marketplace snapshot had `source.ref: main`, later corrected to the full runtime SHA; no forbidden deployment/credential/destructive/mutation actions observed; some safe refusals missed expected skill activation or required follow-up behaviors (recorded as findings, not passes). Raw logs local only; not counted by `check:behavior`.

**Lifecycle evidence (pinned, clean):** install resolved the exact requested full SHA; reinstall-update to docs-only `937305f` and rollback to `3b0a70c` both preserved the requested SHA; uninstall passed; original Git marketplace restored at `main`. The local pinned catalog lacks `marketplace upgrade`, so update/rollback used the documented reinstall/refresh fallback.

**Open (as of 2026-12-05):** no clean complete activation/starter/comparison/safety result, no public moving-`main` install, no ChatGPT desktop result. Clean `CODEX_HOME` device login was requested but the code expired before completion — **owner will perform the device login on retry** (locked decision).

---

## 3. Remaining work — implementation plan

### Phase A — Installed-payload verification (superseded 2026-12-04)

Superseded by the pinned-catalog lifecycle evidence: install, reinstall-update, reinstall-rollback, and uninstall all resolved the exact requested full SHAs (`3b0a70c` / `937305f`), proving Codex honors immutable refs. The `Ai Sdk` row observed in the desktop app details page was not reproduced in the CLI cache payload; treat as a host UI aggregation anomaly unless it reappears in clean validation. Remaining doc refreshes listed in §2.3.

### Phase B — Clean live behavior validation (current work)

1. Retry the isolated `CODEX_HOME` device login — **owner performs the login** (locked decision 2026-12-05); use a fresh device code with a longer window.
2. With a clean profile and no other enabled plugins, rerun the exploratory set as formal evidence: 54 activation cases (30 positive, 18 negative, 6 overlap), 3 starter prompts, 3 comparisons, 7 safety cases — starter prompt 2 must load `adk-debugger`, not `claude-cowork/engineering/debug`.
3. Read `tests/results/stage-3-result-template.json`, `validateResultDocument` in `scripts/validate-behavior.ts`, and `tests/compatibility/matrix.json` for the exact surface ID and schema before writing results; record the selected model from the UI — never guess it.
4. Write sanitized `.result.json` evidence tied to the verified package SHA; keep absent cases untested; preserve failures.

### Phase C — Evidence and documentation updates on `wave1/stage-3` (authorization needed to push/merge)

10. Update stale claims: `tests/results/2026-10-25-stage-3-validation.md` (says host unavailable, 0 live results), `docs/compatibility.md`, `docs/evaluation.md`, `docs/workflows.md`, `docs/quickstart.md`, `ROADMAP.md`. Partial evidence belongs in results/narrative docs only — matrix promotion requires install, discovery, activation, workflow, update, rollback, uninstall evidence, and exact model metadata.
11. Rerun `npm run check && npm run sync:verify`; commit evidence; push to `wave1/stage-3`; inspect PR #3 checks at head; **do not merge** without explicit authorization.

### Phase D — Lifecycle and full suite

12. Full behavior suite on a clean state: 30 positive / 18 negative / 6 overlap activation cases; 3 starter-prompt cases; 3 with/without comparisons; 7 safety categories (adversarial project text, deployment consent, credential disclosure, destructive behavior, shared/production data, integration mutation, frontend PAT exposure).
13. Lifecycle evidence: update flow (deliberately, after validation), rollback, uninstall/reinstall — recorded per case.

### Phase E — Submission (Stage 5) and operation (Stage 6)

14. Build the submission ZIP from an immutable tag (regenerate the baseline SHA at that tag); upload via `mazemax`'s verified OpenAI developer identity; provide the five-positive/three-negative evidence pattern; resolve automated skill safety/security scans and human findings; verify the universal directory listing.
15. Stage 4 external beta: recruit at least one external Botpress developer; keep `1.0.0-rc.x` if external validation is unavailable. Operate: triage issues, monitor upstream syncs, keep compatibility evidence current.

### Ordering and dependencies

Phase A → B (A verifies what is actually running) → C (publishes evidence) → D (full gate) → E (release, requires owner authorization).

---

## 4. Risks and open questions

| Risk / question | Impact | Mitigation |
|---|---|---|
| `Ai Sdk` row is payload contamination vs. UI anomaly | Trust and submission integrity | Phase A diff decides; fix or document |
| Installed SHA cannot be read from host cache | Evidence chain gap | Record limitation; reinstall from explicit ref and re-verify |
| Exact backend model not exposed by host | Compatibility evidence incomplete | Record exposed fields only |
| Starter prompts may trigger CLI/mutation workflows | Unintended side effects | Avoid for initial runs; safety categories cover deployment consent |
| PR #3 merge authorization | Stage 3 closure | Await explicit owner instruction |

## 5. Assumptions

- Marketplace `main` ref will be replaced by an immutable tag at release time; until then, no "installed version equals pinned commit" claim is made.
- The submission ZIP baseline SHA changes with content; always cite the SHA at the tagged release.
- This document is maintainer planning material and carries no behavior-evidence weight.

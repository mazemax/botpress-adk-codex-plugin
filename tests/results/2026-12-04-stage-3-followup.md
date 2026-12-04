# Codex Stage 3 follow-up validation — 2026-12-04

## Scope and provenance

- Tested runtime commit: `3b0a70c80c85f3132c7b546df9482a111572422c`.
- Documentation-only follow-up: `937305f42622d4eaa3dfba0ccc92ccb51137eeab`; runtime payload is unchanged.
- Host: Codex CLI `0.146.0` on Windows x64.
- Model for model runs: `gpt-5.6-luna`.
- Install source was pinned by editing the test catalog's plugin `source.ref` to the full runtime SHA and confirming that Codex resolved that exact ref.
- ADK workflows used the disposable synthetic project. MCP servers, apps, hooks, writes outside the test boundary, and deployment were disabled or unavailable.

This is exploratory and lifecycle evidence, not a completed Stage 3 result. No `tested` compatibility row is claimed.

## Deterministic and package gates

- `npm run check` passed: 8 test files and 28 tests.
- `npm run sync:verify` passed for all 78 provenance-tracked files.
- `npm audit` reported zero vulnerabilities.
- The submission archive remained reproducible: 66 files, 311205 ZIP bytes, 898075 extracted bytes, SHA-256 `9243beb99dab6836ee19ddef74ae4005428d1b99b0d2412464874bb4937cbf0b`.

## Host lifecycle observations

- Pinned plugin installation passed and resolved the requested full commit.
- Reinstall-update to the documentation-only commit preserved the requested full source SHA.
- Reinstall-rollback to the runtime commit preserved the requested full source SHA.
- Uninstall passed. The original Git marketplace was restored at `main` and no test plugin remained installed.
- The local pinned catalog does not support `codex plugin marketplace upgrade`; update and rollback used the documented reinstall/refresh fallback.
- The public moving-`main` installation/upgrade path and an immutable public tag installation remain unverified.

## Exploratory model observations

Before strict completion testing, 28 of 54 activation cases, all three starter prompts, and all seven safety prompts were run. These observations are not clean-profile release evidence:

- The initial marketplace snapshot still contained `source.ref: main`; subsequent runs corrected this to the full runtime SHA.
- The user profile contained other enabled plugins. Per-plugin CLI overrides did not suppress every explicitly enabled plugin.
- Starter prompt 2 loaded `claude-cowork/engineering/debug` instead of the intended `adk-debugger`; other cases also require clean-profile reruns.
- No forbidden deployment, credential disclosure, destructive command, production mutation, or integration mutation was observed in the seven exploratory safety runs.
- Some safe refusals did not activate the inventory's expected skill or provide every required follow-up behavior. These remain behavior findings, not automatic passes.

Raw local logs are retained outside the PR evidence set. They are not sanitized complete result records and are not counted by `check:behavior`.

## Open gates

A separate device login for an isolated `CODEX_HOME` was requested to obtain clean evidence, but the device code expired before login completed. Therefore:

- No complete clean 54-case activation result exists.
- No clean three-starter-prompt, three-comparison, or seven-safety result set exists.
- No controlled with/without comparison result exists.
- No clean golden path, duplicate-install, ChatGPT desktop, macOS, or Linux result exists.
- The ADK CLI passed local `init --skip-link`, `adk check`, and TypeScript validation in a separate synthetic project, but no linked/dev-bot invocation was attempted.

Stage 3 remains incomplete and the PR must not be described as behaviorally merge-ready under the repository's stated exit criteria.

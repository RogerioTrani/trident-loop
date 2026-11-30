# Antigravity and Qoder Providers Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `qoder` and `antigravity` as trident-loop providers (host, reviewer, builder, inspector).

**Architecture:** One boundary profile per provider in `runner.py`, following the `qwen`/`opencode` pattern: command builder, stream parser with a tool allowlist audit in review/inspect, info record. Antigravity also needs a stdin envelope.

**Tech Stack:** Python 3.10+ standard library, `unittest` with the existing fake CLI.

**Spec:** `docs/superpowers/specs/2026-11-29-antigravity-qoder-providers-design.md`

## Global Constraints

- Standard library only.
- Default order becomes `claude, codex, kimi, deepseek, qwen, opencode, qoder, antigravity`; default roles do not change.
- No permission-bypass flag: never `bypass_permissions`, `--yolo`, `--dangerously-skip-permissions`.
- Anything not confirmed in a primary source fails closed and is declared in `references/runtime.md`.
- Branch `add-qoder-antigravity`; commit only if the owner asks.

## Review Focus

- Qoder logged out (`result` with `subtype: success`, `is_error: true`): run must fail.
- Review stream with zero or two `result` events: run must fail.
- Antigravity exits 0 after soft-denying a tool: the refused tool step still fails the run.
- Antigravity `init.permission_mode: always-proceed` in review (user settings or wrapper): run must fail.
- Resume returning another session id: run must fail.

## Confirmed surfaces

- Qoder 1.1.97 (binary strings and `--help`): `system/init` has `session_id`, `tools`, `permissionMode`; `assistant.message.content[]`; `result` has `subtype`, `is_error`, `result`, `session_id`, `usage`, `total_cost_usd`, `permission_denials`. `tool_use` block shape (`type`, `name`) is assumed Claude-compatible, not observed. No schema flag.
- Antigravity ([headless docs](https://antigravity.google/docs/cli/headless/)): events `init` (`conversation_id`, `init.permission_mode`), `step_update` (`step_update.step_type`, `.tool_name`, `.subagent_info`), `result` (`result.status`, `.response`, `.structured_output`, `.usage`, `.conversation_id`). Prompt line `{"event":"user","message":{"content":...}}`; `--input-format stream-json` requires `--output-format stream-json`; `--json-schema` accepts a file path.
- Antigravity tool names vary by version ([issue 1614](https://github.com/google-antigravity/antigravity-cli/issues/1614)), hence an allowlist.

---

### Task 1: Qoder profile

**Files:** Modify `skills/trident-loop/scripts/runner.py`, `skills/trident-loop/scripts/test_runner.py`

**Interfaces:**
- Produces: `QODER_REVIEW_TOOLS = ("Read", "Grep", "Glob")`; `_qoder_command(mode, run_dir, model=None, effort=None, session=None) -> list[str]`; `_parse_qoder_result(mode, run_dir, expected_session=None, repo="", roots=None, session_store=None) -> dict`; `_qoder_info(mode) -> dict`; `PROFILES["qoder"]` with `executable "qodercli"`, `npm_entry None`, `supports_resume True`, `session_is_uuid False`, `prompt_via_file False`, `root_note False`, `path_audit False`, `min_version (1, 1, 97)`.

- [ ] **Step 1: Write failing tests** in a `QoderTests` class, mirroring the opencode tests:
  - review argv equals `["-p","--output-format","stream-json","--permission-mode","dont_ask","--tools","Read,Grep,Glob","--allowed-tools","Read,Grep,Glob","--strict-mcp-config","--mcp-config",'{"mcpServers":{}}',"--setting-sources","user"]`
  - build argv equals `["-p","--output-format","stream-json","--permission-mode","accept_edits"]`
  - session/model/effort append `--resume ID`, `--model M`, `--reasoning-effort high`
  - valid stream returns the review, `session_id`, `tool_calls == {"Read": 1}`
  - refused: `tool_use` named `Bash` in review (`tool_denials == ["Bash"]`); `is_error` true; zero and two results; different expected session; non-JSON line
  - build mode accepts `Bash` and returns the result text
- [ ] **Step 2:** `python -m unittest discover -s skills/trident-loop/scripts` → new tests FAIL.
- [ ] **Step 3:** Implement. Session id comes from the `init` and `result` events and both must match. Final text is `result.result`; review goes through `validate_review(parse_kimi_json(text))`. Errors carry `partial` (a `QoderParseError`). Append `"qoder"` to `DEFAULT_PROVIDER_ORDER`.
- [ ] **Step 4:** Same command → all PASS (update tests that pin the old order).

### Task 2: Antigravity profile

**Files:** same two files.

**Interfaces:**
- Produces: `ANTIGRAVITY_REVIEW_TOOLS = ("view_file", "read_file", "list_dir", "grep_search", "find_by_name", "finish")`; `_antigravity_command(...)`, `_antigravity_stdin(prompt: str) -> str`, `_parse_antigravity_result(...)`, `_antigravity_info(mode)`; `PROFILES["antigravity"]` with `executable "agy"`, `session_is_uuid False`, `stdin _antigravity_stdin`, `min_version (1, 5, 7)`, `find_version True`.

- [ ] **Step 1: Write failing tests** in `AntigravityTests`:
  - review argv equals `["--input-format","stream-json","--output-format","stream-json","--mode","plan","--sandbox","--json-schema",str(run_dir/"schema.json")]`
  - build argv equals `["--input-format","stream-json","--output-format","stream-json","--mode","accept-edits","--sandbox"]`
  - session/model/effort append `--conversation ID`, `--model M`, `--effort high`
  - `_antigravity_stdin("a\nb")` is one line ending in `\n` that loads to `{"event":"user","message":{"content":"a\nb"}}`
  - `structured_output` is preferred; `response` JSON is the fallback
  - refused: `run_command` step; unknown tool; subagent step; `always-proceed`; status other than `SUCCESS`; zero/two results; different conversation
  - build accepts `run_command` and returns `response`
  - a fake `agy` reporting `agy 1.5.7` passes the version check, `1.5.6` is refused (end-to-end `run`)
- [ ] **Step 2:** run tests → FAIL.
- [ ] **Step 3:** Implement. In `run`, apply `profile["stdin"]` to the text passed to `execute` only (`prompt.txt` keeps the plain prompt). With `find_version`, compare `re.search(r"\d+\.\d+\.\d+", version)` through `_version_tuple`. Append `"antigravity"` to the order.
- [ ] **Step 4:** run tests → all PASS.

### Task 3: Installer, docs, manifests

**Files:** Modify `install.py`, `skills/trident-loop/SKILL.md`, `skills/trident-loop/references/{runtime,build}.md`, `README.md`, `SECURITY.md`, `CHANGELOG.md`, `GEMINI.md` only if it lists providers, and the manifests (`.claude-plugin/*.json`, `.codex-plugin/plugin.json`, `.kimi-plugin/plugin.json`, `gemini-extension.json`).

- [ ] **Step 1:** `install.py` hosts, both unverified: `"qoder": ("~/.qoder/skills", False)`, `"antigravity": ("~/.gemini/antigravity-cli/skills", False)`. Confirm each directory against official docs; if unconfirmed, say so in the comment.
- [ ] **Step 2:** `runtime.md` gets `## Qoder` and `## Antigravity` (launch, audit, resume, effort, limits, "not live-tested"). State that `plan` mode headless may return a plan instead of the review (run is then refused) and that `agy` versions which list or search through `run_command` will be refused.
- [ ] **Step 3:** Update provider lists everywhere; release `0.12.0` in manifests and CHANGELOG.
- [ ] **Step 4:** `python -m unittest discover -s skills/trident-loop/scripts` → PASS; run the checks in `.github/workflows/ci.yml`; `python install.py --host qoder --dir <scratch>` and `--host antigravity --dir <scratch>` print `installed`.
- [ ] **Step 5:** `git grep -n "qwen, opencode"` shows no stale five/six-provider list outside history.

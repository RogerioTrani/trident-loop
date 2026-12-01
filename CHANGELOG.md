# Changelog

This file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [0.12.1] - 2026-12-01

### Fixed
- Launcher: DeepSeek npm entry pinned to `@deepseek-ai/dsh/lib/bin.js`; Windows `.cmd`/`.bat`/`.ps1` shims resolved to the npm entry in both global and npx/local layouts; `.js` entries launched through Node on every OS; not-on-PATH errors name the searched executable.
- dsh 0.2.x output: `_parse_deepseek_result` rewritten for the newline-delimited JSON stream (`session`, `status`, `thinking`, `text`, `tool_call`, `tool_result`, `final`), with strict event counts, session id checks, completion and non-empty final response validation, tool-call counts, and `min_version` raised to 0.2.2 with `find_version`.
- Non-zero CLI exits: `run()` appends an optional profile `exit_detail` result (DeepSeek returns `<code>: <message>` from the failing event, message cut to 300 characters).
- Qoder review parsing: a non-blank string in `coverage` or `limitations` is accepted and recorded as a one-item list.
- DeepSeek headless runs now re-enable the credential store per run through a patch file, so a key saved in the dsh web Models page is used instead of failing with `MISSING_CREDENTIAL`.
- DeepSeek prompts now carry the review schema and the repository root, and prose followed by one closing JSON object is accepted.
- qwen-code 0.29.1 profile: rewritten for the Claude-style stream (`system/init`, `tool_use` blocks, closing `result`), with a `read_file,grep_search,glob` allowlist audit, real `--exclude-tools` names, the review schema and repository root in the prompt, `min_version` 0.29.1 and the npm entry pinned to `@qwen-code/qwen-code/cli.js`.

### Changed
- Antigravity reviewer note: instructs opening files by name with `view_file`, using `list_dir`/`find_by_name`/`grep_search` only when available, never using `run_command`, and opening relevant files before answering.
- Documentation: DeepSeek, Antigravity and Qwen sections of `runtime.md` updated with the new live-verification notes and DeepSeek 0.2.x launch details.
- Live pipeline test on Windows through the runner: dsh reviewed a plan, qwen-code built it and Qoder inspected it; all three completed.
- qwen-code also completed a live plan review and an inspection through the runner.

## [0.12.0] - 2026-11-30

### Added
- Qoder CLI (`qoder`, `qodercli` 1.1.97 or newer) as a provider: review/inspect restricted to `Read,Grep,Glob` with an allowlist audit of the stream, builds with `accept_edits`, `--resume` and `--reasoning-effort` pass-through.
- Antigravity CLI (`antigravity`, `agy` 1.5.7 or newer) as a provider: prompt as a stream-json line on stdin, `--mode plan --sandbox` with an allowlist audit for review/inspect, `accept-edits` for builds, `--conversation` resume and `--effort` pass-through.
- `install.py --host qoder|antigravity` (default directories unconfirmed).
- Fake-CLI tests for both profiles.

### Changed
- The default pipeline order ends with `qoder, antigravity`; default roles are unchanged.
- Qoder (1.1.97) and Antigravity (`agy` 1.5.20) were live-tested on Windows for plan review and resume only.

## [0.11.0] - 2026-11-16

### Added
- `opencode-paste`, a paste-only OpenCode profile for review and inspection. The plan and, for an inspection, the diff are pasted into the prompt, nothing is attached, and the CLI starts in an empty temporary directory that must still be empty at the end. The reply must be the JSON review alone, and any other text, invalid JSON or a failed schema check refuses the run. It runs `run -m <model>` with the prompt on stdin and plain-text output. On Windows the default executable is the OpenCode Desktop CLI, which holds the Desktop login, and the default model is `opencode/beam-free`; `--cli` and `--model` override both. It has no build mode and no native resume: a continuation round pastes the prior review.
- Fake-CLI tests for the new profile: empty working directory, pasted plan and diff, refusal of tool traces, prose, file-read requests, invalid JSON, writes into the working directory, `--effort` and build mode. The suite now has 93 tests.

### Changed
- README, SECURITY.md, SKILL.md and `references/runtime.md` now say what was actually tested with OpenCode. Two live reviews under the `plan` agent called `bash` and read files and were refused by the runner's audit, and the `ask` rule is no longer described as a boundary that fails closed. One live plan review completed through `opencode-paste`. SECURITY.md gained the OpenCode rows it was missing.
- A provider without native resume now receives the prior review in the prompt on a continuation round. Kimi already did; this applies the same rule to `opencode-paste`.
- Plugin manifests now carry the release version; they still said 0.9.0 in the 0.10.0 release.

## [0.10.0] - 2026-11-07

### Added
- OpenCode (`opencode`) as a sixth registered provider: `plan` agent boundary for review/inspect (permission asks auto-reject headless) plus a `tool_use` deny-list audit of the `--format json` stream, `build` agent with the CLI's `--auto` for builds, `--session` resume and `--variant` effort pass-through. The runner requires opencode 1.18.0 or newer.
- `install.py --host opencode` targeting `~/.config/opencode/skills`.

## [0.9.0] - 2026-10-19

First public release.

### Added
- A provider registry with a boundary profile for each of Claude Code, Codex, Kimi Code, DeepSeek Harness (`dsh`) and qwen-code. Upstream claudex-loop supports Claude and Codex.
- Default roles taken from the pipeline order `claude → codex → kimi → deepseek → qwen`. Deviations and reviewer swaps between rounds are recorded in the log.
- A shared runner with `review`, `build` and `inspect` modes. It validates structured reviews and ties each approval to the plan's SHA256.
- Packaging for several hosts: a Claude Code marketplace entry, Codex and Kimi plugin manifests, a Gemini/qwen extension manifest and `install.py`.
- A test suite that runs against fake CLI processes, in CI on Windows, macOS and Linux.

[0.11.0]: https://github.com/RogerioTrani/trident-loop/releases/tag/v0.11.0
[0.10.0]: https://github.com/RogerioTrani/trident-loop/releases/tag/v0.10.0
[0.9.0]: https://github.com/RogerioTrani/trident-loop/releases/tag/v0.9.0

# Work order: DeepSeek profile for dsh 0.2.x, plus reviewer notes

Edit only files in this checkout. You have no shell: do not try to run anything. Do not commit. Keep changes surgical, follow the existing style and line endings, standard library only.

Files: `skills/trident-loop/scripts/runner.py`, `skills/trident-loop/scripts/test_runner.py`, `skills/trident-loop/references/runtime.md`, `CHANGELOG.md`.

## 1. Launcher (runner.py)

1. `PROFILES["deepseek"]["npm_entry"] = "@deepseek-ai/dsh/lib/bin.js"`.
2. In `cli_prefix`, for a Windows shim (`.cmd`, `.bat`, `.ps1`), look for the npm entry in this order and use the first that is a file:
   - `path.parent / "node_modules" / npm_entry` (global npm install; existing behaviour)
   - if `path.parent.name == ".bin"`: `path.parent.parent / npm_entry` (npx cache and local installs)
3. In `cli_prefix`, if the resolved path has suffix `.js` (an explicit `--cli .../lib/bin.js`), return `[node, str(path)]` where `node = shutil.which("node")`; raise `RunError` naming node if it is missing. This applies on every OS.
4. The "is not on PATH" error must name the executable the runner searched for: `f"{provider} ({executable_name}) is not on PATH. Install and authenticate its CLI first."`, where `executable_name = provider_profile(provider).get("executable", provider)`.

## 2. dsh 0.2.x output (runner.py)

`dsh --profile headless --json` prints newline-delimited JSON. Real captured failure:

```
{"type":"session","sessionId":"session-25dd","cwd":"C:\\repo"}
{"type":"status","phase":"turn_start","turn":1}
{"type":"status","phase":"step_start","turn":1,"step":1}
{"type":"status","phase":"step_end","turn":1,"step":1}
{"type":"status","phase":"turn_end","turn":1,"reason":{"kind":"error","error":{"message":"no API key for provider route","code":"MISSING_CREDENTIAL"}}}
{"type":"final","sessionId":"session-25dd","reason":{"kind":"error","error":{"message":"no API key for provider route","code":"MISSING_CREDENTIAL"}},"text":""}
```

Read from the package source: other event types are `thinking`, `text`, `tool_call` (`callId`, `tool`, `input`) and `tool_result`. A successful turn ends with `final` whose `reason` is `{"kind":"completed"}` and whose `text` is the whole answer.

Rewrite `_parse_deepseek_result` to this format only:
- every non-empty stdout line must be a JSON object, else `RunError` containing `non-JSON line` (or `non-object`);
- exactly one `session` event and exactly one `final` event, else `RunError` containing `Missing or ambiguous`;
- both `sessionId` values must be the same non-empty string, else `RunError` containing `session id`;
- `expected_session` mismatch: `RunError` containing `different session`;
- `final.reason.kind` must be `"completed"`, else `RunError` containing `did not complete` and the error code if present;
- `final.text` must be a non-blank string, else `RunError` containing `empty final response`;
- review/inspect: `validate_review(parse_kimi_json(text))` as today; build: the text;
- return `session_id`, `response`, `usage` (None), `observed_models` ([]), `tool_calls` (count per `tool` name of the `tool_call` events) and `session_note`. Do not add a tool allowlist: the read-only sandbox preset stays the boundary.

Set `min_version` to `(0, 2, 2)`, add `"find_version": True`, and update the comments that mention 0.1.6.

## 3. Exit errors (runner.py)

When the CLI exits non-zero, `run()` raises "`<provider>` exited N; inspect stdout.txt and stderr.txt." Add an optional profile key `"exit_detail": function(run_dir) -> str` and append its result to that message when non-empty. For deepseek it returns `"<code>: <message>"` from the `final` (or `turn_end`) event with `reason.kind == "error"` in `stdout.txt`, message cut to 300 characters, and `""` for anything unreadable or malformed. It must never raise.

## 4. Antigravity reviewer note (runner.py)

Replace the text of `ANTIGRAVITY_REVIEW_NOTE` with: open files by name with `view_file` (named `read_file` in some versions); use `list_dir`, `find_by_name` and `grep_search` only if they are available, and when they are not, report as a limitation that callers could not be searched; never use run_command or any other tool, since one such call discards the whole review; open the relevant files before answering, since a review with no recorded read is discarded. The text must still contain the exact phrase `Never use run_command`. Do not change the allowlist.

## 5. Tests (test_runner.py)

- Change `FAKE_DSH` to the NDJSON format, default version `0.2.2-rc.5`, keep every existing mode working (`incomplete` ends with `reason.kind` other than completed; `no_session` omits the session id). Add a mode `missing_credential` that prints the failure above and exits 1, and a mode that makes a `tool_call`.
- Update the old-version test to refuse `0.1.6` and any assertion that pinned the old format.
- New tests: success records `tool_calls`; `missing_credential` error contains `MISSING_CREDENTIAL`; two `final` events refused; `cli_prefix` resolves a `.cmd` shim in both layouts (Windows only, like `test_npm_entry_native_exe_is_launched_directly`, with `shutil.which` for node mocked); `--cli` pointing to a `.js` file returns node plus the file; the not-on-PATH message contains `deepseek (dsh)`.
- `ORIGINAL_CLI_PREFIX` is the unpatched function; use it where other tests patch `cli_prefix`.

## 6. Docs

- `runtime.md`, DeepSeek section: describe the NDJSON format, minimum 0.2.2, the two Windows npm layouts and `--cli .../lib/bin.js` for installs outside PATH (for example `~/.dsh/profiles/node_modules`), the `MISSING_CREDENTIAL` error, and that the owner stores the key through the dsh web Models page or exports `DEEPSEEK_API_KEY`. Replace the "not live-tested" status with: on 2026-12-01, dsh 0.2.2-rc.5 on Windows launched and failed with `MISSING_CREDENTIAL`; no review has completed; the success format was read from the package source.
- `runtime.md`, Antigravity section: add that on 2026-12-01 a live review with `gemini-4-hydrogen-medium` completed, and the reviewer reported `list_dir`, `find_by_name` and `grep_search` unavailable, so it could only open files by name.
- `runtime.md`, Qwen section: add that with qwen-code 0.29.1 an incomplete subscription login showed up in non-interactive mode only as `session_changed`.
- `CHANGELOG.md`: add `## [Unreleased]` above 0.12.0 with `### Fixed` (items 1 to 3) and `### Changed` (items 4 and 6). Do not change version numbers.

## 7. Qoder: list fields sent as text (added 2026-12-01)

A live inspection with `MiniMax3.1-Flash` returned a valid verdict and findings, but `coverage` and `limitations` were each one string, and the runner refused the review with `Invalid coverage list.`.

- `runner.py`, `_parse_qoder_result` only: before `validate_review`, when the parsed object has `coverage` or `limitations` as a non-blank string, replace it with a one-item list. A blank string stays invalid. `validate_review` and every other provider stay unchanged.
- `runner.py`, `run()`: for the qoder profile only, the prompt must also say that `coverage` and `limitations` are JSON arrays of strings. Use the existing profile key `review_note`.
- Tests in `QoderTests` and `FAKE_QODER`: both fields as strings are accepted and recorded as one-item lists; a blank `coverage` string is refused with `Invalid coverage list`; the prompt on stdin contains `arrays of strings`.
- Docs: in the Qoder section of `runtime.md`, describe the tolerance and say that a live inspection on 2026-12-01 was refused for this reason; add one line under `[Unreleased]` / `### Fixed` in `CHANGELOG.md`.

## 8. DeepSeek: use the key saved in the dsh web UI (added 2026-12-01)

Users create an API key and paste it into the dsh web Models page. The shipped headless profile disables that store (`- id: credentials` / `disabled: true`), so the run ends in `MISSING_CREDENTIAL`. Verified live: a per-run `--patch` overlay that re-enables it makes headless read the saved key.

- `runner.py`: add `DEEPSEEK_CREDENTIALS_PATCH = "- id: credentials\n  disabled: false\n"` and `_deepseek_run_dir(run_dir: Path, mode: str) -> None` that writes it to `run_dir / "credentials.patch.yml"` (utf-8). Register it as `PROFILES["deepseek"]["prepare_run_dir"]`.
- `_deepseek_command` returns `["--profile", "headless", "--patch", str(run_dir / "credentials.patch.yml"), "--json"]`, then the existing `--session-id` and `--model` additions.
- `_deepseek_env` info: also record `"credential_store": True`, so the info dict is `{"permission_mode": ..., "credential_store": True}`.
- The runner never reads, copies or prints the key or `.credentials.yaml`, and never edits files under `~/.dsh`.
- Tests: the argv contains `--patch` followed by the path of a file inside the run artifacts whose content equals the patch; `~/.dsh` is not touched; update assertions that pin the old argv or info dict.
- Docs: in the DeepSeek section of `runtime.md` say the key saved in the web Models page is used (through the per-run patch, without changing the user's profile), that `DEEPSEEK_API_KEY` in the environment is the alternative, and that this overrides the headless default of using launch-time credentials only. Replace the live verification sentence with: on 2026-12-01, dsh 0.2.2-rc.5 on Windows answered a headless turn with the key saved in the web UI. In `CHANGELOG.md` add one line under `[Unreleased]` / `### Fixed`, and remove any other statement there or in `runtime.md` that says no DeepSeek turn has completed.

## 9. DeepSeek: review format and observed sandbox (added 2026-12-01)

A live review completed the turn but answered in Markdown, because the prompt carries no output schema.

- `runner.py`: set `"schema_in_prompt": True` in `PROFILES["deepseek"]`. In `_parse_deepseek_result` only, parse the review with `_closing_json(text)` instead of `parse_kimi_json(text)` (it also accepts prose followed by one JSON object that ends the reply). Set `"root_note": True` too.
- Test: the prompt sent to the fake dsh contains `"required":["verdict"` and `REPO ROOT (absolute)` (check the run's prompt.txt); a build prompt does not contain `"required":["verdict"`.
- `runtime.md`, DeepSeek section: add `--patch <artifacts>/credentials.patch.yml` to the Launch command; add that on 2026-12-01 with dsh 0.2.2-rc.5 on Windows the `read-only` preset still lets the model run `pwsh` commands that read (a live review ran `git` and `Get-ChildItem`), while two `pwsh` writes (inside and outside the repository) and one `write` tool call were denied and no file appeared; read access outside the repository and network access were not tested, and the credential file is readable by the same user. Say the schema is pasted into the prompt.

# trident-loop

[![ci](https://github.com/RogerioTrani/trident-loop/actions/workflows/ci.yml/badge.svg)](https://github.com/RogerioTrani/trident-loop/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

trident-loop is a skill for coding-agent CLIs. You write a plan with the agent you are already talking to. A different provider reviews it and has to back each finding with evidence, a builder you choose implements it, and a fresh session of another provider inspects the final diff. It works with eight CLIs: Claude Code, Codex, Kimi Code, DeepSeek Harness, qwen-code, OpenCode, Qoder CLI and Antigravity CLI.

It is adapted from [chaseai-yt/claudex-loop](https://github.com/chaseai-yt/claudex-loop) (MIT), which supports two providers, Claude and Codex.

```mermaid
flowchart LR
    R[Host scouts code and context] --> Q[Settle material decisions]
    Q --> P[Write plan and acceptance checks]
    P --> V[Other provider reviews]
    V -- Revise --> A[Host arbitrates and updates]
    A --> V
    V -- Approved --> B[Authorized builder implements]
    B --> T[Host runs proof checks]
    T --> I[Other provider inspects final code]
    I --> H[Present diff and remaining findings]
```

## Why a different provider

Each model family has its own blind spots, and a review only counts when the reviewer could not have written the plan itself, so the reviewer always comes from another provider. Every run records who planned, reviewed, built and inspected, which model was requested and which one actually answered, and the evidence behind each finding.

## Provider support

| Provider | CLI | Host | Review / Inspect | Build | Boundary | Live verification |
|---|---|---|---|---|---|---|
| Claude | `claude` | yes | yes | yes | safe mode, `Read/Glob/Grep` only | Live-tested (upstream baseline) |
| Codex | `codex` | yes | yes | yes | read-only / workspace-write sandbox | Live-tested (upstream baseline) |
| Kimi | `kimi` | yes | yes | yes | agent-file allowlist + audited stream + path scope | CLI verified; review path not live-tested |
| DeepSeek | `dsh` | best-effort¹ | yes | yes | `DSH_PERMISSION_MODE=read-only` sandbox preset | One live plan review and resume (Windows) |
| Qwen | `qwen` | yes | yes | yes | `--safe-mode` + `--exclude-tools` + audited stream | One live build, review and inspection via the runner (Windows) |
| OpenCode | `opencode` | yes | yes | yes | `plan` agent + audited stream | Live runs refused by the audit (tool calls); no completed review |
| Qoder | `qoder` | yes | yes | yes | read-only tool list + audited stream | One live plan review and resume (Windows) |
| Antigravity | `antigravity` | yes | yes | yes | `plan` mode + sandbox + audited stream | One live plan review and resume (Windows) |
| OpenCode paste-only | `opencode-paste` | no | yes | no | prompt-only: plan and diff pasted, empty cwd, JSON-only reply | One live plan review (Desktop CLI, beam-free, Windows) |

¹ dsh has no native skill directory. To host the loop there, point an `AGENTS.md` at the skill (see below); otherwise use DeepSeek only as reviewer, builder or inspector.

Default roles come from the pipeline order claude → codex → kimi → deepseek → qwen → opencode → qoder → antigravity. The reviewer is the first provider that is not the host, the builder is the host, and the inspector is the first provider that is not the builder. You can override any of them (see "Role dialogue" below).

The runner registers each provider with an explicit boundary profile, and an unknown provider name fails before anything launches. To add another CLI, implement one profile (launch flags, stream parsing, resume semantics) in `skills/trident-loop/scripts/runner.py`.

## Install

The quickest route is the [`skills` CLI](https://github.com/vercel-labs/skills). It detects which agents are installed and puts the skill in each one's global skills directory:

```
npx skills add RogerioTrani/trident-loop -g
```

Add `@v0.12.1` after the repository name to pin a release, `-a claude-code codex` to choose the agents yourself, and `--copy` for copies instead of symlinks. `npx skills update -g` updates the skill later, and `npx skills remove trident-loop -g` removes it. Set `DISABLE_TELEMETRY=1` to turn off the CLI's anonymous usage data. For the trident-loop providers it covers Claude Code, Codex, Kimi Code, OpenCode and qwen-code, but not DeepSeek Harness (see below); Qoder and Antigravity support in that tool was not checked. It can also put the skill in agents that are not trident-loop providers, such as Pi. The runner refuses those as `--host`, so run the loop from one of the eight providers. It needs Node.js. The install routes below need only Python or the agent's own plugin system.

The same checkout also installs into each CLI through that CLI's own plugin mechanism.

Claude Code, through the plugin marketplace:

```
/plugin marketplace add RogerioTrani/trident-loop
/plugin install trident-loop@trident-loop
```

Kimi Code: open `/plugins`, choose *Custom*, pick install from a GitHub URL and paste this repository's URL. Kimi reads `.kimi-plugin/plugin.json`.

Codex: clone the repository and copy the skill, or use Codex plugin packaging with `.codex-plugin/plugin.json`.

```
git clone https://github.com/RogerioTrani/trident-loop.git
python trident-loop/install.py --host codex        # copies into ~/.agents/skills
```

qwen-code: load the repository as an extension (qwen-code inherits `gemini-extension.json` support from the Gemini CLI), or copy the skill directory yourself.

```
python install.py --host qwen --dir ~/.qwen/skills   # adjust to your skills directory
```

DeepSeek Harness (dsh): to use it as reviewer, builder or inspector, install nothing; authenticate the CLI and select it with `reviewer=deepseek` or `builder=deepseek`. To host the loop in dsh, add an `AGENTS.md` to your project:

```markdown
trident-loop: harden plans with independent review before building.
Read skills/trident-loop/SKILL.md from the trident-loop repository and follow its phases.
```

OpenCode: install the skill into a directory opencode searches (`.opencode/skills`, `~/.config/opencode/skills`, or the Claude/agent-compatible skills directories):

```
python install.py --host opencode        # copies into ~/.config/opencode/skills
```

Antigravity: Google allows running the unmodified `agy` CLI headless, also from another harness. trident-loop only launches `agy`; you log in yourself and the runner never touches its credentials (see SECURITY.md).

Qoder CLI and Antigravity CLI: copy the skill with `python install.py --host qoder` or `--host antigravity`.

Any host, by hand: `python install.py --host claude|codex|kimi|qwen|opencode|qoder|antigravity [--dir PATH] [--link]`. The default directories for `claude` (`~/.claude/skills`) and `codex` (`~/.agents/skills`) are verified. The ones for `kimi`, `qwen`, `opencode`, `qoder` and `antigravity` are guesses, so for those use the plugin or extension route, or pass `--dir`.

Every provider you delegate to must be installed and signed in. The loop never calls a hosted API itself. The shared runner needs Python 3.10 or newer and has no pip dependencies.

## Usage

Start in any supported host CLI:

```
trident this feature — plan and implement it
trident this plan, mode=review, plan=docs/migration.md, rounds=3
trident this feature, builder=codex, reviewer_model=gpt-6-astra
trident this tax-calculation module, reviewer=qwen, rounds=8
```

`gpt-6-astra` is only an example; pass any model your CLI and account accept.

| Argument | Default | Meaning |
|---|---|---|
| `mode` | `full` | `review` starts from an existing plan |
| `plan` / `log` | `PLAN.md` / `PLAN-REVIEW-LOG.md` | Plan path and append-only decision log |
| `builder` | host | Provider implementing the plan |
| `reviewer` | pipeline default | Chosen per round; swappable between rounds |
| `providers` / `PROVIDER_ORDER` | `claude,codex,kimi,deepseek,qwen,opencode,qoder,antigravity` | Pipeline used to resolve default roles |
| `rounds` / `MAX_ROUNDS` | `5` | Default round budget; user extension is honored and recorded |
| `inspect` | `on` | Final independent inspection; `off` is an explicit, logged opt-out |

### Role dialogue

The host stops to ask at each role decision: the first reviewer, a reviewer swap between rounds, the builder and the inspector. It recommends the pipeline default unless you already gave a standing instruction such as "tax reviews go to qwen" or "always follow the pipeline". You can deviate at any point, and the log records each deviation with its reason; a deviation never becomes the new default on its own. Swapping reviewers starts a fresh session that carries every earlier finding and how it was handled, and the round count keeps going. The final approval is the last reviewer's verdict on the final plan, bound to that plan's hash.

### What an approval means

The runner accepts a review only when the CLI turn completed and the output parses as a structured review with a verdict, findings backed by evidence, coverage and limitations. An empty output file or a session-start event does not count. The approval stores the plan's SHA256, so any later edit to the plan voids it. A `BLOCKED` verdict, a failed process or an exhausted round budget is reported to you and never turned into an approval. A review with zero findings is valid, but it does not prove the plan is correct.

## FAQ

### How do I get a second AI to review my Claude Code or Codex plan?

Install trident-loop in the CLI you plan with, install and sign in to at least one other supported CLI, and ask for "trident this feature" or "trident this plan". The first provider in the pipeline that is not your host reviews the plan, so a plan written in Claude Code goes to Codex by default. Pass `reviewer=` to pick another one.

### How many CLIs do I need?

Two. The reviewer must be a different provider from the host, and the inspector must be a different provider from the builder. With only Claude Code and Codex installed, for example, Claude plans and builds while Codex reviews and inspects.

### Does it call any API or need API keys?

No. The runner starts the CLIs you already have installed and each one uses its own sign-in. trident-loop never reads or stores keys. Every review, build and inspection runs on your accounts, so it spends the quota or credits of each provider you delegate to.

### Can I use it on a plan I already wrote?

Yes. `mode=review` loads your plan, asks only about material gaps and goes straight to review, for example `trident this plan, mode=review, plan=docs/migration.md`.

### How is trident-loop different from claudex-loop?

[claudex-loop](https://github.com/chaseai-yt/claudex-loop) runs the same plan, review, build and inspect loop with two providers, Claude and Codex. trident-loop keeps that loop and adds a provider registry with a permission boundary per CLI, so Kimi Code, DeepSeek Harness, qwen-code, OpenCode, Qoder and Antigravity can also plan, review, build or inspect.

### Is build mode safe?

Review and inspection are read-only. Build mode lets the builder edit files and run commands without asking each time, inside whatever boundary its CLI offers, and Qwen has no filesystem sandbox at all. Build in a repository you can reset, with no production credentials in the environment. Details are in [SECURITY.md](SECURITY.md).

### Which providers have been tested against the real CLI?

Claude Code and Codex were live-tested in the upstream baseline. For Kimi Code the CLI surface was checked against the installed binary, but no full review has run yet. OpenCode ran two live plan reviews under its `plan` agent. The model called `bash` and read files in both, and the runner refused both runs, so no OpenCode review has completed on that path. The paste-only profile, `opencode-paste`, completed one live plan review on a throwaway plan with the OpenCode Desktop CLI and the free `opencode/beam-free` model on Windows. Its inspection path has not run live. qwen-code completed one build, one plan review and one inspection through the runner on a throwaway repository. DeepSeek Harness completed one live plan review and one resume on Windows; inspection and build have not run live. Antigravity CLI completed one live plan review and one resume on a throwaway repository, after refused or hollow runs led to fixes; its inspection and build paths have not run live. Qoder CLI completed one live plan review and one resume on a throwaway repository, after four refused runs led to fixes; its inspection and build paths have not run live. The automated tests cover every profile with fake CLIs. The "Live verification" column above and `references/runtime.md` have the details.

## Development

```
python -m unittest discover -s skills/trident-loop/scripts -t skills/trident-loop/scripts -v
```

The suite runs against fake CLI processes and covers every boundary, audit, resume and failure path without spending model quota. CI runs it on Windows, macOS and Linux. Run live smoke tests only in throwaway fixtures, with an explicit model. Each provider's verification status and boundary details are in `references/runtime.md` inside the skill.

## History and credits

This repository began as a customization of [claudex-loop](https://github.com/chaseai-yt/claudex-loop) (MIT, © Chase AI) that added Kimi Code as a third provider. Later the role model became a provider registry with a boundary profile per provider, and DeepSeek Harness and qwen-code joined. The upstream repository documents its own history (it was previously `grill-me-codex` and then `crucible`). Parts of the runner and the skill text come from claudex-loop and stay under its MIT license and copyright.

`ADR-FORMAT.md` and `CONTEXT-FORMAT.md` are adapted, via claudex-loop, from [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT, © Matt Pocock). Upstream's legacy interview skills are not included here.

## Security

Review and inspection are read-only. In build mode the builder can edit files and run commands without asking for each action: Codex runs with `approval_policy="never"`, Qwen with `--approval-mode yolo` and OpenCode with `--auto`. trident-loop adds no isolation of its own on top of each CLI's boundary, so build in a repository you can reset and keep production credentials out of the environment. [SECURITY.md](SECURITY.md) covers the trust model and how to report a vulnerability.

## Disclaimer

This project is not affiliated with, endorsed by or sponsored by Anthropic, OpenAI, Moonshot AI, DeepSeek, Alibaba, the Qwen team, the OpenCode project, Qoder or Google. Product names are trademarks of their owners. You are responsible for the CLIs you install and the code you run, so read each provider's permission boundary in `references/runtime.md` before you delegate work.

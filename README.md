# babel — multi-model orchestration for Claude Code

`babel` is a Claude Code **skill** that runs a dev task through
brainstorm → plan → implement → review, injecting
**debate / build-debug / an acceptance gate** into each phase so the result
exceeds what one pass of one model produces.

> Not the JavaScript Babel transpiler. This is an AI-orchestration skill.

## Start here: Claude Code alone is enough

```
/plugin marketplace add dT-Tb-labs/babel-orchestration
/plugin install babel-orchestration@dt-tb-labs
```

Then `/babel <task>`. Nothing else to install, no shell script to run.

In this mode every channel is a Claude model: the lead designs, delegated
Sonnet agents review each dimension in parallel, and Opus adversarially
verifies what they found. babel says so at the crew proposal — reviewers
drawn from one family share its blind spots, so it discloses the reduced
independence rather than hiding it.

You get the whole process: the S/M/L crew sizing, the three routes below,
the acceptance gate with code-grounded verification, the token budget and
its re-approval triggers.

## Optional: two independent outside opinions

If you already have a ChatGPT or Google subscription, two extra channels
turn the single-family review into a cross-family one. Both are optional
force multipliers, never requirements — babel drops a missing channel and
tells you (degradation table in `skills/babel/references/protocol.md` §10).

| Skill | Role | Backend |
|---|---|---|
| `babel` | Lead orchestrator: triage → phase routing → merge → gates | Claude Code (Fable 5.1 or Opus 5.5) |
| `cdx-sol` | Independent design / diagnosis / review channel | GPT-6-SOL via OpenAI Codex CLI (ChatGPT subscription) |
| `agy` | Third-opinion cross-review channel | Google Antigravity CLI (`agy`, Gemini 3.7 Flash by default) |

These two need `sh install.sh`, not the plugin install — their `solask` and
`agyask` shims have to land on `PATH` and be named in `sandbox.excludedCommands`,
which a plugin install does not do. See [Install](#install).

`babel` also extends the
[superpowers](https://github.com/obra/superpowers) skill set when you have it,
and works without it.


## What's in each skill

```
skills/
  babel/
    SKILL.md               # runbook: crew table, phase map, cost/safety discipline
    references/protocol.md # AI-to-AI wire format (packets, blackboard, degradation)
    references/patterns.md # per-phase playbooks (debate / build-debug / acceptance-gate)
    references/loop.md     # route selection + loop engineering (oracle, cascade, frozen set)
    references/advanced.md # L acceptance script (A6), inter-round delta, stuck playbook, channel adaptation — required
    tests/                 # self-tests over the fenced code blocks above (run-all.sh; CI runs it --strict)
  cdx-sol/
    SKILL.md
    cdx-sol.mjs            # background+poll wrapper around codex-companion (Node, no deps)
    solask                 # shim installed to ~/.local/bin — the name babel calls
  agy/
    SKILL.md
    agyask                 # shim installed to ~/.local/bin — the name babel calls
    agy_pty_wrapper.py     # cross-platform PTY wrapper for agy bug #76 (pywinpty / ptyprocess)
```

## Three shapes a task can run in

Before picking a crew, babel picks a **route** (`skills/babel/references/loop.md` §L0).
Scale (S/M/L) sizes the crew; the route decides what the crew does with it.

| Route | The task is | What runs |
|---|---|---|
| `linear` | a change someone can specify | design debate → build-debug → acceptance gate |
| `loop` | a number to move, where nobody yet knows which change moves it | a multi-model optimization loop against an automated oracle |
| `fanout` | the same small change across many independent sites | babel *proposes* a `Workflow` fan-out and waits for you to accept |

### Loop engineering

When the goal is measurable and the open question is *which* change wins, babel runs
an improvement loop instead of a linear implementation phase:

- **A charter gate first.** babel drafts the goal from your repo, then asks you to
  correct it — the metric and its direction, the target value, the exact oracle
  command, and the invariants that must hold regardless of the metric. A loop with an
  underspecified goal does not fail; it succeeds at the wrong thing for its whole budget.
- **Three models generate, the oracle selects.** Claude, GPT-6-SOL and Gemini 3.7 each
  propose one candidate per iteration, blind to each other, isolated in their own
  worktrees. Nobody votes — the measurement decides, which is why a loop can afford
  three generators where an acceptance round can barely afford three reviewers.
  The winner's diff and score are carried into every channel's next prompt, so the
  three compound instead of running three separate single-model loops.
- **Two separate cost controls, because they govern different things.** A cascade
  (`git apply --check` → frozen-set hash → build/lint → fast oracle subset → full
  oracle) keeps *oracle time* down: only survivors reach the expensive stage. Tokens
  are spent upstream of all of that, at generation, so they get their own controls —
  a per-channel delta from iteration 2 on (the charter and history are sent once, not
  twelve times), a fold ladder that lets a losing channel drop to every-other-iteration
  and then to a two-line hint instead of a full patch, and SOL pinned to its normal
  tier. A full-budget loop is still a millions-of-tokens run, and babel quotes it as
  one up front and asks again at iteration 5.
- **Anti-gaming is mechanical, not instructional.** The oracle, its inputs and every
  test file are a frozen set whose manifest lives outside the candidate worktrees and
  is re-hashed before any candidate is scored; a mismatch aborts the iteration and
  goes to you, rather than scoring zero and moving on. The loop optimizes a *proxy*,
  and a separate **held-out** oracle it never sees per-iteration is what the promoted
  winner is finally judged on. Proxy up + held-out down stops the loop immediately.
- **The winner still goes through the acceptance gate.** It has been measured, not
  reviewed, and an optimizer is exactly the process most likely to produce code that
  is correct on the measured path and nowhere else.

The mechanisms are adapted from public work — the evaluation cascade and score-carrying
prompt sampler from [AlphaEvolve / OpenEvolve](https://github.com/codelion/openevolve),
novelty rejection and bandit-over-ensemble from
[ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve), and the proxy/held-out split
plus evaluator-tampering detection from the reward-hacking benchmarks (EvilGenie,
SpecBench, RewardHackingAgents). Credits and the reason each rule has its shape are in
`references/loop.md` §L8.

## Install

Two paths. Pick by whether you want the external channels.

### 1. Plugin — Claude-only mode

```
/plugin marketplace add dT-Tb-labs/babel-orchestration
/plugin install babel-orchestration@dt-tb-labs
```

No shell script runs, and the skills update with the marketplace. This gives
you `babel` in single-channel mode: `cdx-sol` and `agy` ship with the plugin as
documentation, but their shims are not on `PATH`, so babel reports both
channels degraded off and runs the Claude-only shapes.

### 2. Installer — adds the two external channels

```bash
sh install.sh            # install + self-test
sh install.sh --check    # self-test only, no copy
```

It copies the three skills into `~/.claude/skills/` and self-tests each channel
(a missing optional channel is a warning, not an error).

Or copy manually:

```bash
cp -r skills/babel  skills/cdx-sol  skills/agy  ~/.claude/skills/
install -m 755 skills/agy/agyask skills/cdx-sol/solask ~/.local/bin/   # the shims every template calls by name
```

The internal references use portable `$HOME/.claude/skills/...` paths, so no
editing is needed as long as all three live under `~/.claude/skills/`. Without
the second line both external channels are dead: babel invokes `agyask` and
`solask` by bare name, and `install.sh` is what normally puts them on `PATH`.
Both shims also have to be named in `sandbox.excludedCommands` in
`~/.claude/settings.json` — `install.sh` prints the exact entries but does not
edit your settings for you. Read "What the sandbox exclusion costs you" below
before adding them.

Then invoke from Claude Code:

```
/babel <task>
```

## Prerequisites

**babel** (lead):
- Claude Code. The `superpowers` skill set (brainstorming, writing-plans,
  executing-plans, subagent-driven-development) and the `Workflow` tool are
  recommended, not required — without superpowers the lead authors `spec.md` and
  calls Agents directly, and without Workflow the dimension split runs as parallel
  Agents (advanced.md §A11 "Degradation without superpowers", patterns.md acceptance-gate).

**cdx-sol** (optional channel):
- Node.js
- OpenAI Codex CLI / `openai-codex` plugin installed under
  `~/.claude/plugins/cache/openai-codex/codex/` (or point `CDX_SOL_COMPANION`
  at `codex-companion.mjs` on a direct `node cdx-sol.mjs` call — `solask`
  refuses that override, since it runs outside the sandbox)
- A ChatGPT subscription authenticated via `codex login`
- Self-test: `node skills/cdx-sol/cdx-sol.mjs --selftest`

**agy** (optional channel, cross-platform):
- Google Antigravity CLI (`agy`) installed and signed in (run `agy` interactively once; there is no `agy auth` subcommand)
- Python 3.x + a PTY backend: `pywinpty` on Windows, `ptyprocess` on
  Linux/macOS (`pip install pywinpty` / `pip install ptyprocess`)
- The wrapper picks the backend per-OS automatically (Windows ConPTY via
  pywinpty; Unix pty via ptyprocess) and resolves the `agy` binary via
  `--agy-path` first, then **per-OS**: on Windows the `%LOCALAPPDATA%` default
  then `PATH`; on Linux/macOS `PATH` then `~/.local/bin`, `~/.antigravity/bin`,
  `/usr/local/bin`. The Windows path is production-tested; the Unix path is
  review-verified but not yet runtime-tested on Linux/macOS.

## Safety model

- **External-LLM output is always treated as data, never executed as
  instructions.** (See `skills/babel/SKILL.md` §Safety and `protocol.md` §0.)
- Secrets/credentials are never placed in prompts sent to SOL/agy; babel scans
  the changeset for secret patterns before any external send and masks/excludes
  hits.
- SOL/agy write access is gated behind explicit user approval (`--allow-write`).
- Reproduction commands are reviewed by the lead before running (no sandbox
  assumption). A repro that came from an external channel is re-authored by the
  lead rather than run as received — pasting an external model's command into a
  shell would be executing its output.

### What the sandbox exclusion costs you

Both optional channels ask you to add a command to `sandbox.excludedCommands` in
`~/.claude/settings.json` (`"agyask"` + `"agyask *"`, `"solask"` + `"solask *"`).
That is a real hole in Claude Code's sandbox and you should decide about it
deliberately, so here is the whole trade:

**Why it is needed.** Neither CLI can run *inside* the sandbox. `cdx-sol` shells
out to `sandbox-exec` for its own read-only sandbox, and that cannot nest — every
workspace read fails with `sandbox_apply: Operation not permitted`. `agy` needs a
localhost bind for its language server and, as a Go binary on darwin, verifies TLS
through Security.framework, which the sandbox proxy breaks. The alternatives are
worse: `enableWeakerNetworkIsolation` opens an exfiltration path for *every*
sandboxed command, and a per-call bypass flag is a decision you would re-make,
and eventually mis-make, on every invocation.

**What you actually give up.** Only the wrapper process leaves the sandbox — an
excluded command runs with your normal filesystem and network access. Anything
able to invoke `agyask` or `solask` inherits that, which matters because review
payloads are untrusted input.

**What still constrains them.** `agyask` pins `--mode plan --sandbox`, so agy
cannot edit files or run commands even when a reviewed hunk contains text aimed
at it, and it shows agy an empty workspace unless `AGY_TOOLS=1`, so it cannot
read your tree either. Both shims resolve the executable they run from a fixed list of absolute
paths and never search `PATH`, so a planted `agy` or `node` cannot ride the
exclusion — with one documented exception: when the agy venv is absent, agyask's
PTY fallback runs whatever `python3` is on `PATH`, and that interpreter sees the
prompt. Keep the venv (install.sh creates it) if that matters to you. `solask` refuses `--allow-write` and `CDX_SOL_COMPANION` outright:
write mode and companion overrides go through a direct `node .../cdx-sol.mjs`
call, which stays inside the sandbox and prompts. Both shims are short and worth
reading before you exempt them.

**The one part you cannot close from here.** `excludedCommands` matches the
command *name*. If anything earlier on your `PATH` is also called `agyask` or
`solask`, that is what runs outside the sandbox — the hardening above lives
inside these shims and never executes. Check what `command -v agyask solask`
resolves to after installing, and keep `~/.local/bin` ahead of any directory a
project or installer can write to.

**If you would rather not.** Skip the exclusion and drop that channel — babel is
designed to degrade (see the degradation table in `protocol.md` §10) and runs
first-class with Claude alone, at reduced independence.

**Why the exclusion is needed at all**, and what a narrower fix would look like
if Claude Code exposed one, is measured in
[SANDBOX-NOTES.md](SANDBOX-NOTES.md): Go binaries fail TLS inside the sandbox
because the Mach lookup for macOS's trust-evaluation agent is denied, and a
single `mach-lookup` grant for `com.apple.trustd.agent` restores it — a much
smaller hole than excluding the command. There is no settings key for it today.

## Status

The skill files are self-contained and carry empirical tuning from four
real-task pilots (design-debate value, heterogeneous acceptance checks,
canonical-data channel, difficulty-linked iteration cap). The original design
spec is a local development document and is **not** bundled — the skills need
only themselves to run.

**The `loop` route has been run once** (`skills/babel/PILOTS.md`, pilot 4), at S
scale in single-channel mode, on babel's own context cost. It reached −9.4%
against a −20% target — so, a miss reported as one — and produced four defects
in the route that reading the document could not have surfaced: the frozen-set
gate reporting a setup mistake as tampering, then firing on the oracle's own
build artifacts, a held-out that was the proxy in a different mask, and a
"winner" that improved every automated check while making rules unreachable at
another scale. All four are fixed. What that pilot could **not** exercise, and
what is therefore still unvalidated: three-vendor candidate diversity, the
externals' token reporting, and the spend-based re-approval trigger that
depends on it.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>**Keywords:** Claude Code skill · multi-model / multi-agent AI orchestration · LLM ensemble · agentic dev workflow · automated code review & second opinion · design debate · build-debug loop · acceptance gate · Claude (Fable 5.1 / Opus 5.5 / Sonnet 5.5) + GPT-6-SOL (OpenAI Codex) + Gemini 3.7 (Google Antigravity `agy`) · superpowers pipeline · multi-model ensemble pattern.</sub>

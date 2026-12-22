# DEV Framework

![DEV Framework](assets/banner.svg)

[![CI](https://github.com/trenthalden/dev-framework/actions/workflows/verify.yml/badge.svg)](https://github.com/trenthalden/dev-framework/actions/workflows/verify.yml)
![version 1.7.1 beta](https://img.shields.io/badge/version-1.7.1%20beta-6E56CF)
![license MIT](https://img.shields.io/badge/license-MIT-6E56CF)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-6E56CF)

**Stop vibecoding chaos with an AI-native workflow that keeps architecture, use cases, tests, and documentation connected.**

This is the first, foundational version of my method for building software with AI agents: free, open and usable on its own. It is also the first of three steps:

| Step | What it is | For | Price |
|---|---|---|---|
| 1. **DEV Framework** (you are here) | the foundation: connected project documents and proof gates | one repository, any coding agent | free, MIT |
| 2. [vibe-relay](https://github.com/trenthalden/vibe-relay) | the community demo of DF next: its basic loop as a Hermes plugin | one repository in Hermes Agent | free, MIT |
| 3. [DF next](#df-next-the-full-version) | the full system: many projects, models and computers from one control room | your whole portfolio or team | paid, on request |

Each step works without the next one. For DF next access, [contact me](https://www.linkedin.com/in/lmofficial/).

## Why this exists

An agent that sees only the current code spends the next session recovering decisions that were already made. The goal of DEV Framework is to recreate the order in the diagram: read the prepared documents, develop, prove the change with tests, deliver, and crystallize what changed. The next session starts from that record instead of reconstructing it.

![Development cycle](assets/development-cycle.svg)

The project stores what it is for, what must not break, and how those claims are checked. An agent can read that context instead of reconstructing it from code alone. It does not mean the agent may change the project without a person accepting the result.

Two results you can see:

- architecture, use cases, tests, and docs stay linked, and `doctor` names a broken link;
- a reply has two equal blocks, in this order: `🛠️ Tech`, then `💬 Message`. Tech is the agent context. Message is for a person and must stand on its own.

**[Run the demo](#run-the-demo).** Installation is the first command in that demo.

Maintained by Trent Halden. Version source: [VERSION](VERSION). Changes: [CHANGELOG.md](CHANGELOG.md).

## Security and scope

Python 3.10+ and Git. The framework itself is the Python standard library only. No pip install.

| Question | Answer |
|---|---|
| What can it change? | Files inside the target project you name. A preview (`--dry-run`) writes nothing. |
| Network | Installing from GitHub needs network. There is no telemetry and no background process. |
| Session start | In a Claude Code or Cursor framework project, one hook runs the plugin's own code, then `git fetch` on that project's upstream. Nothing is uploaded. If fetch fails, the brief says the upstream was not checked. |
| Where data sits | In the target project. An optional Devlog stays local and is git-ignored on a public repository. |
| Removal | There is no uninstaller. Delete the files the preview listed, after you review them. An update does not delete a file the package stopped shipping; it reports it and keeps it. |
| Platforms | Package tests run in CI on Windows and Ubuntu, Python 3.10 and 3.13. A live plugin walkthrough was done on Windows. The package tests also passed on one Mac (macOS 26, Python 3.14) on 22 December 2026; macOS is not in CI. |
| Secret scan | A text heuristic. Not a security audit. History and built artifacts are not scanned. |
| Vulnerability reports | No private channel is configured. See [SECURITY.md](SECURITY.md). Do not put secrets in a public issue. |

Codex and OpenCode do not have a native adapter in this version. An agent with a shell can run the same scripts. That is not a tested host integration.

## Run the demo

Use a new empty directory. The name below is synthetic. Do not point it at a project that already has files you care about.

```text
python scripts/install.py --target /tmp/field-notes --name "Field Notes" --profile generic --scale "1 user" --kind product --no-devlog --dry-run
```

Captured on 24 September 2026, Windows, from this tree: exit 0, the output ended with `PREVIEW ONLY`, and the target directory was not created.

Remove `--dry-run` to install. The installer then prints `Installed. Run doctor: scaffold is NOT a configured/verified project.`

```text
python .devframework/check.py doctor
```

A fresh project is supposed to stop here. Captured output:

```text
SETUP: Configure build command or a build_not_applicable reason
SETUP: Configure test command as an argv that prints a TESTS line, e.g. ["{python}", "-B", ".devframework/run_unittest.py", "--start", "tests", "--jobs", "auto"] (a bare `python -m unittest` or `pytest` passes doctor but fails finish: no TESTS line)
SETUP: Fill project facts in PROJECT.md
SETUP: Fill project facts in docs\ARCHITECTURE.md
STRUCTURE OK; PROJECT NOT READY (configuration required)
```

Exit code 2. Fill the named facts and set the test command. `doctor` can then print:

```text
DOCTOR READY: structure/configuration only; build/tests have not run
```

Exit code 0. That line does not mean the tests ran.

Remove the `Test` field from one use case and run `doctor` again. Captured output:

```text
ERRORS: Use case has no Test field: UC-001
STRUCTURE FAILED
```

Exit code 1. Restore the field. The check names the case; it does not fix it.

The same shape, as a reply must use it:

```text
🛠️ Tech
doctor exit 1. ERRORS: Use case has no Test field: UC-001

💬 Message
The check stopped because use case UC-001 no longer says how it is tested. Restore that field, then run doctor again.
```

## Machine-readable navigation (`--json`, 1.7+)

Orchestration tools can read project rules without parsing Markdown. With DEV Framework
≥ 1.7.0 installed, these commands print one JSON object (UTF-8) and exit 0, or an error
object on exit 2 (`missing_file` / `bad_config` / `bad_args`):

- `python .devframework/navigate.py health --json [areas]` — healthcheck rows for SCOPE plus the named areas
- `python .devframework/navigate.py health --paths P [P ...] --json` — areas from the optional `areas` map in `.devframework/project.json` (glob → UI/JOB/…); unmatched paths are listed in `unmapped`
- `python .devframework/navigate.py known-errors --json [--terms …] [--text-file F] [--paths …] [--limit N] [--full]` — ranked candidates (`ke-lexical/1`); or `--ids` for cited blocks in input order; or `--areas A[,B…]` for blocks linked to those health areas (cited rule id or `**Rules:**` / `**Areas:**`)
- `python .devframework/navigate.py ids --check ID [ID ...] --json` — known vs unknown across known errors, health rules, use cases and requirements

Without `--json`, existing text output is unchanged. `navigate.py contract` names the same JSON entry points in one line.

## Two ways in

Neither route is hidden. The demo above is the short way to see a result before you point the framework at code you maintain.

| Route | First command |
|---|---|
| New project | `python scripts/install.py --target /path/to/new-project --name "New Project" --profile generic --scale "1 user" --kind product --dry-run` |
| Existing project | The same command, with that project's directory as `--target`. An existing `AGENTS.md` or `CLAUDE.md` stops the install before it writes. |

Both commands are previews until you remove `--dry-run`. Details, including Hermes and Claude Code: [docs/QUICKSTART.md](docs/QUICKSTART.md).

## What a project receives

Rules, a project fact file, a use-case catalogue, and small checks. No application runtime is installed.

| Kind | For | What `finish` proves |
|---|---|---|
| product | software that will have users | counted tests: more than zero ran, none failed |
| tool | one script or utility | the tool run on 1–3 examples |
| explore | not yet known | optional; without tests, `finish` says behaviour is not proven |

`testing` in `.devframework/project.json` is `lean` or `advanced`. Lean is one scenario test per promise a person can see, through the real entry point. Advanced is the stricter set, and `commit-check` refuses a use case that has no test. The installer recommends from kind and scale. The person decides.

## Customize safely

These are the supported switches in this version. There is no switch that turns `doctor` off.

- `--kind product|tool|explore` chooses the document set. A project can grow toward `product`. It does not shrink.
- `testing` chooses lean or advanced. At 10,000 users or more, lean prints a warning. It does not change the setting for you.
- `<!-- under-construction: reason (until YYYY-MM-DD) -->` on its own line in `PROJECT.md` or `docs/` skips that document's checks until the date. `doctor` names it on every run. Secrets, tests, and required files are still checked.
- `.devframework/project.json` holds the build and test commands. You review those commands. `doctor` does not sandbox them.

A profile selects a workflow. It cannot weaken the checks. Per-rule on/off switches are not in this version.

## Hosts

| Host | Install | Canonical command |
|---|---|---|
| Hermes Agent | `hermes plugins install trenthalden/dev-framework`, then `hermes plugins enable dev-framework` | tools `df_init`, `df_check`, `df_nav` |
| Claude Code | `/plugin marketplace add trenthalden/dev-framework`, then `/plugin install dev-framework@dev-framework` | `/dev-framework:df-init`, `/dev-framework:df-check`, `/dev-framework:df-nav` |
| Cursor | copy the repository into `~/.cursor/plugins/local/dev-framework`, then restart Cursor (Marketplace listing not published yet) | skills `df-init`, `df-check`, `df-nav` |
| Any agent with a shell | clone this repository | `python scripts/install.py`, then `.devframework/check.py` |

Plugins load at process start. The Hermes desktop app needs a restart after enable. The Claude Code and Cursor hooks are silent outside a framework project, and they do not execute code from the repository you opened. Cursor sometimes drops a session-start hook's context; then the agent still reaches the brief through `AGENTS.md`.

## Limits

- `doctor` checks structure and the links it knows about. It does not know whether a use case describes the right store, or whether the tests test the right behaviour.
- `finish` runs the commands configured in the project. A green `doctor` is not a green `finish`.
- Recorded plugin-versus-skills numbers are in [evals/RESULTS.md](evals/RESULTS.md). The skills rows list grok-4.6 and the plugin rows list gpt-5.6-terra, so those ratios are not a same-model result.
- This release has 33 package tests. They cover the installer, the gates, navigation and the session hook, not the quality of your project.
- The badge above shows the latest CI run on Windows and Ubuntu, Python 3.10 and 3.13.

## DF next: the full version

DEV Framework is the free foundation: one repository, its documents and its gates. **DF next** is the full system built on top of it, for running several AI-built projects at once. It is a paid product with a private repository.

**[Message me on LinkedIn](https://www.linkedin.com/in/lmofficial/)** for a demo, access, or help setting it up for your team. Repository: [trenthalden/df-next](https://github.com/trenthalden/df-next) (private, so GitHub shows 404 until you are given access).

**Try the basics first.** The core loop of the DF next prototype is free for the community as the Hermes plugin [vibe-relay](https://github.com/trenthalden/vibe-relay), listed in the official Hermes plugin catalog: it hands coding to a cheaper model when your quota runs low, accepts work only after a green gate on the real diff, pauses at the limit and resumes after the reset, and runs a night shift with a morning report.

![DF next: questions and acceptance on the left, project status, quotas and computers on the right](assets/df-next-monitor.png)

*The real DF next interface with demo projects. The interface is in Russian today; the text here is translated.*

**One screen for every project**

- A desktop monitor for macOS: which projects are working, waiting for you or done, who works on what and for how long.
- A small always-on-top widget with a global hotkey: today's budget per account and the load of every computer.
- Model quotas per account: 5-hour window, week and a daily budget. Unspent budget carries over to the next day.
- CPU and memory load of every connected computer.
- A daily summary: tasks, chat time and agent time per project, today and this week.
- One click opens the project's latest chat. An alert with a countdown appears when an agent needs your approval.

![DF next widget](assets/df-next-widget.png)

![DF next daily summary](assets/df-next-summary.png)

**Questions and decisions that do not get lost**

- Agents ask with answer options and mark the one they recommend. You click, or write your own answer.
- The answer returns to the chat that asked, even if that chat is closed. Every answer keeps a short code, and earlier answers stay in history.
- Work that needs your decision waits in one acceptance queue: accept, request changes or ask for an explanation. An agent cannot accept its own work for you.
- Several waiting items can be combined into one acceptance pack.

**Orchestration across models and computers**

- A lead agent splits a batch and gives each part to a worker. Claude, Codex, Cursor, DeepSeek and local open-weight models are supported.
- A router picks the worker by budget and quota, with a stronger worker as a fallback when the economy one fails. You can also pick the worker yourself.
- Heavy tests, builds and Codex workers run on your other Mac or Windows computers. The exact commit is delivered there and the result comes back.
- Workers ask the lead agent instead of guessing. Only product decisions reach you.
- You can add a correction to a run that is already working.
- After two failures on the same scope, DF next asks for a better task instead of trying a third time.
- Separate git worktrees for workers, and task chains with limited retries *(beta)*.

**Acceptance by proof**

- A brief is checked before a worker starts: scope, allowed files and named tests.
- A result is accepted only if the changed files are inside the allowed scope and the named tests really ran. A missing, skipped, old or already green test does not count.
- In the first month this gate rejected 27% of 700 judged runs.
- Heavy tests wait in a queue, so several projects do not overload one computer *(beta)*.

**Night batches and long work**

- Leave a plan in the evening and agents work through it overnight. One December night was 62 agent runs across four projects.
- A chat wakes up by itself when its workers have finished and wait for review.
- Pause everything with one button and continue later from saved handoffs.
- After a night or a reboot, agents are told what time it is and which work is no longer running.
- Night mode closes extra apps and keeps the Mac awake *(beta)*. The Mac can shut down when everyone has finished.

**Documentation that keeps up**

- Two layers: what works today and what is planned, with checked Mermaid and PlantUML diagrams.
- Agents are warned when the code has moved ahead of the documents.
- A push goes out only after the documents are settled, the final gate passes and you have said so.
- The project documentation as one browsable HTML page.
- A new project in one call, with your defaults.
- An analyst role that writes down findings and open questions before anyone builds *(beta)*.

**What it needs:** [Hermes Agent](https://hermes-agent.nousresearch.com/docs) and a Mac for the monitor. Extra computers can run macOS or Windows. It also works with a single model account.

| | DEV Framework | vibe-relay | DF next |
|---|---|---|---|
| Price | free, MIT | free, MIT | paid, on request |
| Scope | one repository | one repository | many projects at once |
| Works in | Hermes, Claude Code, Cursor, any agent with a shell | Hermes Agent | Hermes Agent, with a Mac for the monitor |
| Project documents, use cases, `doctor` and `finish` gates | yes | yes, included | yes |
| Choosing a model by quota | no | your model or one cheaper executor | several accounts, worker classes and local models |
| Acceptance | gates you run | allowed paths and a green gate | also named tests that must really run, and your acceptance queue |
| Pause at the limit and resume | no | yes | yes |
| Night work | no | night shift for one repository | batches across projects and computers |
| Monitor, widget, questions with options, several computers | no | no | yes |

## Contributing

Issues and pull requests are welcome. There is no response-time commitment and no promise that a change will be accepted. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Copyright (c) 2026 Trent Halden.

This grant covers this repository. It does not cover a dependency's license, and it does not pre-approve a later module that is published separately. DF next is a separate product and is not covered by it.

Maintainer guide, including installer and host details: [MAINTAINER.md](MAINTAINER.md).

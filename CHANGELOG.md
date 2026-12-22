# Changelog

This repository uses semantic versions. `1.x` is still a beta: a minor tag in this beta has already
changed defaults. Read this file before updating. Tags use `dev-framework--vX.Y.Z`.

## Unreleased

## 1.7.1 — 2026-12-22

- Cursor session hook: read the project folder from the hook's stdin (`workspace_roots`), accept
  URI-style Windows paths (`/d:/…`) and non-ASCII folder names. Before this the hook printed nothing
  in Cursor 3.23. KE-2026-10-02-CURSOR-SESSIONSTART.
- Cursor install instructions: copy the repository; a directory junction is not loaded.
- Tests: the text output check of `navigate.py health` accepts Windows line endings, which failed CI for 1.7.0.
- README: current version, test and platform facts; DF next, the paid full version, is described.

## 1.7.0 — 2026-11-20

- Machine-readable navigation for orchestration consumers: `navigate.py health --json`,
  `health --paths … --json`, `known-errors --json` (algorithm `ke-lexical/1`) and
  `ids --check … --json`. Envelope fields `schema` + `framework_version` (from the
  installed `.devframework/manifest.json`). Text output without `--json` stays
  byte-identical to 1.6.x (API-9 / KE-2026-08-31-UPGRADE).
- Optional `areas` map in `.devframework/project.json` (glob → health areas) for
  `health --paths`. JSON is written as UTF-8 bytes to `stdout.buffer`
  (KE-2026-10-02-CONSOLE-ENCODING).
- `known-errors --json --areas A[,B…]`: deliver known errors linked to health areas
  (cited rule id or optional `**Rules:**` / `**Areas:**` line), document order, no ranking.
- Fenced Markdown examples are ignored when detecting known-error headings, healthcheck
  rows and `ids --check` sources (API-4); the template entry-format example no longer
  cites real rule ids.
- `ids --check` recognises FR/NFR definitions written as column-0 bold list items
  (`- **FR-303:** …`) in `docs/REQUIREMENTS.md`, alongside headings and table rows.

## 1.6.3 — 2026-11-10

- Security: `navigate.py` confines checklist and handoff slugs. Only `[A-Za-z0-9._-]+`, no `..`,
  no leading dot; the resolved path must stay under `docs/` (itself under the project root)
  before any read, write or unlink, including `archive`. Before this, a `../` slug could create,
  append to or delete a `.md` file outside the project. Reported in the Hermes plugin catalog review.

## 1.6.2 — 2026-11-05

- Make architecture/testing simplicity review periodic, short and part of the existing
  checklist: at outcome boundaries, after two failed correction/review rounds, or
  about 30 minutes without useful functional progress. No additional reviewer or gate.
- Prefer early authorized real-agent functional selfchecks over synthetic test matrices;
  distinguish dangerous fault-injection fixtures from permitted agent field work.
- Scope planted RED evidence to deterministic regression detectors and run the full
  gate at the completed-change boundary, not before every progress report.
- Update the shared checklist and architecture healthcheck wording; retain privacy,
  authority, data-integrity, Stop and release controls.

Fixes from installing into a content repository (KnowledgeBase, 2026-10-02):

- `install.py --help` crashed with `UnicodeEncodeError` on a cp1251 console (the `→` in `--kind` help).
  It now writes UTF-8 with replacement, as `check.py` already did; `finish` runs child commands with
  `PYTHONIOENCODING=utf-8`. KE-2026-10-02-CONSOLE-ENCODING.
- The secret heuristic accepts documentation stand-ins (`your-key`, `fc-your-key`, `<your key>`, `sk-...`, `fc-***`, `xxxx`)
  and `max_tokens: 4096`; real-shaped keys are still caught.
- New `secret_scan.exclude` in project.json: path globs left out of the worktree scan only. Doctor and
  `finish` name them every run; `commit-check` still scans those paths staged. KE-2026-10-02-SECRET-STANDINS.

## 1.6.1 — 2026-09-24

Tag `dev-framework--v1.6.1`. Public page, MIT license file, and a fix: `doctor` and package verify no longer treat a local Devlog as product documentation.

## 1.6.0 — 2026-09-23

Tag `dev-framework--v1.6.0`. Architecture healthcheck and templates for building an AI agent.

## 1.5.0 — 2026-09-23

Tag `dev-framework--v1.5.0`. Project kinds, lean/advanced testing, and a smaller gate.

## 1.4.1 — 2026-09-23

Tag `dev-framework--v1.4.1`. Fixes from the first agent-run live test.

## 1.4.0 — 2026-09-23

Tag `dev-framework--v1.4.0`. Under-construction marker. Devlog can be filled from the session log.

## 1.3.1 — 2026-09-23

Tag `dev-framework--v1.3.1`. Fixes from a live tool install.

## 1.3.0 — 2026-09-23

Tag `dev-framework--v1.3.0`. Development kinds: product, tool, explore.

## 1.2.4 — 2026-09-22

Tag `dev-framework--v1.2.4`. Counted evidence for a pytest suite.

## 1.2.3 — 2026-09-22

Tag `dev-framework--v1.2.3`. Fixes from a from-scratch Claude Code install.

## 1.2.2 — 2026-09-22

Tag `dev-framework--v1.2.2`. Package verification on Python 3.10–3.13, Linux and Windows.

## 1.2.1 — 2026-09-22

Tag `dev-framework--v1.2.1`. The session-start hook no longer runs code from the opened repository.

## 1.2.0 — 2026-09-22

Tag `dev-framework--v1.2.0`. The cost of a repeated check is part of the contract.

## 1.0.0-beta — 2026-09-22

Tag `v1.0.0-beta`. First tagged Hermes plugin beta: navigation, gates, and hostcheck.

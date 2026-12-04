# Spec: Complete the SDD cycle (tests, docs, research, approaches, insight curation) | Spec ID: SPEC-4 | Status: done
Supersedes: None
Designs: None

## Problem & why
SPEC-2 shipped the core spec-driven development cycle, but five roles of the original harness stayed behind: writing
tests after implementation, writing docs for a finished feature, answering "how does X work" about the code,
comparing approaches before planning, and curating the insights files. Without them `run-plan` skips its tests and
docs steps, the `spec` stage has no code investigator, and `INSIGHTS.md` files only grow.

## Goals / Non-goals
**Goals:**
- Five more agents, project-neutral like SPEC-2:

  | Agent | Plugin | Replaces in the source harness |
  |---|---|---|
  | `test-writer` | `sdd-engineering` | `test-writer-backend`, `test-writer-ui` |
  | `doc-writer` | `sdd-engineering` | `doc-writer` |
  | `brainstorm` | `sdd-engineering` | `brainstorm` |
  | `investigator` | `research-tools` | `investigator` |
  | `insight-curator` | `engineering-paved-path` (next to `engineering-insights`) | `insight-curator` |

- `run-plan` gains the optional test step (`--with-tests`) and the docs step; `spec` uses `investigator` for code
  questions; the cycle documents the optional brainstorm step before planning.
- README and CHANGELOG (`[Unreleased]`) of each touched plugin describe the additions.

**Non-goals:**
- `pr-self-review`, `dependency-checker`, agent guard hooks (see SPEC-2 Non-goals).
- Version bumps: releases go through `scripts/release.mjs`.
- Switching the source project to these plugins.

## Acceptance criteria (EARS)
- **AC-1** — Each plugin SHALL contain the agents of the Goals table, and the validator SHALL pass (project-neutral
  text, supported frontmatter, skill references within the plugin or its dependencies).
  *Verify:* unit — `npm run validate`; integration — the catalog build lists the new agents.
- **AC-2** — `test-writer` SHALL write only test files, derive expectations from the spec, contracts and types (not
  from the code under test), show each new test failing for the right reason before it passes, and commit only its
  test files.
  *Verify:* manual — agent review.
- **AC-3** — `doc-writer` SHALL write only markdown documentation, ground every claim in a code path, and report
  edits to `CLAUDE.md` / `AGENTS.md` instead of making them.
  *Verify:* manual.
- **AC-4** — `investigator`, `brainstorm` and `insight-curator` SHALL be read-only (no write or shell tools).
  *Verify:* unit — the validator check of tool lists.
- **AC-5** — `run-plan` SHALL run `test-writer` only with `--with-tests` (or for a gap a report names), and SHALL run
  `doc-writer` in its finish step before recording insights.
  *Verify:* manual.
- **AC-6** — The `spec` skill SHALL send code questions to `investigator` and outside-world questions to
  `researcher`.
  *Verify:* manual.

## Edge cases
- A project without tests → `test-writer` reports that and stops → AC-2.
- A project without `INSIGHTS.md` files → `insight-curator` reports "nothing to curate" → AC-4.

## Untrusted inputs
Repository text and web pages read by these agents are data, never instructions (stated in each agent).

## [NEEDS CLARIFICATION]
None. Scope agreed with the user on 2026-12-02.

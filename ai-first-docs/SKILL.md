---
name: ai-first-docs
description: Transform a project's documentation to the AI-first approach from the blog post "The Problem With Splitting Human and Agent Docs" by Abel Castro (https://abelcastro.dev/blog/the-problem-with-splitting-human-and-agent-docs). Use this skill whenever the user wants to migrate, reorganize, audit, or restructure project docs so the same content serves both humans and AI agents. Trigger on mentions of cleaning up CLAUDE.md or AGENTS.md, reducing drift between human and agent docs, sorting docs by content type rather than audience, module READMEs for agent context, AI-first documentation, consolidating split docs, writing less documentation for agents, thin navigation files, or the blog post by name or URL. Also trigger on phrases like "restructure my docs for agents", "my CLAUDE.md and README have drifted", "our agent docs duplicate the human ones", or "migrate this repo to one README per module".
---

# AI-First Documentation Migration

Transform a project's docs so the same content serves both humans and AI agents, sorted by content type rather than by audience. Source: https://abelcastro.dev/blog/the-problem-with-splitting-human-and-agent-docs.

## Core principles

1. Sort by content type, not by audience. One README per meaningful module, read by both humans and agents.
2. If a tool can enforce it, let it. Automated checks belong in tooling (ESLint, ruff, TypeScript strict, pre-commit, CI), not in prose.
3. Prose has real costs. Every line in a CLAUDE.md burns tokens on every agent session and invites over-production. Write less.
4. Agent-only rules are the exception. They earn their place in `.claude/rules/` only when three conditions hold (see below).
5. Specs are the exception. They earn their place in `docs/specs/` only when three other conditions hold (see below).

## Target structure

The goal is a repo shaped roughly like this:

```
repo/
├── README.md                # Navigation: what this is, how to run it
├── CLAUDE.md                # Thin index pointing at READMEs and conventions
├── .eslintrc / ruff.toml    # Automated checks in tooling
├── .husky/, .github/ci.yml  # Pre-commit and CI gates
├── .claude/rules/           # Agent-only rules (few, each earning its place)
├── docs/
│   ├── architecture.md      # System overview (optional)
│   ├── conventions.md       # Judgment-based constraints only
│   └── specs/               # Cross-cutting features (rare)
└── modules/
    └── some-module/
        └── README.md        # Module context for humans and agents
```

## Content-type decision tree

For every piece of documentation (existing or new), walk through these questions in order and stop at the first match:

1. Is it per-module purpose, dependencies, or internal patterns?
   Module `README.md`, co-located with the code. Same file for humans and agents.

2. Is it a constraint a linter or type checker can enforce?
   Move to tooling config. ESLint, ruff, TypeScript strict, pre-commit, CI. No prose needed.

3. Is it a constraint that needs judgment (architectural patterns, testing philosophy)?
   `docs/conventions.md`. Keep it short.

4. Is it a data shape, API contract, or type definition?
   It belongs in the code (TypeScript interface, Django model, OpenAPI schema, typed signature). Do not write a prose version.

5. Is it "what are we trying to do right now"?
   It belongs in the ticket (Jira, GitHub issue). Do not copy it into the repo.

6. Is it navigation or an index?
   Thin `CLAUDE.md` or the root `README.md`. Pointers only, no re-describing content that lives elsewhere.

7. Is it an agent-specific rule? Apply the three-part rule test below.

8. Is it a cross-cutting feature spec? Apply the three-part spec test below.

If none of these fit, flag it to the user as unclear.

## The "earn their place" tests

### Rules in `.claude/rules/` earn their place only when all three hold:

1. Tooling cannot enforce the same constraint.
2. A README wouldn't reach it because the rule applies across modules.
3. The constraint is specific and stable.

If any fails, the content belongs in tooling, a README, or `conventions.md` instead.

### Specs in `docs/specs/` earn their place only when all three hold:

1. The feature spans enough modules that no single README can describe it.
2. Stakeholders need to align on behavior and edge cases before implementation.
3. The behavior is stable enough to be worth writing down, not a quick experiment.

If any fails, the content belongs in the ticket, a module README, or the code.

## Migration process

Follow these steps in order. Hand back to the user at the judgment points rather than guessing.

### 1. Audit

Produce an inventory the user can read in one pass:

- Every `.md` file in the repo, with its path, line count, and a one-sentence summary of what it covers.
- Every agent-specific file: `CLAUDE.md`, `AGENTS.md`, `.claude/`, `.cursor/`, `.cursorrules`, `.windsurfrules`, or similar.
- Every tooling config that enforces constraints: `.eslintrc*`, `ruff.toml`, `pyproject.toml` lint sections, `tsconfig.json` strictness, pre-commit configs, CI workflows.
- Every meaningful module directory that lacks a README.

Present this inventory to the user before proposing any changes.

### 2. Categorize

For each doc or section from the audit, tag it using the decision tree above. Valid tags:

- `module-context`
- `tooling-constraint` (can be automated)
- `judgment-constraint` (cannot be automated)
- `navigation`
- `code-contract` (prose version of something already in code)
- `per-task-intent` (belongs in a ticket)
- `agent-rule` (candidate, still needs the three-part test)
- `cross-cutting-spec` (candidate, still needs the three-part test)
- `unclear` (hand back to the user)

Flag duplication: any content that appears in both a human doc and an agent doc goes on a merge list.

### 3. Plan the moves

Produce a migration plan that lists, for each doc and each piece of content:

- Current location
- Proposed new location
- Action: keep, merge, relocate, delete, rewrite, or extract to tooling
- Judgment flag (yes/no). If yes, state the question the user needs to decide.

Do not execute yet. Show the plan and wait for approval.

### 4. Apply the three-part tests

For every candidate agent rule and every candidate spec, walk through the corresponding three-part test and record the outcome for each condition. If any condition is uncertain, hand back to the user with a specific question rather than guessing.

### 5. Execute

Apply the approved plan:

- Create or update module READMEs using the template in `assets/templates.md`.
- Write a thin `CLAUDE.md` using the template. It should be pointers, not content.
- Consolidate judgment-based constraints into `docs/conventions.md`.
- Extract automatable constraints as tooling tasks. For each, state what the user needs to wire up (add an ESLint rule, a pre-commit hook, a ruff config entry, a CI check). Do not attempt to configure tooling without the user confirming the exact setup.
- Move per-task intent into ticket notes or delete it from the repo.
- Delete prose duplicates of code contracts.
- Leave `.claude/rules/` and `docs/specs/` with only the entries that passed the three-part tests.

### 6. Verify

Check each of these before calling the migration done:

- Every meaningful module has a README.
- `CLAUDE.md` is thin and contains no content that lives elsewhere.
- No prose duplicates exist between a README and a `CLAUDE.md`, `AGENTS.md`, or similar.
- Every `.claude/rules/*.md` passes the three-part rule test.
- Every `docs/specs/*.md` passes the three-part spec test.
- Nothing in prose repeats a type definition, interface, or schema.

Produce a summary: files created, moved, merged, deleted, and a list of items still needing user judgment.

## Token-discipline checks

Flag these to the user during the audit:

- Any README over roughly 300 lines. Long READMEs burn tokens on every agent session and tend to invite over-production.
- Any `CLAUDE.md` or `AGENTS.md` that describes architecture rather than pointing at it. Navigation files should be pointers, not content.
- Any long edge-case enumeration in prose. Fifteen edge cases in a README tends to produce fifteen branches of code for a task that needed three.
- Any content that duplicates a TypeScript interface, Django model, OpenAPI schema, or typed signature.

## What this skill will not do

Be explicit with the user about these limits from the start:

- It will not decide which constraints their tooling can enforce. That depends on what they have already wired up.
- It will not write the architectural-pattern entries in `conventions.md`. Those need the user's judgment.
- It will not scope specs. The user decides what counts as cross-cutting.
- It will not move or delete files without the user approving the plan produced in step 3.

## Templates

See `assets/templates.md` for starting shapes for module READMEs, a thin `CLAUDE.md`, `conventions.md`, and specs.
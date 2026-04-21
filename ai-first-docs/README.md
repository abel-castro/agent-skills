# ai-first-docs

A Claude skill that migrates a project's documentation to the AI-first approach: one README per module for both humans and agents, automated checks in tooling, and a short, earned set of agent-only rules and specs.

Based on the blog post [The Problem With Splitting Human and Agent Docs](https://abelcastro.dev/blog/the-problem-with-splitting-human-and-agent-docs) by Abel Castro.

## What it does

Given a repo with the usual mix of `README.md`, `CLAUDE.md`, `AGENTS.md`, and scattered `docs/`, this skill walks through a six-step migration:

1. Audit every markdown file, agent config, and tooling-enforced constraint in the repo.
2. Categorize each piece of content by type (module context, tooling constraint, judgment constraint, navigation, code contract, per-task intent, agent rule, or spec).
3. Plan the moves (keep, merge, relocate, delete, rewrite, or extract to tooling) and wait for approval.
4. Apply the three-part "earn their place" tests for any candidate agent rule or spec.
5. Execute the approved plan, including flagging tooling work the user needs to wire up.
6. Verify the result against a short checklist and produce a summary.

At every judgment point, it hands back to the user with a specific question rather than guessing.

## What it will not do

- Decide which constraints your tooling can enforce. That depends on what you've already wired up.
- Write the architectural-pattern entries in `conventions.md`. Those are your calls.
- Scope specs. You decide what counts as cross-cutting.
- Move or delete anything before you approve the plan.

## How to trigger it

Phrases that should reliably load the skill:

- "Migrate this repo to the AI-first docs approach"
- "Restructure my docs for agents"
- "My CLAUDE.md and README have drifted, clean this up"
- "Audit our agent docs against Abel Castro's approach"
- "Consolidate our human and agent documentation"

You can also paste the blog post URL and ask to apply it.

## Install

Drop the `ai-first-docs/` folder into wherever Claude loads skills from on your setup. For Claude.ai, that's the user skills directory. For Claude Code, place it under `~/.claude/skills/` or the project's `.claude/skills/`.

## Structure

```
ai-first-docs/
├── SKILL.md              # The skill itself: process, decision tree, tests
├── README.md             # This file
└── assets/
    └── templates.md      # Starting shapes for each doc type
```

## Notes on scope

This skill is designed to run once per project as a migration. It isn't meant to run continuously or in CI. Once your docs fit the target structure, ongoing discipline is a matter of reviewing new docs against the content-type decision tree, which is short enough to keep in your head or pin in `docs/conventions.md`.

If you find yourself running this repeatedly on the same repo, something in the team's doc habits is probably producing the drift the skill is cleaning up. Fixing that is upstream work, not skill work.

## Credit

All the thinking behind the approach is from Abel Castro's blog post linked above. This skill is a mechanical helper for applying it, nothing more.
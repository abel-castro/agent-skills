
## Content-type decision tree

For every piece of documentation (existing or new), walk through these questions in order and stop at the first match:

1. Is it per-module purpose, dependencies, or internal patterns?

   First confirm the directory is a single logical module — it owns one conceptual thing. If the directory is a *container of sub-modules* (e.g. `src/orders/` holding `orders/`, `order-mails/`, `order-approval/`, `order-blockers/`), a top-level README there over-claims: a reader will expect it to describe the whole folder. In that case either (a) keep a purpose-specific filename (`OrderStatusReadme.md`, `BillingOverview.md`) or (b) put the README inside the specific sub-module it describes.

   Otherwise: module `README.md`, co-located with the code. Same file for humans and agents.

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
- Every **symlink** under project root, `.github/`, `.claude/`, `.cursor/`, or similar agent directories (`find . -type l -not -path "./node_modules/*" -not -path "./.git/*"`). Flag them as *likely intentional aliases* and note what each one points at. Do not treat a symlink and its target as duplicate content — the symlink usually exists so a specific tool or workflow finds the file at an expected path (e.g. `.github/copilot-instructions.md` → `../AGENTS.md`). Verify purpose with the user before removing.
- Every tooling config that enforces constraints: `.eslintrc*`, `ruff.toml`, `pyproject.toml` lint sections, `tsconfig.json` strictness, pre-commit configs, CI workflows.
- Every meaningful module directory that lacks a README.

Also ask the user (if not already clear):

- **Which agent tools does the team use?** Claude Code, OpenAI Codex CLI, GitHub Copilot, Cursor, Windsurf, multiple? Different tools auto-load different files, which shapes the delivery mechanism in step 4.5.

Present this inventory (and the recorded tool list) to the user before proposing any changes.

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

Flag duplication: any content that appears in both a human doc and an agent doc goes on a merge list. Symlinks are not duplication — do not propose removing the target of a symlink on those grounds.

### 3. Plan the moves

Produce a migration plan that lists, for each doc and each piece of content:

- Current location
- Proposed new location
- Action: keep, merge, relocate, delete, rewrite, or extract to tooling
- Judgment flag (yes/no). If yes, state the question the user needs to decide.

Do not execute yet. Show the plan and wait for approval.

### 4. Apply the three-part tests

For every candidate agent rule and every candidate spec, walk through the corresponding three-part test and record the outcome for each condition. If any condition is uncertain, hand back to the user with a specific question rather than guessing.

### 4.5 Decide the agent-delivery mechanism

If the pre-migration repo had any path-scoped agent rules (`.claude/rules/*.md` with `paths:`/`globs:` frontmatter, `.cursor/rules/`, `.windsurfrules`, or similar), removing them leaves a delivery gap: content that *was* reaching agents auto-scoped by file path is now in READMEs that agents have to discover.

Don't skip this step even when no such rules existed — the same decision determines where conventions and package READMEs are loaded from.

Decide with the user, using the agent-tool list recorded in step 1:

1. **Is path-scoped loading worth preserving?** For a small repo (~3 packages, ~300 lines of combined READMEs), eager-loading everything at session start is usually fine — simpler and cheap. For a larger monorepo, lazy per-package loading saves tokens but adds per-package memory files.

2. **What delivery shape matches the tool list?**

   | Tool | Auto-loads | Path-scoped? |
   |---|---|---|
   | Claude Code | `CLAUDE.md` (root + per-directory) | Yes, per-directory |
   | OpenAI Codex CLI | `AGENTS.md` (root + per-directory) | Yes, per-directory |
   | GitHub Copilot | `.github/copilot-instructions.md` (single) | No |
   | Cursor | `.cursor/rules/*.md` with `globs:` frontmatter | Yes, by glob |

3. **Pick a shape. Common options:**
   - **Eager, single-agent:** root `CLAUDE.md` or `AGENTS.md` with `@`-imports of conventions and key READMEs. Simplest. Good for small repos.
   - **Lazy, single-agent:** per-package `CLAUDE.md` (or `AGENTS.md`) files that `@`-import the package `README.md`. Claude Code / Codex CLI auto-load these by directory. Token-efficient on large repos, extra files on small ones.
   - **Multi-agent:** combine the above with symlinks (e.g. per-package `CLAUDE.md` → `AGENTS.md`) so both tools find their expected filename, plus tool-specific config where needed (`.cursor/rules/`, `.github/copilot-instructions.md` usually as a symlink to `AGENTS.md`).
   - **Trust-based:** root navigation only; rely on agents to follow links from `AGENTS.md` / `CLAUDE.md` to per-package READMEs. Smallest footprint, no auto-loading guarantee.

Produce a small matrix showing where each agent-tool in the list lands, and present it for approval before execution. Record the chosen shape so step 5 can implement it.

### 5. Execute

Apply the approved plan:

- Create or update module READMEs using the template in `assets/templates.md`.
- Write a thin `CLAUDE.md` / `AGENTS.md` using the template. They should be pointers, not content.
- Wire up the agent-delivery mechanism chosen in step 4.5 (add `@`-imports, create per-package memory files, set up symlinks).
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
- The delivery mechanism from step 4.5 is wired up and working for every agent tool on the recorded list.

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
- It will not pick the delivery mechanism in step 4.5 unilaterally. That depends on which agent tools the team uses and how large the repo is.

## Templates

See `assets/templates.md` for starting shapes for module READMEs, a thin `CLAUDE.md`, `conventions.md`, and specs.

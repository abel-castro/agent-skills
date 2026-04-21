# Documentation templates

Short, opinionated starting points. Fill in the content, then cut anything that isn't pulling its weight.

## Module README template

```markdown
# <module name>

<one or two sentences on what this module does and why it exists>

## Responsibilities

- <capability 1>
- <capability 2>

## Dependencies

- <internal module or external package>: <why>

## Patterns

<short notes on conventions specific to this module. Skip this section if the project-wide conventions.md already covers everything relevant.>

## Not responsible for

- <thing that might look like this module's job but isn't>
```

Keep module READMEs under roughly 100 lines. If a section is empty, delete it rather than leaving a placeholder.

## CLAUDE.md template (thin navigation)

```markdown
# Project index

Start here:
- Architecture: [docs/architecture.md](docs/architecture.md)
- Conventions: [docs/conventions.md](docs/conventions.md)

Modules:
- API: [apps/api/README.md](apps/api/README.md)
- Web: [apps/web/README.md](apps/web/README.md)
- Shared types: [packages/shared-types/README.md](packages/shared-types/README.md)

Rules that apply across the repo live in `.claude/rules/`.
Cross-cutting feature specs live in `docs/specs/`.
```

If the tree is already clear enough to navigate by reading it, this file can be skipped entirely.

## conventions.md template

```markdown
# Conventions

Judgment-based patterns that tooling can't enforce. Automated checks live in tooling configs (ESLint, ruff, TypeScript, pre-commit, CI).

## Architecture

<e.g., business logic lives in services, not controllers>

## Testing

<e.g., integration tests are the default; unit tests only when the logic is branchy enough to justify them>

## Workflow

<e.g., how to run multi-service dev locally, how to add a new module>
```

Keep it short. If a rule can be enforced by ESLint, ruff, or the type checker, put it there instead.

## Spec template (only when earned)

```markdown
# <feature name>

## Overview

<one paragraph: what the feature is and which modules it spans>

## Stakeholders

<who needs to align: product, design, which engineering teams>

## Behavior

<the behavior that isn't captured in any single module>

## Edge cases

<only the ones that matter and are stable enough to write down>

## Open questions

<for in-progress alignment; prune this as decisions land>
```

If the feature fits in a single module or a ticket, do not write a spec.

## Agent rule template (only when earned)

```markdown
# <rule name>

<one sentence on what the rule enforces and why>

## Applies to

<which parts of the codebase, which situations>

## Rationale

<why tooling can't enforce this, why a README wouldn't reach it, and why it's stable enough to write down>
```

If any of those three rationale points feels weak, the content belongs somewhere else.
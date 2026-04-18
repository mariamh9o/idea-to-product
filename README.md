# idea-to-product

A Copilot agent skill that turns any rough idea into a complete, production-ready implementation — fully autonomously.

## What it does

Give `idea-to-product` anything from a one-liner concept to several paragraphs of inspiration and it will:

1. **Parse & research** your idea, scan the existing codebase, and read all steering context.
2. **Write a requirements doc** (`requirements.md`) using the EARS acceptance-criteria format.
3. **Produce a technical design** (`design.md`) covering architecture, data flow, API contracts, DB schema, security mitigations, and a test strategy.
4. **Generate an implementation plan** (`tasks.md`) — an ordered, dependency-aware task hierarchy.
5. **Implement everything** — every task in order, with tests, no stubs, no TODOs left behind.
6. **Run QA** — executes the project's test suite and linter, fixes failures, then presents a completion report.

The pipeline runs without stopping for approvals. A status line is printed at the end of each phase so you can follow progress.

## Usage

Invoke the skill by assigning a Copilot agent task with your idea as the prompt:

```
@copilot build a CSV importer that reads product data and upserts rows into the database
```

```
@copilot create a webhook handler for Stripe payment events with idempotency and retry support
```

The skill accepts any level of detail — a phrase, a feature name, or multiple paragraphs of inspiration.

## Output

Artifacts are written to:

| Path | Contents |
|------|----------|
| `specs/<feature-name>/requirements.md` | Numbered requirements with EARS acceptance criteria |
| `specs/<feature-name>/design.md` | Architectural overview, data-flow diagram, component definitions, API contracts, DB schema, security table, test strategy |
| `specs/<feature-name>/tasks.md` | Ordered task hierarchy with sub-tasks and requirement traceability |
| Source files | All new/modified code files produced during implementation |

> If a `.kiro/` directory exists in the workspace, specs are written to `.kiro/specs/<feature-name>/` instead.

## Phases

| # | Phase | Output |
|---|-------|--------|
| 1 | Intake & Context Discovery | Codebase scan, steering files read |
| 2 | Requirements Synthesis | `requirements.md` |
| 3 | Technical Design | `design.md` |
| 4 | Implementation Planning | `tasks.md` |
| 5 | Full Implementation | Source + test files |
| 6 | Quality Assurance | Test/lint run, completion report |

## Reference files

- [`references/spec-format.md`](./references/spec-format.md) — EARS requirements template, keyword reference, and coverage checklist
- [`references/design-format.md`](./references/design-format.md) — `design.md` section guide with examples and quality checklist

## Skill metadata

| Field | Value |
|-------|-------|
| Name | `idea-to-product` |
| Argument | Your idea — anything from a phrase to paragraphs of inspiration |

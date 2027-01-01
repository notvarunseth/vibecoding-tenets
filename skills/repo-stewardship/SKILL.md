---
name: repo-stewardship
description: >-
  Use this skill when bootstrapping a new repository's folder and PRD structure,
  authoring or refactoring product/feature/engineering docs, updating
  docs/decisions/ or docs/glossary.md, applying Pyramid Documentation and
  writing-style rules, or splitting overgrown code modules into focused files.
---

# Repository Stewardship

Procedures and blueprints for keeping documentation non-redundant, PRDs cleanly layered, and code modules small and easy to review.

## When to Read Each Reference

- **Writing or refactoring docs / PRDs**: Read [Pyramid Documentation & Writing Style](./references/pyramid-documentation.md).
- **Setting up a new repo, folder layout, `docs/decisions/`, `glossary.md`, or branch-only `TODO.md`**: Read [Repository & PRD Structure](./references/repo-structure.md).

## Workflow 1: Bootstrap a New Repository Structure

1. Read [references/repo-structure.md](./references/repo-structure.md) for the folder tree and file templates.
2. Create only the layers the repository actually needs (avoid empty placeholder folders):
   - Thin root `README.md` (1-paragraph summary + navigation links).
   - Lean `AGENTS.md` with project-specific rules only (avoid copying global tenets unless collaborators without this plugin also work on the repo).
   - Keep `main` free of `TODO.md` (each active idea/feature/fix branch creates its own top-level `TODO.md` and deletes it before merging into `main` via `--no-ff`).
   - `docs/` hierarchy: `docs/README.md`, `docs/product.md`, `docs/features/README.md`, `docs/engineering/README.md`, `docs/decisions/README.md`, `docs/glossary.md`.
3. Add a brief `<folder>/README.md` for each primary code package (scope + run/test commands only, linking back to `docs/engineering/`).

## Workflow 2: Maintain & Refactor Documentation

1. Read [references/pyramid-documentation.md](./references/pyramid-documentation.md).
2. Before editing, identify the **single owning file** for the concept:
   - User-facing behavior ("what") belongs in `docs/features/<topic>.md`.
   - Storage, math, and runtime mechanics ("how") belong in `docs/engineering/<topic>.md`, linking back to `features/` and `docs/decisions/`.
   - Weighed trade-offs and proposed ideas belong in dedicated per-decision files under `docs/decisions/<slug>.md` (status flipped in place; index only cross-cutting foundational decisions in `docs/decisions/README.md` so parallel branches never conflict).
   - Confusing domain terms belong in `docs/glossary.md` as plain H2 definitions.
3. Run the **Fan-Out Test**: if one small change forces edits in 4+ files, move the concept into one owning file and replace copies with links.
4. Apply **Abstract Upward on Change** when an implementation detail invalidates a higher-level line: rewrite the higher-level line as a stable responsibility.
5. Apply **Lazy Local Refactoring**: clean up duplication or volatile details spotted in the file and neighborhood you are already editing without sweeping untouched files.
6. Check prose against **Active Verbs Need Living Subjects** and **Keep Summaries Free of Details**.

## Workflow 3: Split Overgrown Modules Cleanly

1. Whenever a code file grows large or mixes distinct responsibilities (e.g., routing, request/response schemas, persistence, domain math, external clients), propose splitting it along clear responsibility boundaries.
2. Keep helper constants and schemas local to the module that uses them rather than creating catch-all `constants.py` or `utils.py` dumping grounds.
3. If keeping logic in one file is genuinely better (for example, tight state coupling or small total surface), add a brief comment at the top of the module explaining why it is not split.
4. Keep diffs surgical: avoid touching unrelated files, preserve behavior, and run tests to verify.

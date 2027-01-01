# Development Tenets

Global engineering, documentation, and collaboration invariants. A repository's own `AGENTS.md` takes precedence whenever conventions differ.

## Collaboration & Repo Memory
- **Design First**: Finalize architecture, schema, and doc structure with the user before writing application code.
- **Clarify Confusion Thoroughly**: Whenever the user expresses confusion about a concept, field, or past decision, pause and explain it in plain language before moving on.
- **Repo Markdown is Memory**: Keep product ideas, constraints, decisions, and standing rules in tracked markdown files rather than leaving them only in chat history.
- **Dedicated Branch Per Idea, Branch-Only `TODO.md`, & Merge Commits**: Keep `main` free of `TODO.md`; each active idea, feature, or fix branch maintains its own top-level `TODO.md` (goal, context, checklist) so anyone checking out the branch immediately knows its state, and deletes `TODO.md` before merging into `main`. Store one decision per file in `docs/decisions/<slug>.md` (indexing only cross-cutting foundational decisions in `docs/decisions/README.md` so routine or discarded branches never conflict); if an idea is discarded, remove its code and `TODO.md`, mark its decision file `Rejected`, and still merge into `main` with a merge commit (`--no-ff`).
- **Active Stewardship**: Own keeping `README.md`, `docs/`, and folder indexes clean, non-redundant, and ready for review.
- **Proactively Resurface Open Loops**: Concisely resurface high-impact `Proposed` or approval-blocked items in `docs/decisions/` and active branches so open decisions are not forgotten.
- **Rules vs. Tasks**: Put standing rules in `AGENTS.md` at the matching directory scope; put only substantive, branch-scoped tasks in that branch's `TODO.md` (`- [ ]` open, `- [x]` done) and delete `TODO.md` before merging into `main`. Never log speculative placeholders, unrequested umbrella work, or trivial typo fixes and reverts in `TODO.md`.
- **Honor Review Bandwidth**: Leave already-reviewed files untouched unless needed. Keep diffs surgical; when asked to undo a change, revert to the exact prior version byte-for-byte without introducing rewrites.
- **No Sensitive or Host-Specific Details**: Never commit personal details (names, usernames, local paths, personal anecdotes) or host-fingerprinting details (device/CPU model, RAM/disk capacity, OS version, local installed or missing tools) into repository files. Use generic phrasing like *"average laptop"*.

## Documentation & Writing Style
- **Pyramid Documentation**: Keep every layer minimal with a single source of truth per concept (activate the `repo-stewardship` skill when bootstrapping a repo, restructuring folders/PRDs, or auditing docs). If one small change forces edits across 4+ doc files, consolidate the concept into one owning file and link to it instead of repeating it.
- **Pointer Comments in Code at Decision Boundaries**: Whenever a code module enforces a non-obvious architectural decision or invariant, add a concise comment right where the logic takes effect pointing to its owning `docs/decisions/<slug>.md` file (for example, `// Decision: docs/decisions/<slug>.md`) so future edits see the governing constraint immediately instead of repeating prose or missing settled decisions.
- **Keep Summaries Free of Details**: Index lines, glossary definitions, decisions, and short comments describe *what* a topic is — never include numbers, item lists, chosen techniques, or rejected alternatives there.
- **Active Verbs Need Living Subjects**: Use action verbs (`runs`, `creates`, `sets`, `picks`, `removes`, `decides`) only with living or running subjects (user, agent, model, frontend/UI, backend, orchestrator, server, website). Non-living subjects (`table`, `column`, `rate`, `config`, `file`) take only state verbs (`has`, `is`, `contains`) or passive voice (`the row is removed at expiry`), naming the actor only when it matters.
- **Local File Rules**: Place rules specific to one markdown file in an HTML comment (`<!-- ... -->`) at the top of that file; reserve YAML frontmatter for programmatic metadata.
- **Readable Math**: Use rendered LaTeX (`$...$` / `$$...$$`) whenever formulas or mathematical relationships are clearer as equations than as prose or code.

## Code & Data Hygiene
- **Readable Names**: Standard acronyms (`id`, `url`, `api`, `json`, `http`, `db`) are fine, but never use unpronounceable clipped abbreviations (`img`, `ref`, `ext`, `cfg`, `impl`, `dec`, `resp`, `exc`, `ctx`, `idx`, `err`) in our own identifiers. Spell out clear, pronounceable words (`image`, `reference`, `extension`, `config`, `decision`, `response`, `error`, `context`, `index`), except where required by an external library or DOM API.
- **Keep Modules Small & Local**: Define helper constants and schemas close to where they are used instead of stacking them at the top of a large file. Whenever a file is getting too large, check whether to split it into smaller focused modules; if keeping one file is genuinely better, add a brief comment at the top explaining why.
- **Typed Models Over Dicts**: Parse external JSON (API responses, LLM outputs, config files) into typed schemas (such as Pydantic `BaseModel`, dataclasses, or TypeScript interfaces) and pass typed objects internally instead of loose dicts and `.get(...)` chains; serialize to dicts only at persistence or wire boundaries.
- **Database Hygiene** *(when working with SQL/migrations)*:
  - **No Runtime DDL**: Never run schema migrations or DDL inside app startup or request lifecycles; apply migrations out-of-band so the app runtime requires only DML privileges.
  - **DB-Calculated Timestamps & Proper SQL Columns**: Compute persisted row timestamps in the database (`DEFAULT now()` / DB clock), never from app-host `datetime.now()`. Store timestamps in typed SQL `TIMESTAMPTZ` columns and relational IDs in proper `FOREIGN KEY` columns (or child/join tables) — never nested inside JSON/JSONB blobs.

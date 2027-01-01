# Repository & PRD Folder Structure

Standard layout for structuring product requirements, engineering designs, decisions, tasks, and code packages so every concept has one obvious home.

## Canonical Tree

```text
<repo>/
├── README.md                        # 1-paragraph summary + navigation links only
├── AGENTS.md                        # Project-specific operating rules & boundaries
├── (TODO.md)                        # Branch-only checklist (never on main; deleted before merge)
├── docs/
│   ├── README.md                    # Thin index linking all doc sections
│   ├── product.md                   # Core product invariants, vision, and users
│   ├── decisions/
│   │   ├── README.md                # Index of cross-cutting foundational decisions only
│   │   └── <slug>.md                # One decision/idea per file (zero merge conflicts)
│   ├── glossary.md                  # Plain H2 definitions for confusing domain terms
│   ├── features/
│   │   ├── README.md                # Index of feature specs (no volatile details)
│   │   └── <capability>.md          # User-facing "what" (no backend internals)
│   └── engineering/
│       ├── README.md                # Technical invariants + index of engineering docs
│       ├── schema.md                # Data model, ER diagram, and DB tenets
│       └── <subsystem>.md           # Runtime mechanics ("how"), linking back to decisions
├── <backend-or-src>/
│   └── README.md                    # Package scope + run/test/migration commands only
└── tests/                           # Automated test suite
```

## File Templates & Conventions

### Root `README.md`
Keep it ultra-short: project name, 1-sentence summary, and a `## Navigation` list pointing to `docs/README.md`, `docs/decisions/README.md`, and `AGENTS.md`.

### Branch-Only `TODO.md`
Never keep `TODO.md` on `main` (finished history lives in `--no-ff` merge commits). Each active idea, feature, or fix branch maintains its own top-level `TODO.md` so anyone checking out the branch immediately sees its state, and deletes `TODO.md` in its final commit before merging into `main`:

```markdown
# Branch TODO: <Short Title>
<!-- Delete this TODO.md before merging into main (whether adopted or discarded). -->

**Status:** Ideating | Ready to Build | Ready for Review | Discarded
**Decision File:** [docs/decisions/<slug>.md](./docs/decisions/<slug>.md)

## Goal
One- or two-sentence plain summary of what this branch explores or builds.

## Tasks
- [ ] ...
```

### `docs/decisions/` (One File Per Decision)
Keep each decision timeless and focused in its own `docs/decisions/<slug>.md` file (never put migration revision IDs or transient implementation filenames inside decision files). Add a pointer in `docs/decisions/README.md` **only** for cross-cutting foundational decisions that future code must obey, so routine or discarded branches never conflict on the index:

```markdown
# <Decision Title>
`[<status>]`

<!-- Status values: `[proposed]`, `[pending-approval]`, `[approved]`, `[superseded]`, `[rejected]` -->

One- or two-sentence decision statement with a link to the owning spec ([spec.md](../path/to/spec.md)).

### Pros
- Key benefit or constraint satisfied.
### Cons
- Trade-off or limitation accepted.
### Alternatives Considered
- Brief summary of each alternative and reason for rejection.
```

When an idea branch is **adopted**, flip its decision file to `[approved]` (or `Confirmed`), delete `TODO.md`, and merge into `main` with `--no-ff`. When **discarded**, remove any prototype code and `TODO.md`, flip its decision file to `[rejected]` with a short reason, and still merge into `main` with `--no-ff`.

### `docs/glossary.md`
Use H2 headings rather than markdown tables so terms are easy to link and scan:

```markdown
<!--
Local file rules for glossary.md:
- Format each term as an H2 (`##`) heading with a short definition directly below — never use a markdown table.
- Only define words a reader cannot work out from context: domain-specific vocabulary and technical terms that are easy to confuse.
- State what the term is in one or two plain sentences, without numbers, item lists, or rejected alternatives. Link to the owning spec only when explained in depth there.
-->
# Glossary
```

### Code Package Organization
- Add a concise `<package>/README.md` stating what the package contains and how to install, run, test, and migrate it — linking back to `docs/engineering/` for design details.
- Split growing files by single responsibility (e.g., separate route handlers, request/response schemas, external API clients, persistence helpers, domain logic) rather than letting one monolithic file grow unbounded.
- Keep helper constants and internal schemas close to where they are used.

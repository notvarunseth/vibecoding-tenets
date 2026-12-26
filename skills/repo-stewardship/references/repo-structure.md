# Repository & PRD Folder Structure

Standard layout for structuring product requirements, engineering designs, decisions, tasks, and code packages so every concept has one obvious home.

## Canonical Tree

```text
<repo>/
├── README.md                        # 1-paragraph summary + navigation links only
├── AGENTS.md                        # Project-specific operating rules & boundaries
├── TODO.md                          # Reverse-chronological approved task log
├── docs/
│   ├── README.md                    # Thin index linking all doc sections
│   ├── product.md                   # Core product invariants, vision, and users
│   ├── decisions.md                 # Permanent chronological decision log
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
Keep it ultra-short: project name, 1-sentence summary, and a `## Navigation` list pointing to `docs/README.md`, `AGENTS.md`, and `TODO.md`.

### `TODO.md`
Include local HTML-comment rules at the top, an `## Open` queue, and a `## Completed` log in reverse chronological order:

```markdown
# Tasks
<!--
Local file rules:
- List substantive, user-approved project tasks in reverse chronological order.
- Format: `- [ ] open item` and `- [x] done item`.
- Do not log speculative placeholders, unrequested umbrella work, or trivial typo fixes and reverts.
-->

## Open
- [ ] ...

## Completed
- [x] ...
```

### `docs/decisions.md`
Keep entries timeless and decision-focused (never put migration revision IDs or transient implementation filenames in `decisions.md` — those belong in `TODO.md` or git history):

```markdown
# Decisions & Constraints

<!--
Local file rules:
- Each decision is a permanent H2 (`##`) heading in the order introduced.
- Never group decisions under status headings and never move a decision block when its status changes; update only its status tag in place.
- Keep each decision concise and link to the owning spec instead of duplicating details.
- Start new product or engineering ideas with `[proposed]`. When a proposed idea is skipped, change its tag to `[rejected]` in place with a short reason.

Template:

## <Decision Title>
`[<status>]`

Status values: `[proposed]`, `[pending-approval]`, `[approved]`, `[superseded]`, `[rejected]`

One- or two-sentence decision statement with a link to the owning spec ([spec.md](./path/to/spec.md)).

### Pros
- Key benefit or constraint satisfied.
### Cons
- Trade-off or limitation accepted.
### Alternatives Considered
- Brief summary of each alternative and reason for rejection.
-->
```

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

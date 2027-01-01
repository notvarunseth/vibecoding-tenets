# Pyramid Documentation & Writing Style

Keep every documentation layer as brief as possible with a **single source of truth per concept** — never duplicate explanations, examples, or rationale across layers.

## Documentation Layers

1. **Top (`README.md`, root `AGENTS.md`, `docs/README.md`, `docs/*/README.md`)**: High-level invariants and navigation links that rarely change when code or specs evolve.
2. **Folder (`<folder>/README.md`)**: Concise scope and index of that folder (plus run/test commands for code folders).
3. **Topic / Module (`docs/*/*.md`, module docstrings)**: Focused details for a single spec or code module:
   - `docs/product.md`: Core product invariants, vision, and who the product serves.
   - `docs/decisions/<topic>.md`: One decision per file named after the **stable topic or question** (never the chosen technique, so links and code pointers never break if the technique changes), with a status tag (e.g., `[proposed]`, `[approved]`, `[rejected]`), decision statement, owning-spec link, and optional trade-offs (`Pros`, `Cons`, `Alternatives Considered`). Index only cross-cutting foundational decisions in `docs/decisions/README.md` with detail-free summaries.
   - `docs/features/*.md`: Concise **what** (user-facing behavior; no backend internals).
   - `docs/engineering/*.md`: Concise **how** (schema and runtime mechanics; link back instead of repeating product examples).
   - `docs/glossary.md`: Brief 1–2 sentence definitions for distinct domain terms that are easy to confuse.
4. **Function**: Minimal docstring only when the signature alone is not enough.
5. **Code Block**: Brief comment directly above genuinely complex logic only.

## Maintenance Mechanics

- **Breach Symptom (Fan-Out Test)**: A single small idea or update should normally modify **one owning file** (plus a parent index only when adding a new file). If one small change forces edits across 4+ files, Pyramid Documentation has been breached: move the concept into a single source of truth and link to it instead of repeating it.
- **Abstract Upward on Change**: When a higher-level line becomes inaccurate due to an implementation change, rewrite it as a **stable responsibility** rather than swapping in the new volatile mechanism — reducing future update frequency so replacements touch only the single leaf section.
- **Link Implementation to Its Decision (Docs and Code)**: Whenever an engineering doc or a code module enforces something decided in `docs/decisions/`, place a concise pointer right where that decision takes effect — a markdown link in docs, and a short inline comment (`// Decision: docs/decisions/<slug>.md`) directly above the enforcing logic in code — so future readers and agents immediately see the governing decision before changing that code.
- **Lazy Local Refactoring**: Do not sweep untouched files hunting for old duplication. Whenever you are already editing a file and spot duplication or volatile details in that file or its immediate neighborhood, clean up those lines in place.
- **Keep Summaries Free of Details**: A short summary of a topic (an index line in a `README.md`, a glossary definition, a decision statement, or a short code comment) describes only *what* the topic is. Omit numbers, item lists, chosen techniques, and rejected alternatives; write those details once in the owning document and link to it.
- **No Unreasoned Constants or Repeated Thresholds in Docs**: Tuning constants (cutoffs, timeouts, retry counts, caps, line counts, item counts) belong **once** — in the code or config file that enforces them. State a specific number in `docs/decisions/<slug>.md` **only** when that exact value is itself a reasoned architectural decision explaining why it beat alternatives, and never repeat it in `docs/features/`, `docs/engineering/`, or summaries.

## Writing & Formatting Rules

- **Active Verbs Need Living Subjects**:
  - A verb that describes an action (`runs`, `creates`, `sets`, `picks`, `removes`, `decides`) may only have a living or running subject.
  - Subjects treated as alive because they run or respond: a user, a persona, an agent, a model, the frontend (UI), the backend, the orchestrator, a server, a website.
  - A non-living thing (`table`, `column`, `rate`, `config`, `file`, `schema`) may only be the subject of a state verb (`has`, `is`, `contains`).
  - **Correct**: *"This table has all the data"*, *"This column is indexed"*, *"The row is removed at expiry"*.
  - **Wrong**: *"This table runs the website"*, *"This rate sets the frequency"*, *"This file enforces the policy"*.
  - For an action on a non-living thing, use the passive (*"the row is removed at expiry"*) and name the actor only when it matters who acts.
- **Local File Rules**: Place rules specific to a single markdown file in an HTML comment (`<!-- ... -->`) at the top of that file so anyone editing it sees them directly. Reserve YAML frontmatter for programmatic attributes/metadata.
- **Readable Math**: Use rendered LaTeX (`$...$` / `$$...$$`) whenever formulas or mathematical relationships are clearer as equations than as prose or code.

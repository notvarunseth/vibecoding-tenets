# Vibecoding Tenets

An Antigravity plugin containing reusable software engineering, Pyramid Documentation, PRD folder structure, writing style, and module hygiene tenets.

## Contents

- [`plugin.json`](./plugin.json): Plugin metadata and starter prompts.
- [`rules/AGENTS.md`](./rules/AGENTS.md): Always-on engineering, documentation, and code hygiene tenets; overridden by a repository's own `AGENTS.md` whenever conventions differ.
- [`skills/repo-stewardship/SKILL.md`](./skills/repo-stewardship/SKILL.md): On-demand workflows for repository bootstrapping, documentation refactoring, and module splitting, with reference guides in [`references/`](./skills/repo-stewardship/references/).

## Installation

### From GitHub (Antigravity CLI)

```bash
agy plugin install https://github.com/<owner>/vibecoding-tenets
```

### From a local clone (Antigravity CLI)

```bash
agy plugin validate --strict <path-to-repo>
agy plugin install <path-to-repo>
```

### From a local clone via symlink (Antigravity App, CLI, or IDE)

```bash
ln -s <path-to-repo> ~/.gemini/config/plugins/vibecoding-tenets
```

### Per-workspace

Copy or symlink this directory into `<target-repo>/.agents/plugins/vibecoding-tenets`.

## Verification

Run the CLI check to confirm discovery and component loading:

```bash
agy plugin list
```

In the Antigravity App, open **Plugins > Installed** to verify that **Vibecoding Tenets** is enabled and inspect its starter prompts, rules, and skills.

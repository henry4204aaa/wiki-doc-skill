# wiki-doc-skill

A 3-level documentation protocol for LLM-assisted codebases. Build and maintain a
structured knowledge base — module index, function index, function docs — that LLM
agents can navigate with minimal context loading and that updates bottom-up from
source code as it evolves.

The skill is a single SKILL.md file (the protocol), a small Python AST tool, and a
project-level YAML config. Drop it into your project's `.claude/skills/` directory
and it becomes available to any LLM agent that consumes Anthropic-style skill
manifests.

## Why wiki-doc?

- **Bounded context.** Agents read what they need: Level 1 for navigation, Level 2a
  for function lookups, Level 3 for full docs by name. Never read a whole module's
  documentation file when one entry suffices.
- **Bottom-up maintenance.** Source edits propagate through Level 3 → Level 2a/2b →
  Level 1. The agent handles the bookkeeping; the human curates and verifies.
- **Battle-tested protocol.** v1.0 grew out of an end-to-end documentation pass on a
  10,000-line Python module (GlycoMSP `mspfileloaderv14.py`), with eight protocol
  gaps surfaced and resolved through real use.
- **Two pass types.** Doc-only by default (the agent reads source but never modifies
  it). Edit-enabled when explicitly opted in, with a defined suggest → approve →
  apply → verify → log protocol for small, clearly-safe fixes surfaced during a doc
  pass.
- **Project-configurable.** YAML config controls paths, verification commands,
  cascade policy, source-internal metadata, version-control integration, and doc
  field labels (i18n). The skill stays project-agnostic; the project supplies its
  specifics.

## Quick start

1. **Install the skill** in your project:

   ```
   mkdir -p .claude/skills/wiki-doc
   cp SKILL.md .claude/skills/wiki-doc/
   cp -r scripts .claude/skills/wiki-doc/
   ```

   Or symlink if you'd rather track upstream:

   ```
   ln -s /path/to/wiki-doc-skill .claude/skills/wiki-doc
   ```

2. **Initialize the project config:**

   ```
   cp wiki-doc.config.template.yaml .claude/wiki-doc.config.yaml
   ```

   Edit the file. Required fields are marked `# REQUIRED`; if absent, the agent
   asks at session start. Optional fields fall back to skill defaults.

3. **Trigger the skill in your LLM session:**

   > "Please use the wiki-doc skill to start documenting `mymodule.py`."

   The agent reads SKILL.md, loads the project config, and walks the salvage
   protocol (S-1 → S-2 → optional S-3 audit → S-4 documentation → S-5 variable
   mapping).

4. **For a longer walkthrough**, see [`docs/quickstart.md`](docs/quickstart.md).

## Repo layout

```
wiki-doc-skill/
├── README.md                           ← you are here
├── SKILL.md                            ← the skill itself (read this for the protocol)
├── LICENSE                             ← MIT
├── CONTRIBUTING.md                     ← contribution + gap-upstreaming flow
├── CHANGELOG.md                        ← version history
├── wiki-doc.config.template.yaml       ← project config template (copy to .claude/)
├── scripts/
│   └── ast_index.py                    ← AST extraction tool (Python-specific)
├── examples/
│   ├── README.md                       ← how to read the examples
│   └── glycomsp_companion.md           ← a real project's companion file
├── docs/
│   └── quickstart.md                   ← 10-minute walkthrough
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── skill_gap_proposal.md
    └── PULL_REQUEST_TEMPLATE.md
```

## Architecture (one-screen summary)

```
Level 1 — Module Index (index.md)
    Catalog of modules. Status, version, dates. Read first every session.
        │
        ├──▶ Level 2a — Function Index (per module)
        │       Every function: name, AST line, scope, brief description, status.
        │       Working layer for most agent tasks. Auto-refreshed via AST.
        │
        └──▶ Level 2b — Variable Map (per module)
                Module-level + closure-scoped + class state. Human-triggered.
        │
        ▼
Level 3 — Function & Variable Docs (per module)
    Full per-function entries. Grep by name (### function_name) for sub-agent
    dispatch. Appendices for high-density workflows.
```

For the full protocol — the five-phase salvage sequence, edit-enabled doc pass
protocol, cascade management, Reference Refresh, configuration surface, calibration
rules — read [`SKILL.md`](SKILL.md). It's the source of truth for everything wiki-doc
does.

## Configuration

All project decisions live in `.claude/wiki-doc.config.yaml`. Key categories:

- **Paths** — where to put indexes, docs, handoff files, archives.
- **Verification** — pre-edit rules and post-edit commands the agent runs.
- **Cascade policy** — frozen vs auto-shift Last-edit anchors; line-cite handling.
- **Source-internal metadata** — bump rules for `last_update` / `version` constants.
- **Style** — appendix split threshold, depth-calibration knobs.
- **VCS integration** — opt-in version control with commit-at-cluster-seam, branch
  strategy, optional worktree pattern.
- **i18n labels** — translate doc field labels (Description, Arguments, etc.) for
  non-English docs.

See [`wiki-doc.config.template.yaml`](wiki-doc.config.template.yaml) for the full
key set with inline documentation.

## Examples

[`examples/glycomsp_companion.md`](examples/glycomsp_companion.md) is a real project
companion file showing how concrete content (paths, verification rules, naming
conventions, sample bug-file taxonomy) layers on top of the generic skill. Crib from
it when authoring your own companion.

## Status

**v1.0** — first publishable release.

The protocol matured through a real documentation pass on a 10,000-line Python module
across multiple sessions in April–May 2026. Eight protocol gaps were surfaced and
resolved during that pass; v1.0 ships with all eight working agreements upstreamed.
See [`CHANGELOG.md`](CHANGELOG.md) for v0.2 → v1.0 details.

The skill is Python-specific in its AST tooling. The protocol itself is
language-agnostic; projects in other languages can author an equivalent AST tool
(see SKILL.md Section 21). JavaScript / Go / Rust adapters are open contribution
opportunities.

## Contributing

Issues, PRs, and gap proposals welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for:

- How to file a bug or feature request
- The gap-upstreaming flow (mature working agreements that might benefit other
  projects)
- PR review criteria
- Code style for the AST tool

## License

[MIT](LICENSE).

## Acknowledgments

Conceptual lineage:

- **[llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)** (Karpathy) — persistent
  agent-maintained wiki.
- **MemPalace** — hierarchical retrieval for bounded-context agents.
- **Obsidian** — interlinked markdown with graph navigation.

The protocol borrows ideas from each but no code; this skill is independent
implementation.

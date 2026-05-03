# Changelog

All notable changes to wiki-doc-skill are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) starting
at v1.0.

---

## [Unreleased]

### Planned

- Adapter contributions for non-Python languages (TypeScript, Go, Rust). Open contribution.
- Optional annotation convention for L3 prose line cites (cascade_policy.l3_line_cite_handling: annotation).

---

## [1.0.0] — 2026-05-03

First publishable release. Protocol matured through end-to-end documentation of a
10,000-line Python module (GlycoMSP `mspfileloaderv14.py`) across multiple sessions in
April–May 2026. Eight protocol gaps were surfaced and resolved during that pass; v1.0
ships with all eight working agreements upstreamed.

### Added

- **Phase S-3 — Pre-documentation audit.** New salvage phase between scaffold (S-2)
  and systematic documentation (now S-4). Detects duplicate-name candidates,
  zero-caller candidates, and shape anomalies before L3 drafting begins. Eliminates
  mid-pass discovery of duplicates that would otherwise force compare-and-decide
  detours.
- **Section 6 — Writing calibrated entries.** Structural defenses against
  hallucination, skip-failures, and over-explanation: source-anchor every behavioral
  claim, minimum-fields template, dev-note eligibility categories, Future
  Considerations appendix for forward-looking content, proportionality floor,
  appendix-split rule.
- **Section 8 — Source edits during a doc pass (edit-enabled protocol).** Defined
  suggest → approve → apply → verify → log protocol for small clearly-safe fixes
  surfaced during a doc pass. Scope statement (in vs. out), per-fix protocol,
  end-of-cluster protocol, index handling for deletions, sequence cadence default.
- **Section 9 — Cascade management.** What auto-refreshes via AST vs. what doesn't,
  per-cluster batched cascade, line-delta tracking artifact pattern, project-config
  policies for Last-edit anchor behavior, L3 prose line-cite handling options.
- **Section 10 — Reference Refresh (R-1).** On-demand line-number reconciliation
  callable from any mode. Sub-agent dispatch supported for the discovery phase
  (read-only).
- **Section 11 — L2b extension trigger.** Two-signal convention (per-cluster
  forward-pointer check + end-of-cluster cross-check) for incremental L2b extension
  during salvage.
- **Section 12 — Verification rules cadence.** Pre-edit per-edit, post-edit
  per-cluster. Project-defined rule lists.
- **Section 13 — Session report finalization gate.** Categorical self-check, single-
  message gate, archive-before-overwrite default, concat / new-file fallbacks.
- **Section 14 — Source-internal metadata.** Conditional bump matrix for
  `last_update` / `__date__` / `version` constants. Project-config'd opt-in.
- **Section 16 — Active maintenance.** Posture for post-salvage modules where edits
  often happen outside the wiki-doc protocol. Drift detection at session start,
  optional CI / git hook patterns.
- **Section 17 — Version control integration.** Optional. Master toggle
  (`vcs.enabled`). Commit-at-cluster-seam granularity. Configurable commit message
  template, branch strategy, worktree pattern. Pre-approved fix categories
  (opt-in only).
- **Section 18 — Sub-agent pattern (read-only contract).** Made explicit.
  Sub-agents perform search, cross-reference, trace, discovery, computation. They
  do NOT update documentation or perform edits.
- **Section 19 — Deferring protocol expansions.** Breadcrumb pattern + gap-log
  pattern for protocol gaps that surface mid-pass but can't be resolved in the
  current session. Includes upstreaming flow pointer to CONTRIBUTING.
- **Configuration surface (Section 4).** Project config at `.claude/wiki-doc.config.yaml`.
  Required vs. optional fields, batched ask-if-missing, write-back with approval,
  reports loaded config at session start. Covers paths, verification, cascade,
  metadata, audit, style, VCS, doc field labels (i18n), session report.
- **External resource refs class-section L2b template (Section 5.5).** Renamed from
  the GUI-specific "widget refs" framing to capture any externally-owned references
  (Tk widgets, file handles, DB sessions, threads).
- **AST script: scope auto-detection.** `cls:Class`, `cls:Class (in <method>)`,
  `cl:<closure>`, `cl:<outer> (in <inner>)` emitted automatically. Eliminates the
  manual scope-correction work required in v0.2.
- **AST script: `--audit` mode.** Powers Phase S-3. Outputs Markdown report with
  duplicates, zero-callers, shape anomalies.
- **AST script: `--diff <snapshot>` mode.** Compares current AST against a saved
  snapshot. Powers Reference Refresh (R-1).
- **i18n via config.** Doc field labels (`Description`, `Arguments`, `Returns`, etc.)
  are configurable per project, supporting non-English docs without forking the skill.

### Changed

- **Salvage protocol phase numbering shifted to accommodate S-3 audit.** Old S-3
  (Systematic documentation) is now S-4. Old S-4 (Variable mapping) is now S-5.
  Projects upgrading from v0.2 should map old phase references accordingly; see
  the migration note in `examples/glycomsp_companion.md` for an example mapping.
- **AST output format includes scope column.** v0.2 output: `KIND\tNAME\tLINE`.
  v1.0 output: `KIND\tNAME\tLINE\tSCOPE`. Tooling that consumed v0.2 output will
  see an extra column. The diff mode (`--diff`) accepts both formats for backward
  compatibility on snapshots.
- **L2a function-table fields** now include `status: deleted` as a valid value,
  preserving deprecation breadcrumbs after defs are removed via Section 8 edits.
- **Mode A / Mode B terminology removed** from the skill itself. The skill uses
  neutral language: "doc-only pass" and "edit-enabled pass." Projects with their
  own mode terminology (e.g., GlycoMSP's CLAUDE.md Mode A/B) map to the skill
  terms in their companion files.
- **L2b variable rows** now include a line-number column, refreshed via
  `ast_index.py --vars`. Previously only L2a function rows had AST-driven line
  numbers.

### Documentation

- New companion file pattern (`examples/glycomsp_companion.md`) showing how
  project-specific content layers on top of the generic skill.
- New quickstart walkthrough (`docs/quickstart.md`).
- Glossary section (Section 22) defining wiki-doc terms (cluster, cluster seam,
  cascade, frozen anchor, doc-only / edit-enabled pass, audit mode, diff mode).

### Migration notes (v0.2 → v1.0)

Projects upgrading from v0.2:

1. **Phase numbering.** Historical references (session reports, fixes_log entries,
   bug files, archived materials) keep v0.2 numbering — don't rewrite history.
   Active L1 / L2a / L2b documents update opportunistically as they're next touched.
   Add a one-paragraph migration note to your project companion file documenting
   the shift.
2. **Config file.** v0.2 had no project config. Copy `wiki-doc.config.template.yaml`
   to `.claude/wiki-doc.config.yaml`, fill in required fields. Defaults preserve
   existing v0.2 behavior where applicable.
3. **AST output format.** If you have tooling that consumed the v0.2 3-column
   output, update to handle the v1.0 4-column output. The diff mode reads both.
4. **Sub-agent contract.** v0.2 was implicitly read-only for sub-agents. v1.0
   makes this explicit — if your project dispatches sub-agents to write
   documentation, that is no longer protocol-compliant.

---

## [0.2] — 2026-04-25

Initial design pass. 3-level documentation architecture (L1 / L2a / L2b / L3),
4-phase salvage protocol (S-1 through S-4), AST-driven line-number maintenance,
human-triggered L2b creation, completion validation gate.

Implemented as a working skill in a single project (GlycoMSP). Validated through
~9 days of active use covering 8 sections of a 10,000-line Python module.

v0.2 is preserved in the repo as `v0.2_backup/` for diff/reference. Future versions
will move to git tags rather than in-repo backup folders.

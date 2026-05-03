# Contributing to wiki-doc-skill

Thanks for considering a contribution. This document describes how to file issues,
propose protocol changes (gap upstreaming), submit PRs, and what we look for in
review.

---

## Where to start

- **Found a bug in the AST tool or in SKILL.md instructions?** File an issue using
  the **Bug report** template.
- **Have a working agreement from your project that might be useful as a default
  for everyone?** See [Upstreaming a gap](#upstreaming-a-gap) below. File using
  the **Skill gap proposal** template.
- **Want to author an AST tool for a non-Python language?** Open a discussion or
  draft a PR. See [Adapter contributions](#adapter-contributions) below.
- **Spotted a typo or unclear paragraph in SKILL.md?** PRs welcome — just open one
  with the diff.

---

## Filing issues

### Bug reports

Use the **Bug report** issue template. Include:

- What you tried to do
- What happened
- What you expected to happen
- Reproduction: minimal source file + commands run
- Environment: Python version, OS, skill version (commit SHA)

### Feature requests

Open a discussion first. Feature ideas often turn out to be either (a) already
configurable via the YAML or (b) better-handled as project-side companion content
than skill-side defaults. A discussion saves you draft work and us review work.

---

## Upstreaming a gap

The wiki-doc skill is built around the idea that protocol decisions should live in
a project until they've been proven useful. The `<project>_skill_gaps.md` log
captures these working agreements as they evolve in practice. When a working
agreement has been **stable across multiple sessions or across multiple projects**,
it's a candidate for upstreaming as a skill default.

### What makes a working agreement upstream-ready

Strong candidates:

- **Stable** across at least 3–5 sessions in your project — the agreement hasn't
  needed amendment.
- **Generic** — applies to projects beyond yours (not tied to a specific framework,
  language, or domain).
- **Defensible** — you can articulate why this default would be better than the
  current skill behavior, with a concrete example or two.

Weak candidates (more likely to fit your project's companion file than the skill):

- Agreements tied to a specific tool, framework, or build system.
- One-session experiments without sustained validation.
- "I prefer this" without articulable rationale.

### How to upstream

1. **Use the Skill gap proposal issue template.** It mirrors the structure of the
   gap-log entries (What's missing in the skill / Where this matters / Working
   agreement adopted / To investigate later) plus a "Why upstream this" section.

2. **Reference your gap-log entry verbatim.** Don't rewrite the working agreement
   for the proposal — paste it as it stands in your `<project>_skill_gaps.md`.
   The maintainers want to see exactly what your project converged on, not a
   sanitized rewrite.

3. **Discuss before PR.** Most gap proposals benefit from a discussion thread
   before code changes. The skill's audience is broader than any one project, so
   the trade-offs we evaluate often surface only when multiple projects are
   represented in the conversation.

4. **PR after sign-off.** Once the proposal direction is agreed, submit a PR
   touching:
   - `SKILL.md` (the protocol change)
   - `wiki-doc.config.template.yaml` (if a new config key is introduced)
   - `CHANGELOG.md` (under Unreleased, with attribution to your project)
   - `examples/<your_project>_companion.md` if you want to ship your project as
     an example (optional).

---

## Submitting PRs

### General PRs

- **Branch from `main`.** Use a descriptive branch name: `fix/audit-mode-edge-case`,
  `feat/yaml-include-support`, `docs/quickstart-fix`, etc.
- **One concern per PR.** A typo fix and a protocol change are two PRs.
- **Keep diffs scoped.** If you reformat the whole file alongside a one-line
  change, the reviewer can't see the substance. Avoid mass reflow / whitespace
  edits unless that's the explicit purpose of the PR.

### Code-style notes (for `scripts/ast_index.py`)

- Python 3.8+ compatible. Don't use 3.10+ syntax unless you also raise the floor
  in the README install instructions.
- Standard library only. The script must run anywhere Python 3.8+ does, with no
  pip install. If a feature genuinely requires a third-party package, propose it
  in a discussion first.
- Function-level docstrings explaining what + why, not how. The how is the code.
- No `print()` for warnings or errors — use `sys.stderr.write` so output piping
  works cleanly.
- New flags need:
  - Argparse entry with help text
  - README mention if user-facing
  - SKILL.md Section 21 update if it changes the documented vocabulary

### Documentation PRs

- SKILL.md is the protocol's source of truth. Other docs (README, examples,
  quickstart) reference SKILL.md but don't restate its rules — keep that one-way
  flow.
- If a doc change implies a SKILL.md change, the SKILL.md change goes in the same
  PR.
- Examples should be **real** — adapted from a project that actually used the
  skill. Synthetic or hypothetical examples drift from the protocol's lived
  semantics and end up misleading readers.

---

## Adapter contributions

The shipped AST tool is Python-specific (uses Python's `ast` module). The protocol
itself is language-agnostic — any AST library can produce the documented output
format (`KIND\tNAME\tLINE\tSCOPE`).

If you'd like to contribute an adapter for another language:

- **JavaScript / TypeScript:** `@babel/parser` or the TypeScript compiler API.
- **Go:** `go/ast`.
- **Rust:** `syn`.
- **C / C++:** Clang's libclang.

Adapter PRs should:

- Match the documented output format exactly (so all downstream wiki-doc tooling
  works without modification).
- Live in `scripts/<lang>/` (e.g., `scripts/typescript/ast_index.ts`).
- Include a small README describing build / install steps and known limitations
  vs. the Python adapter.
- Implement at least the default mode (function index) and `--vars`. `--audit`
  and `--diff` are stretch goals — flag explicitly which modes are not yet
  implemented.

Adapters do not have to feature-match the Python tool exactly. Document the gaps;
contributors can fill them later.

---

## Review process

What reviewers look at:

- **Correctness.** Does the change do what it claims?
- **Scope.** Is the change focused, or does it bundle unrelated work?
- **Documentation.** Does SKILL.md (or wherever) reflect the change?
- **Backward compatibility.** Does the change break existing project configs or
  output formats? If so, is the break flagged in CHANGELOG and necessary?
- **Pattern fit.** Does the change align with how the rest of the skill is
  structured, or does it introduce a parallel mechanism?

Most PRs get one round of review. Larger PRs (new sections, new config surfaces,
new AST modes) get more rounds.

---

## Code of conduct

Be respectful. Disagree by addressing ideas, not people. The maintainers reserve
the right to close issues or PRs that violate this norm.

If you have specific questions about acceptable behavior, see
[Contributor Covenant](https://www.contributor-covenant.org/) for the standard
reference.

---

## Maintainer time

This is currently a small project. Issue triage and PR review may take a week or
more. If you haven't heard back in 14 days, feel free to bump the thread.

For urgent security issues, please follow standard responsible disclosure: open a
private channel before filing publicly.

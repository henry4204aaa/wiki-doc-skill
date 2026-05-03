---
name: Skill gap proposal
about: Propose upstreaming a working agreement from your project as a skill default
title: '[Gap proposal] '
labels: gap-proposal, enhancement
assignees: ''
---

<!--
This template mirrors the gap-log entry format used inside projects (see SKILL.md
Section 19 for the in-project pattern). Filling each section with the same content
you have in your project's <project>_skill_gaps.md is the fastest path forward —
maintainers want to see what your project actually converged on, not a sanitized
rewrite.

See CONTRIBUTING.md "Upstreaming a gap" for the full review flow.
-->

## What's missing in the skill

What does the current SKILL.md (and current default behavior) NOT address that your
project encountered? Be specific: cite the section that should cover the case but
doesn't, or note that no section currently does.

## Where this matters (your project's case)

A concrete example from your project. What did your project hit that surfaced this
gap? Include the relevant module / phase / scenario. One paragraph is fine; a few
paragraphs is fine too if the case is non-trivial.

## Working agreement adopted in your project

The actual rule your project converged on. If you have an existing
`<project>_skill_gaps.md` entry for this gap, paste it verbatim — that's better
than a rewrite.

Include:

- The protocol behavior your project adopted
- Any scope boundaries (in-scope / out-of-scope cases)
- Any rollback or fallback posture

## Why upstream this

What makes this working agreement a good candidate for becoming a skill default?
Examples of strong arguments:

- We've used this rule across N sessions / N projects without amendment.
- The default behavior currently leads to a known anti-pattern in case X.
- The protocol gap caused real friction (cite which sessions / which gaps led to
  this proposal).
- The rule is generic — it applies to projects beyond ours.

Maintainers weight stability and breadth here. A working agreement that's been used
in three projects is much stronger than one that's been used in one.

## Proposed change to SKILL.md / config template

Sketch (or full diff) of what would change in:

- `SKILL.md` — which section, what new content, what existing content shifts
- `wiki-doc.config.template.yaml` — any new config keys, with default values
- `CHANGELOG.md` — Unreleased entry

A draft is helpful but not required for the initial proposal. The discussion may
revise the proposal before any code lands.

## To investigate later (optional)

Items that came up during your project's experience but don't block this proposal
— things to revisit if/when the proposal lands and starts seeing use elsewhere.

## Related

Links to your project (if public), prior issues / discussions, related gaps.

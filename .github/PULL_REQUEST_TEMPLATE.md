<!--
Thanks for the PR! Please fill in the sections below so reviewers can evaluate the
change quickly. Delete sections that don't apply.

If this PR upstreams a skill gap, please make sure a Skill gap proposal issue
exists and is linked below — most gap-proposal PRs benefit from a discussion before
code lands.
-->

## What this PR does

A short description of the change. One paragraph is fine.

## Type of change

- [ ] Bug fix (the AST tool, SKILL.md instructions, or examples)
- [ ] Documentation only (README, CONTRIBUTING, docs/, examples/, comments)
- [ ] Skill gap upstream (changes default protocol behavior — link the proposal
      issue below)
- [ ] New feature (new AST mode, new config key, new section in SKILL.md)
- [ ] Adapter contribution (AST tool for a non-Python language)
- [ ] Other (please describe)

## Checklist

- [ ] **SKILL.md updated** if the change affects protocol behavior or vocabulary
- [ ] **`wiki-doc.config.template.yaml` updated** if new config keys are
      introduced (with REQUIRED / OPTIONAL marking and inline documentation)
- [ ] **`CHANGELOG.md` entry** added under `[Unreleased]`
- [ ] **Backward compatibility** considered — if this is a breaking change, it's
      flagged in the changelog and the migration path is documented
- [ ] **Examples** updated if any companion file or quickstart step is affected
- [ ] **Cross-references** in SKILL.md (Section N → Section M pointers) updated
      if section structure shifted

## Related issue

Closes #(issue number) — or "Discussed in #(issue number)" if this PR is the
implementation of an agreed proposal.

## Testing notes

How did you verify the change works? For AST tool changes, include the test files
or commands used. For SKILL.md changes, note whether you've validated the new
language by running it through an agent on a real module.

## Anything reviewers should know

Edge cases you considered, alternatives you rejected, open questions for
discussion. Use this section to surface anything non-obvious from the diff alone.

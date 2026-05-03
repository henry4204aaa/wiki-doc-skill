# wiki-doc Quickstart

A 10-minute walkthrough from cloning the repo to your first wiki-doc'd module. By the
end you'll have Level 1, Level 2a, and a few Level 3 entries for a small module of
your choice.

This walkthrough assumes you have an LLM agent that consumes Anthropic-style skill
manifests (Claude Code, Cowork, or equivalent). Most of the work happens through your
agent — the only manual command is the AST script.

---

## Prerequisites

- A project with at least one Python module you'd like to document. A 100–500 line
  module is ideal for a first walkthrough.
- Python 3.8+ available on `PATH`.
- An LLM agent connected to your project workspace.
- 10–15 minutes.

---

## Step 1 — Install the skill

From a fresh clone of `wiki-doc-skill`:

```
cd /path/to/your-project
mkdir -p .claude/skills/wiki-doc
cp /path/to/wiki-doc-skill/SKILL.md .claude/skills/wiki-doc/
cp -r /path/to/wiki-doc-skill/scripts .claude/skills/wiki-doc/
```

Or symlink to track upstream:

```
ln -s /path/to/wiki-doc-skill .claude/skills/wiki-doc
```

Either layout works. Symlinking lets you `git pull` upstream changes; copying isolates
your project from upstream evolution.

---

## Step 2 — Initialize the project config

Copy the template into your project's `.claude/` directory:

```
cp /path/to/wiki-doc-skill/wiki-doc.config.template.yaml .claude/wiki-doc.config.yaml
```

Open `.claude/wiki-doc.config.yaml` in your editor. Required fields are marked
`# REQUIRED`. For a first walkthrough, you can leave most fields at their defaults
and only fill in:

- `paths.level1_index` — where the module catalog lives (default `index.md` is fine)
- `verification.pre_edit_rules` — the rule list (default is reasonable for Python)
- `verification.post_edit_commands` — at minimum `python -m py_compile {file}`

If you skip a required field, the agent will ask for it at session start and write
the answer back. So you can also just start the session and let the agent prompt you.

---

## Step 3 — Trigger the skill

Open your LLM agent in the project workspace. Say:

> "Please use the wiki-doc skill to start documenting `mymodule.py`."

(Replace `mymodule.py` with the module you want to document.)

The agent reads SKILL.md, loads your project config (asking for any missing required
fields), and reports what it loaded. You'll see something like:

> Loaded `.claude/wiki-doc.config.yaml` — frozen Last-edit anchors, fixes_log at
> `handoff/fixes_log.md`, doc-only mode for this session.

---

## Step 4 — Walk the salvage protocol

The salvage protocol has five phases. For a first walkthrough you'll do S-2 through
S-4 explicitly; S-1 (review harvest) and S-5 (variable map) are optional first time.

### Phase S-2 — Scaffold

Tell the agent:

> "Run S-2 on `mymodule.py`."

The agent runs the AST script:

```
python .claude/skills/wiki-doc/scripts/ast_index.py mymodule.py
```

Output looks like:

```
DEF	parse_input	12	top
DEF	transform	34	top
DEF	helper	58	cl:transform
CLASS	Validator	78	top
DEF	__init__	80	cls:Validator
DEF	validate	95	cls:Validator
```

The agent uses this to build Level 2a — `indexes/mymodule.md` — listing every
function with its line, scope, and a placeholder description. Level 1 (`index.md`)
gets a row for `mymodule.py` with status `in-progress`.

### Phase S-3 — Pre-documentation audit (optional but recommended)

Tell the agent:

> "Run the pre-S-4 audit on `mymodule.py`."

The agent runs:

```
python .claude/skills/wiki-doc/scripts/ast_index.py mymodule.py --audit
```

You get a Markdown report listing duplicate-name candidates, zero-caller candidates,
and shape anomalies. For a small module this is usually a 10-second read. Decisions
made here (e.g., "delete the inner copy, keep the outer") feed S-4 planning.

### Phase S-4 — Systematic documentation

Tell the agent:

> "Document the first three functions in `mymodule.py`."

The agent drafts Level 3 entries one at a time:

```markdown
### parse_input

**Scope:** top

**Arguments:**
- `path` (str): file path to parse

**Returns:** dict — parsed key-value pairs

**Description:**
Reads a config file at `path` and returns a flat dict. Handles UTF-8 with BOM via
the `utf-8-sig` codec. Raises `FileNotFoundError` if the path doesn't exist.

**Upstream:**
- Line 38 — called by `transform` (intra-module)

**Downstream:** —

**Last edit:** 2026-05-03 — Initial L3 entry from source read of lines 12-30.
```

You approve, request changes, or edit the draft externally and tell the agent. After
each entry, the agent marks the function as `documented` in Level 2a.

For a first walkthrough, do 3–5 functions. The pattern is the same for the whole
module.

### Phase S-5 — Variable mapping (optional first time)

When you're ready to map shared state, tell the agent:

> "Please create the list and mapping of variables and arguments in `mymodule.py`."

The agent runs `--vars`, builds Level 2b (`indexes/mymodule_vars.md`), and surfaces
hidden behaviors (e.g., variables read across functions but not in any function's
arguments).

For a first walkthrough you can skip this and come back to it later.

---

## Step 5 — Wrap up the session

Tell the agent:

> "Wrap up the session."

The agent runs the session-finalization gate (Section 13 in SKILL.md):

- Self-check: are all in-progress L3 entries `documented`? Index cascade complete?
  Forward-pointer for next session noted?
- Presents a draft session report.
- After your "go," archives the prior `session_report.md` (if any) and writes the
  new one.

You now have:

- `index.md` — Level 1 with `mymodule.py` listed as `in-progress`
- `indexes/mymodule.md` — Level 2a with functions, line numbers, scopes, statuses
- `docs/mymodule_docs.md` — Level 3 with the entries you've documented so far
- `handoff/session_report.md` — what happened this session, what's next

Resume in a future session by saying:

> "Continue documenting `mymodule.py` from where we left off."

The agent reads the session report's checkpoint marker and picks up at the next
function.

---

## When wiki-doc doesn't quite fit

The protocol is designed to evolve through real use. When your project surfaces a
case it doesn't cover well — a phase that doesn't quite fit, a verification rule
that needs adjustment, a naming convention that conflicts — you have two paths:

**1. Adapt locally.** File the case in your project's `<project>_skill_gaps.md`
log (see SKILL.md Section 19). Draft a working agreement — by yourself, with help
from any AI agent, or with your team. Your project can carry private working
agreements indefinitely; nothing requires upstreaming. The gap log is structured
precisely so you can keep these private and still have them discoverable to future
agents working in your project.

**2. Discuss upstream.** Open an issue in this repo with your case. Working
agreements that have been stable across multiple sessions or projects are strong
candidates for upstreaming as skill defaults. See
[CONTRIBUTING.md](../CONTRIBUTING.md) for the proposal flow.

The first path is fastest and keeps you unblocked. The second path benefits the
broader community over time, but takes longer to land. Pick whichever fits your
situation — and you can always adapt locally first, then upstream later if the
agreement holds up.

---

## What's next

- **Document the rest of `mymodule.py`** in subsequent sessions, picking up from
  the checkpoint marker.
- **Add another module** to Level 1 by running S-2 on it.
- **Try edit-enabled mode** on a module with known dead code or rotted comments.
  Set `vcs.enabled: true` in your config first if you want commits to land at
  cluster seams.
- **Read `examples/glycomsp_companion.md`** to see how a real project layers
  concrete content (paths, verification rules, naming conventions, bug-file
  taxonomy) on top of the generic skill.
- **Author your own companion file** when your project's conventions stabilize.

---

## Where to learn more

- [`SKILL.md`](../SKILL.md) — the protocol's source of truth, all 22 sections.
- [`wiki-doc.config.template.yaml`](../wiki-doc.config.template.yaml) — full config
  key reference with inline documentation.
- [`examples/glycomsp_companion.md`](../examples/glycomsp_companion.md) — real
  project companion as a worked example.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — for filing issues, proposing gaps, or
  authoring an AST adapter for another language.

---

## Troubleshooting

**The AST script reports a SyntaxError.** Your module isn't valid Python (yet). The
script uses Python's built-in `ast` module, so anything that fails to parse will
fail the script. Fix the syntax error first.

**The agent didn't ask for missing required fields.** Check that
`.claude/wiki-doc.config.yaml` exists. If it's missing, the agent assumes a
default-only config (no required-field prompts).

**Line numbers in Level 2a drift after I edit source.** Tell the agent: "Run a
reference refresh." This invokes R-1 (Section 10) which runs the AST script and
diffs against the current Level 2a, then proposes updates for your approval.

**A function I expected to find is missing from Level 2a.** Defs inside `if False:`
or unreachable branches are flagged in the audit phase but not auto-included in
Level 2a. Check the audit report's "Shape anomalies" section.

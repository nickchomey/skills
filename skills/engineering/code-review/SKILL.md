---
name: code-review
description: "Review the change since a fixed point (commit, jj change ID, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or a landing before merge."
---

Two-axis review of the change between the current head and a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?

Both axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start the two axes with fresh context for a new landing. For a re-review of the same landing after fixes, continue the same two review sessions, re-anchored to the new head; they hold the prior findings and can verify closure. A fresh pair is only for a new landing.

These briefs also serve the implementer's internal review loop before handoff, as directed by the `implement` skill. That loop is not the supervisor's landing review: the implementer creates at most one session per axis with fresh context and reuses it through follow-ups on each new head, rather than spawning a pair per round. On every follow-up, pass the reviewer's `sessionID` to the subagent call and compare the returned id with the original; a fresh prompt with the full brief silently starts a new session and loses the first-round context. The supervisor's own use of the skill stays independent and follows the project's review tiering.

## Model and effort

Pass an explicit variant on every review sub-agent call. The tool's default inherits the current session's effort level, which is often `max`; do not rely on it. Use the same variant for both axes and scale it to the review's difficulty:

- `low` — documentation, comments, copy-only, or a single-file mechanical change; a small process/tool ticket with one narrow check.
- `high` — a standard ticket with tests and several files, but no new cross-cutting mechanism.
- `max` — a cross-cutting architecture change, a new guard/coverage/release mechanism, a production gate, a seam other tickets depend on, or a landing whose failure would invalidate other work.

When uncertain, use the lower level for a clean, narrow diff and the higher one when the diff changes shared behavior or a guard.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point: a commit, a jj change ID, a branch, a tag, a merge-base, `HEAD~5`, etc. If they did not specify one, ask for it.

Use the repo's version control. Capture the diff command and the commit list once, and put both in the sub-agent prompts:

- git: `git diff <fixed-point>...HEAD` (three-dot, against the merge-base), and `git log <fixed-point>..HEAD --oneline`.
- jj: `jj diff --from <base> --to <head>`, and `jj log -r '<base>::<head>' --no-graph`. There is no three-dot merge-base; the base is the change ID the work started from.

Before going further, confirm the fixed point resolves and the diff is not empty. A bad ref or empty diff should fail here, not inside two parallel sub-agents.

When the project reviews every landing before merge, run this skill per landing, not only at the end of a branch.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. The ticket file the project's tracker names.
2. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
3. A path the user passed as an argument.
4. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
5. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. `CODING_STANDARDS.md` and `CONTRIBUTING.md` go on the list when they exist. Also include the repo's agent instructions (`AGENTS.md` or `CLAUDE.md`), its process docs (verification, gotchas), its glossary, its ADRs, and any standing preferences it records. If the repo has no standards file, its agent instructions are the standards source.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Run both axes in parallel

Issue both axis calls together, in the foreground, and aggregate the reports they return. For a new landing, start fresh. For a re-review of the same landing after fixes, send the new base/head and diff to the same two sessions instead of spawning a new pair; they hold the prior findings and can verify closure.

**Standards sub-agent prompt** should include:

- The full diff command and commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Be complete: report every violation you find, one tight paragraph per finding, and stop when the findings are exhausted rather than at a word count."

**Spec sub-agent prompt** should include:

- The diff command and commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong; (d) any acceptance line ticked without a proof on this head, including a clause deferred to another gate, which stays unchecked. Quote the spec line for each finding. Be complete: report every finding you find, one tight paragraph per finding, and stop when the findings are exhausted rather than at a word count."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Aggregate

Present the two reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.

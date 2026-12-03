---
name: uexecute
description: Use to implement an approved plan. Executes phases serially and inline; a plan-declared `### Interface graph` switches to the parallel wave pipeline in waves.md. Runs plan-diff check and consistency sweep after each commit. Forbids silent fallbacks and mutation of external spec/design docs. Dispatches the planner skill when deviations invalidate the plan.
---

> Codex: `${CLAUDE_PLUGIN_ROOT}` means the installed plugin root, `~/.codex/plugins/cache/ultrapack/up/<version>/`.

# Execute

In Codex, read [Codex operations](../codex.md) before starting this stage.

Implement the approved `## Plan` from `docs/tasks/<slug>.md`. Phases run serially and inline by default; a plan-declared `### Interface graph` switches execution to the parallel wave pipeline in `waves.md`. After each phase you run the plan-diff check and consistency pass before moving on. The goal is a working change that honors Design and Plan.

## Before starting

<required>
1. Read the full task file — Design, Invariants (IV), Principles (PC), Assumptions (AS), Unknowns (UK), Plan. Plan is not optional reading. A Trivial task (`/up:make` step 4) has no Plan: the task description and Goal are the contract, and the Tests block below still applies.
2. Scan the plan for ambiguity, missing dependencies, or contradictory steps. Raise now, not after writing half the code.
3. Verify the working copy using Branch / worktree correctness below.
4. When `## Verify` records a pending review fix, keep Status `reviewing`. Inspect existing edits and commits first. Finish and commit only the missing repair changes. Verify the fix diff, record the delivered fix SHA, update the graph delivery pointer as described below, then return to the scoped check in `up:uverify`. Skip the original phase loop.
5. For a repair after verification, match each failed check in the latest `## Verify` to its expected behavior. Inspect subsequent commits and pending edits for that specific fix, including for older records with only failure notes. Preserve partial fixes and unrelated edits. Finish only the missing repairs. Leave completed fixes intact. Commit the completed repairs, selecting only their changes. If no repair edits remain, do not create a commit. Once the repairs are committed, update the graph delivery pointer as described below, then return to `up:uverify` for fresh evidence under its rerun and cost rules. Skip the original phase loop on this path.
6. Otherwise build a checklist with one line per plan phase (or per task if phases are coarse). Keep it in working notes. The task file's Plan is the durable record.
</required>

## Brevity

<required>
Before writing anything into the task file (deviations, known risks), read `${CLAUDE_PLUGIN_ROOT}/skills/_brevity.md`. Apply its six principles. Specifically:
- `### Deviations from plan` and `### Known risks` — create the subsection only when there is content. Do not add an empty "no deviations" line.
The Exception clause still holds: deviations, deferrals, and known risks always carry evidence and "why".
</required>

## Tests — the plan's list is the cap

<required>
- Write only the tests the plan's `### Test strategy` names. More test files in the diff than in the plan → cut back before the commit. No Plan (Trivial path): write no test unless the user asked for one, except a bug fix, which still gets its one reproduction below.
- Bug fix: run the reproduction test against the pre-fix code first (stash the fix or check out the parent commit) and show it red in this message; only then commit the fix. A reproduction that was never red is deleted.
- New coverage of existing behavior: one mutation check — break the covered code on purpose, watch the new test go red, restore. Record the check in the commit message or the task file. Coverage that was only ever green proves nothing.
- Three consecutive runs that edited the test and not the code → stop and ask the user whether the test is worth keeping.
</required>

## Branch / worktree correctness

<red-flags>
Editing the wrong repository is one of the most common bugs. Before any write, confirm:

- For the ordinary task checkout, use the branch and worktree from the task header and step 6 of `/up:make`.
- Inside an active interface graph, workers edit and the dispatcher stages and commits each phase in its recorded private phase worktree and branch. Use the recorded integration worktree and branch for cherry-picks, integration commits, singleton waves, and repairs. After any repair on a delivered graph, inspect its committed diff and record the new delivery SHA before the next verification.
- Compare `git rev-parse --show-toplevel` and `git branch --show-current` with that record before writing. Resolve any mismatch first.

When you dispatch a subagent (`up:explorer`, `up:researcher`), pass the intended working directory explicitly in the prompt. Subagents do not inherit your `cwd` reliably across harnesses.
</red-flags>

## Per-phase loop

Execute phases in plan order, one at a time, inline — you implement, you commit. Implementer subagents exist only to enable parallelism; with a single stream of work the dispatcher does the work directly.

**Parallel path (optional):** if the plan declares `### Interface graph`, read `${CLAUDE_PLUGIN_ROOT}/skills/uexecute/waves.md` and follow its declare → derive waves → dispatch → wiring-check pipeline instead of this loop. Parallelism comes only from that declared graph — never infer ordering or concurrency at runtime.

For each phase:

<required>
1. Announce the phase in one line ("PH2: <name>, starting").
2. Implement the phase's bullets and nothing beyond them: stop short of actions that are clearly beyond what the plan asks. Dispatch `up:explorer` when you need codebase context beyond a quick Grep (below); stop and ask on ambiguity.
3. Inspect the complete prospective commit, including same-file hunks, modes, additions and deletions. Preserve pre-existing staged and unstaged work. If the index or overlapping hunks cannot be isolated safely, construct and verify the task change in a separate clean checkout. After committing, verify the actual parent-to-commit diff against the intended change. Commit only phase changes; message rules in `${CLAUDE_PLUGIN_ROOT}/skills/_principles.md` → Commits.
   At the next task-file update, record each delivery commit SHA and its phase, including later repairs. Record exact task-owned hunks for a mixed commit. Reconcile any commit made just before interruption with the branch history and phase diff. Apply the same rule to deliverables committed during Design or Plan.
4. **Plan-diff check.** Read the phase's commit (`git show <sha>`). For every plan bullet in this phase: is it reflected in the diff? For every change in the diff: is it covered by a bullet, or by a recorded deviation? Any unreported structural gap → record as a deviation and fix forward.
5. **Consistency pass.** If the phase tightened a rule, renamed a symbol, or changed a pattern in one spot, grep the diff and the wider repo for the same pattern. Apply the same change everywhere in the same commit.
6. Mark the phase `completed`.
</required>

## TDD

If Design recorded `TDD: yes`, read `${CLAUDE_PLUGIN_ROOT}/skills/test-driven-development/SKILL.md` (not model-invocable; read it) and follow it for each unit under test:

- Write the failing test, watch it fail for the right reason
- Write the minimal implementation to pass
- Refactor with tests green
- Commit

If `TDD: no`, skip the test-first loop; verification happens in `up:uverify`.

Before dispatching `up:explorer` or `up:researcher` below, see `${CLAUDE_PLUGIN_ROOT}/skills/_principles.md` → Dispatch narration.

## When to dispatch `up:explorer`

- The implementer reported `NEEDS_CONTEXT` and a code map would unblock them
- You need a call graph or execution path beyond what a quick Grep gives
- You need a ranked list of essential files for a feature

Dispatch with tight scope and pass the working directory explicitly. Don't over-use — inline Grep/Read beats a subagent for one-shot lookups.

**Dispatch prompt skeleton:**

```
Scope: <what to trace: feature name, entry point, or specific question>
Working directory: <absolute path>
```

## When to dispatch `up:researcher`

- You need external info: library docs beyond a quick Context7 lookup, how other projects solve a problem, SOTA landscape, cross-source tradeoffs
- The question spans web + library docs + current codebase and needs synthesis

If the question is purely about the current codebase, prefer `up:explorer`. If it's a single doc lookup, inline Context7 is enough.

**Dispatch prompt skeleton:**

```
Question: <the research question, in the shape you want the answer to take>
Sub-questions: <optional: pre-decomposed bullets if you already know the shape>
Working directory: <absolute path, if codebase context is relevant>
Scope hints: <optional: preferred sources, depth, time budget>
```

## Consistency pass — when changing a pattern, sweep for others

<required>
Any time you (or the implementer) change how code handles a pattern — tightening a fallback, renaming a symbol, adding a guard, flipping a default — grep the diff and the wider repo for the same pattern. Skim `git log -p` for the commit that introduced it, in case siblings were added the same way. Apply the change everywhere in the same commit.
</required>

<good-example>
Implementer made `compute_at_k_cursor_l2` raise on empty input to honor "no silent fallbacks". Before the commit lands, grep the diff for sibling metrics (`cursor_l2@L`, `click_f1@L`, `cursor_std_*`) and tighten those the same way, or flag them as deferred with justification.
</good-example>

<bad-example>
Fix one spot, commit, reviewer finds four more siblings, two rounds of fixups, noisier history, tighter-in-some-places-not-others inconsistency in the file.
</bad-example>

## Incidental code smells

Implementers and `up:explorer` report smells they pass; you also hit them while reading code to coordinate. For each: fix it in the same commit when it's in task scope or an easy, low-risk win (Boy-Scout); otherwise append it to the task file's `## Code smells` section as `- <file:line>: <one-line smell>`, and leave it for review's Future-work call. Don't let out-of-scope smells balloon the change. See `${CLAUDE_PLUGIN_ROOT}/skills/_principles.md` → Incidental code smells.

## Don't modify upstream specs or external design docs

<required>
The plan is the contract. External spec files (e.g. anything under `docs/specs/`) are inputs — read-only during execute. If the implementer finds the spec is wrong, they report it and stop. You (the dispatcher) surface it to the user. The user decides whether to update the spec, revise the plan, or continue with a deviation.

Never edit the plan inline to hide a deviation. Never silently edit an external spec. Deviations live in the task file's `## Conclusion → Deviations from plan` section.
</required>

## Forbidden: inventing fallbacks, defaults, or best-effort behavior

<red-flags>
No silent fallbacks. No invented defaults. No "best effort" try/except that swallows the error. If you're tempted to write `.get("attr", 0)` and zero is not a genuine, intended default — don't. Crash > corrupt state.

Never add `try: ... except: pass`. Never catch a broad exception to "keep going". Never substitute a placeholder value so the code "works for now".

If the plan is silent on what to do when X is missing, the answer is: let it raise. Then tell the user this is a potential failure point and add it to the task file's `## Conclusion` as a known risk.
</red-flags>

<bad-example>
```python
# Plan said nothing about missing config. Agent "helpfully" defaults.
timeout = config.get("timeout", 30)
user_id = payload.get("user_id", "anonymous")
```

This hides real bugs. "anonymous" user_ids leak into downstream systems. 30s timeouts mask misconfigured services.
</bad-example>

<good-example>
```python
# Rigid. If it breaks, it breaks loudly.
timeout = config["timeout"]
user_id = payload["user_id"]
```

Then append to the task file's `## Conclusion` under `### Known risks` (create if missing):
> `- config["timeout"] will KeyError if config is partial. Plan didn't specify a default; recommend either adding one with user approval, or validating config at load time.`
</good-example>

Raise these potential failure points with the user immediately, not after execute completes.

## Deviations from plan

A deviation is any structural change from what the plan says. File moved to a different location, method signature different, phase ordering swapped, a phase cut, a phase added.

<required>
When a deviation happens:

1. Do not edit the Plan inline. The plan is the contract that was approved; it stays as-is for the review.
2. Record the deviation in the task file's `## Conclusion` under a `### Deviations from plan` subsection (create if missing). Format: `- <what changed>: <why>`. If no deviation happens, do not create the subsection at all — per `${CLAUDE_PLUGIN_ROOT}/skills/_brevity.md`, empty subsections are deleted, not written.
3. If the deviation is minor (renamed a helper, swapped two steps) — continue execution.
4. If the deviation is structural enough that later phases in the plan no longer apply — stop executing. Invoke `up:uplan` with enough context (what was done, what no longer applies, what new reality is). Let the planner skill update the plan before resuming.
</required>

<good-example>
"Phase 3 planned a new `CacheBackend` class. During phase 2 I discovered an existing `cache/backend.py` with a usable interface. Extending it is simpler.

Appended to `## Conclusion`:
> - Phase 3: used existing `cache.backend.CacheBackend` instead of creating a new one.

Continuing to phase 4: later phases are unaffected."
</good-example>

<bad-example>
Agent edits `## Plan` inline with `<!-- deviation: ... -->` comments. Reviewer now can't tell what the plan *was*, only what it became. Plan-alignment check is compromised.
</bad-example>

## When to stop and ask

- A plan instruction is ambiguous or self-contradictory
- A dependency the plan assumes is missing
- A test fails in a way that suggests the plan is wrong (not just the implementation)
- Verify would obviously fail even after you finish
- You're about to invent a fallback / default / catch-all
- You're about to start a costly run beyond the plan's count (`${CLAUDE_PLUGIN_ROOT}/skills/_principles.md` → Costly runs)

Don't force through. Ask.

## Never

- Start on `main`/`master` without explicit user consent if the plan specified a branch
- Skip the commit between phases
- Claim complete without running what you built
- Push to remote without explicit user consent, unless the project's policy allows it
- Edit the Plan section to hide a deviation
- Edit an upstream spec file during execute (flag issues, don't mutate)
- Invent a silent fallback to avoid stopping
- Commit without running the plan-diff check and consistency pass

## Terminal state

All phases done and committed in the verified delivery checkout (for a graph, use the integration handoff in waves.md) → invoke `up:uverify`. Do not skip to review. Do not finish the branch yourself.

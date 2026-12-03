# Parallel phase dispatch — interfaces, waves, wiring

> Codex: `${CLAUDE_PLUGIN_ROOT}` means the installed plugin root, `~/.codex/plugins/cache/ultrapack/up/<version>/`.

The optional parallel path for `up:uexecute`, and the declaration format `up:uplan` uses to enable it. Applies only when the task's `## Plan` declares `### Interfaces` and `### Interface graph`; without them, execute runs its serial per-phase loop and this file never applies.

## Declaring (plan side)

### Format

```markdown
### Interfaces
- IF1: `<signature>`: <contract sentence>
- IF2 [blocks]: `<signature>`: <contract sentence, including why it blocks>

### Interface graph
- PH1              -> IF1, IF2   @ src/foo/parser.py
- PH2  IF1         -> IF3        @ src/bar/consumer.py
- PH3  IF2, IF3 ->               @ tests/test_wiring.py
```

Older plans separate the parts of an IF line with ` — `; read both forms.

### Semantics

- An interface is a cross-phase contract: a function/method signature, a shared SKILL.md section anchor, or any API shape that one phase produces and another phase consumes.
- The consume arrow (`IF<N> ->`) means runtime coupling — one phase's output is the other phase's input. Doc-only phases that merely reference a prior phase's plan text are sources, not consumers; leave the consume side empty.
- `@ <paths>` marks the filesystem boundary for each phase. Paths declared by phases in the same wave must be disjoint; the executor uses them to check both paths and their content before staging and after integration.
- Waves are derived from the graph by topo-sort over `[blocks]` edges only — non-blocking IF edges (the default) do not create wave boundaries, since the IF declaration is sufficient context for the consumer. Phases linked only by non-blocking IFs land in the same wave and run in parallel. Do not hand-declare waves; declare the graph and the blocking flags, and let the executor derive them.
- Omit both subsections for single-phase plans — and for any plan the planner intends to run serially.

### Blocking interfaces

By default, an IF is non-blocking: its declared signature is the contract, and a consumer can be implemented in parallel with the producer (the wiring check reconciles any drift after the wave). Mark an IF `[blocks]` when:

- The consumer needs the producer's actual output, not just the signature — e.g. a generated config file, an applied DB migration, a fixture that must exist on disk, a doc anchor that must resolve at lint time.
- The producer is large, risky, or critical enough that the planner does not want dependent work running concurrently — better to land it, verify it, then build on top. Planner/dispatcher discretion.

Use `[blocks]` sparingly — every block reduces parallelism. Non-blocking is correct for ordinary code interfaces (function signatures, class shapes, SKILL.md anchors) where the declaration carries the contract.

### Planner self-review for the graph

Every phase declares `@ <paths>`; paths declared by phases in the same wave are disjoint; every IF consumed by any phase is defined in `### Interfaces`; every IF defined is produced by exactly one phase; every `[blocks]` annotation has a stated reason in the IF's contract sentence.

## Executing (dispatch side)

### Reading the graph

Parse each line of the form `PH<N>  <consumes-CSV> -> <produces-CSV>   @ <paths-CSV>`. Empty left of `->` = source (no consumed IFs). Empty right = sink. Collect Owns (`@`), Consumes (left), Produces (right) per phase. For each IF in Consumes, look up its kind in `### Interfaces`: `[blocks]` = blocking edge (creates wave boundary), bare = non-blocking (ignored by topo-sort).

### Wave derivation

- Wave 1: phases with no blocking Consumes (their consumed IFs are all non-blocking, or they consume nothing).
- Wave N+1: phases whose every blocking Consumes IF is produced by phases in waves 1..N.
- Repeat until all phases are assigned.

If a wave reduces to one phase, edit inline in the isolated integration checkout using the serial loop. Preserve the ownership and resume checks below.

### Disjointness check

Before dispatching a wave, verify the `@` sets of all phases in that wave are pairwise disjoint. On overlap: halt, tell the user which paths conflict between which phases, and do not dispatch.

### Choosing the implementer model

Every phase dispatches `up:implementer`. For a trivial phase — unambiguously mechanical and well-localized: single-file typo or copy fix, mechanical rename, import/lint cleanup, version/changelog bump, doc edit with no behavioral claims — pass dispatch-time `model: sonnet` on the Agent call and append the scope-check paragraph to the dispatch prompt (below). Dispatch without the override unless every criterion is met; if unsure, don't override.

If a sonnet-dispatched implementer returns `NEEDS_CONTEXT` reporting the phase isn't trivial, re-dispatch the same phase without the `model: sonnet` override — the scope check correctly bounced a non-trivial phase.

### Dispatch prompt

Pass:
- Full verbatim text of the phase from `## Plan`
- `### Invariants` (IV), `### Principles` (PC), `### Assumptions` (AS) from `## Design`
- TDD decision (from Design — `yes` or `no (reason)`)
- Test strategy lines that apply to this phase (from `### Test strategy`, or `none`) — the implementer writes no other test
- Absolute working directory (subagents do not inherit `cwd` reliably across harnesses)
- Expected private phase branch at the pinned wave base
- `Commit mode: defer` — implementers report unstaged changes in their phase worktrees. The dispatcher stages and commits
- `Owns`, `Implements`, `Consumes` — sourced from the graph line

Do not pass: session history or prior-phase chatter; the full task file; later phases; rationale behind design decisions — the plan is the contract.

```
Phase: <verbatim PHN text from ## Plan>
Invariants: <IV1, IV2, ...>
Principles: <PC1, PC2, ...>
Assumptions: <AS1, AS2, ...>
TDD: <yes | no (reason)>
Working directory: <absolute path>
Branch: <private phase branch>
Commit mode: defer
Owns: <comma-separated paths from the graph's @>
Implements: <IF<n>, ...>                                    (if this phase produces any)
Consumes: <IF<n>, ...>                                      (if this phase consumes any)
```

For `model: sonnet` dispatches, append the scope-check paragraph to the prompt:

```
Scope check: this phase was dispatched as trivial. Before writing, sanity-check that it
really is: single file or tightly localized, mechanical (no design judgment), no new
logic, no TDD. If the phase requires reading multiple files to make a decision,
introducing or changing an interface, or any non-mechanical reasoning, stop and report
NEEDS_CONTEXT stating why it isn't trivial. Do not silently push through.
```

### Dispatching the wave

See `${CLAUDE_PLUGIN_ROOT}/skills/_principles.md` → Dispatch narration — one line firing the wave, one line as each implementer's notification arrives.

All implementer dispatches for the wave MUST occur in a single assistant response containing multiple concurrent `Agent` tool calls (subagents run in the background by default), so they fire concurrently and you receive notifications as each completes. Dispatching one implementer, waiting, then dispatching the next is sequential, not parallel — if a wave was announced, all its phases go out together.

A consumer is dispatched in parallel with its producer; the IF declaration in `### Interfaces` is the consumer's ground truth for the signatures it depends on.

### Serialized commit protocol

Before dispatch, create a clean integration worktree on a private branch from the verified task tip. Use this checkout for subsequent waves. Pin its current commit as the wave base. For each concurrent phase, create a separate clean Git worktree and private branch from that same base. Verify each branch, HEAD, index and working path. Record base, paths and branches in the task file before dispatch. Send each implementer its own path and branch. Use the project's worktree setup for required dependencies. Keep the original checkout and its index intact.

After workers return, integrate successful phases in ascending order:

1. In the phase checkout compare status (including untracked files), working diff, and index against the pinned base. Require an untouched index. Inspect the actual changes against the phase report, plan and declared paths. Include both sides of renames and all deletions. Resolve unexpected content before staging.
2. Stage only those changes with `git add -A -- <owned changed paths>` in that checkout. Inspect the complete staged diff, including contents, modes and binary changes. Record the intended `git write-tree` result. Commit there and verify the commit's parent and tree against the pinned base and recorded tree.
3. In the clean integration checkout apply that phase commit with `git cherry-pick --no-commit <phase-sha>`. Compare the staged patch with the source phase patch, including file modes, bytes and deletions. Concurrent phase paths are disjoint, so their pre- and post-image blobs must match. Stop on conflict or unexpected content. Commit and verify the resulting tree against the inspected index tree. Record the phase and integrated SHAs at the next task-file update.
4. On resume, inspect recorded branches, commits, pending index and worktrees. Match parent, path changes and content to each phase before deciding whether to stage, finish a pending integration or skip a completed phase. Resume a legacy wave with a shared or dirty index only after attributing its existing hunks and copying the proven phase changes to separate clean worktrees. Keep unresolved hunks intact and the phase pending.
5. Run the plan-diff check, consistency pass and wiring check in the integration checkout. Advance the task checkout only by a safe fast-forward from the expected tip with a clean index and worktree. If it moved or carries local edits, retain the integration branch for reconciliation through the project's branch or PR workflow. Record the integration branch, worktree and delivered SHA in the task file in the delivery checkout. Keep a durable pointer to it in the originating task record without changing unrelated work. For a dirty original checkout, use the integration checkout as the delivery checkout through Verify and Review. On resume follow that pointer. Verify its path, branch, revision and absence of uncommitted deliverables before running checks. A subsequent bookkeeping commit may carry the pointer itself. Confirm that every intervening change is task metadata and the deliverable bytes still match. If verification or review changes the deliverable, replace the pinned delivery SHA with the verified repair commit. If it cannot be selected, remain in `executing`. Remove only clean disposable worktrees after the integrated commits are durably reachable. Preserve interrupted work.

Implementer status handling: `DONE` → protocol above; `DONE_WITH_CONCERNS` → read the concerns, resolve or record them, then protocol; `NEEDS_CONTEXT` → supply missing context, re-dispatch; `BLOCKED` → diagnose — if the plan is wrong, invoke `up:uplan`; if context-only, re-dispatch. Do not retry identically.

### Failure handling

- On `BLOCKED` or `NEEDS_CONTEXT` from one phase: do not abort sibling phases mid-work. Wait for all siblings to return, commit their successful results per the protocol above, then diagnose the failure — re-dispatch with corrected context, invoke `up:uplan` if the plan is wrong, or stop and ask the user.
- A failure in one phase never rolls back a sibling's already-committed work.

### Wiring check

Runs once, after the final wave's phases commit. For non-blocking IFs, consumers were dispatched against the IF declaration rather than the producer's actual output — this is the reconciliation step, catching every place a producer drifted from the declared signature.

For each `IF<n>` declared in the Plan's `### Interfaces`:

1. Identify the IF's named symbol or anchor (the identifier named in the IF's signature bullet).
2. Grep the repo for callers or references of that symbol.
3. For code IFs: verify each call site matches the declared signature.
4. For doc IFs (where the "signature" is a section anchor or declared public contract of a SKILL.md): grep for the declared anchor or reference and verify it resolves.
5. On mismatch: log under `## Conclusion → ### Deviations from plan` with `IF<n>: <mismatch description>`. Decide whether to re-dispatch the offending phase (implementation error), invoke `up:uplan` (plan declared the wrong signature), or continue with a recorded deviation.

# Verify task changes through review and parallel execution

**Status:** verifying
**Branch:** codex/verified-task-delivery
**Review base:** 862387bd1be14fc53a1dd76b82b7e5a0bd6d9765
**Goal:** Review the full delivered change, verify behavioral repairs on their delivered revision and preserve other contributors' work during phase commits. Release requires evidence in both supported clients.

## Design

Capture the pre-task revision and delivery commits. Use a verified range for contiguous work and attributable patches for interleaved work. Keep review fixes open until the affected checks and smoke pass. Give concurrent phase workers independent worktrees and let the dispatcher stage and commit.

### Invariants

- IV1. The maintainer receives all attributable delivery changes on direct main, branches and resumed tasks.
- IV2. A failed, unavailable or interrupted required fix check keeps review pending.
- IV3. Phase integration preserves the original checkout, index and sibling changes, including edits to the same file.
- IV4. A candidate must catch every predefined blocking fixture and introduce no false blocker on the clean control.

## Plan

1. Record the review base, phase commits and recovery rules in the shared workflow. Keep both client reviewer roles consistent.
2. Persist pending review fixes and route the targeted checks back to the calling review after success or repair.
3. Isolate wave worktrees, verify committed content and resume partially integrated work. Retain the serial path for plans without a graph.
4. Verify Git cases in disposable repositories. Replay a known billing defect and its clean control three times per client and version with matching settings. Verify plugin entry points and rollback before release. Project-specific CI and certificate checks belong to the consumer repository.

### Rollback

Keep the previous released plugin available. Resume a candidate-written task on the previous release only with an explicitly verified review input and final-revision checks. Finish a graph plan serially in a clean checkout after recovering its individual commits and unfinished changes. Preserve any open verification record.

## Verify

Release validation pending.

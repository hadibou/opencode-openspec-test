# Git Workflow

This document describes how work moves through Git in this repository: where an issue is implemented, how commits record the work, how a pull request presents it for review, and how the branch and worktree are cleaned up after merge. For setup and the documented commands, see [README.md](README.md); for repository structure and the change flow, see [architecture.md](architecture.md); for the roles that carry out each step, see [agents-spec.md](agents-spec.md).

## Purpose

This document makes the repository's Git mechanics reviewable. It explains the branch, worktree, commit, pull request, and cleanup conventions so a reader can answer where work happens, what each step produces, and which gates must pass before a change reaches the default branch. It covers the issue-to-merge path only; components and test architecture belong to [architecture.md](architecture.md), and role responsibilities belong to [agents-spec.md](agents-spec.md).

## Branches and Worktrees

`main` is the default branch. Every completed change lands there, and no work is committed directly to it.

Each issue is implemented on an issue-specific branch. That branch is checked out in its own Git worktree, created from `main`, so the work is isolated from other changes. The primary checkout is not used for implementation: keeping it on `main` leaves the main working tree clean and stops parallel issues from colliding in the same directory.

The branch and its worktree are the unit that carries a single issue from implementation through review. Their names trace back to the issue so the connection between the branch and the request stays visible.

## Commits

Commits are made on the issue-specific branch, in the worktree that holds it. Each commit stays focused on the change: it carries the documentation edits and the OpenSpec change artifacts for one issue rather than mixing unrelated work.

Commits reference the issue or the OpenSpec change so the history is traceable. A reader can move from a commit back to the request it serves and forward to the plan that describes it, without relying on conversation history.

## Pull Requests

There is one pull request per issue. It presents the branch for review and links the issue and the OpenSpec change, so the request, the plan, and the diff are reachable from one place.

The pull request is the review surface. Review happens on the pull request against the diff it carries and the change it names.

## Review and Merge

Review runs against the approved OpenSpec change for the issue. A reviewer checks that the work matches the proposal, design, specification deltas, and tasks rather than judging the work in isolation.

Before merge, the documentation test command and strict OpenSpec validation must pass. The test command is run from the repository root:

```bash
./scripts/test-md.sh
```

Alongside it, `openspec validate --strict` must report no problems for the change. A failing gate stops the workflow until the responsible step corrects it; neither gate is waived.

When review accepts the work and both gates pass, the pull request is merged into `main`.

## Cleanup

After merge, the OpenSpec change is archived so its accepted specification deltas become part of the main specifications. The archive step is what carries the change out of the active change directory and into the main specification set.

Once the work is merged and archived, the issue branch and its worktree are removed. Cleanup keeps the repository free of stale branches and worktrees so the next issue starts from a clean state.

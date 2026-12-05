# Design

## Context

See `proposal.md` - Why. The repository is documentation-only. `openspec/config.yaml` defines the deliverables as Markdown in `docs/`, and `docs/README.md`, `docs/architecture.md`, and `docs/agents-spec.md` already exist on the default branch. `scripts/test-md.sh` checks that `docs/` exists, that every `docs/*.md` is non-empty and has a top-level `#` header, and optionally lints shell scripts. The existing `project-documentation` specification already fixes the README documentation-set listing, the architecture structure, and the Markdown quality rules, so this change extends that capability rather than introducing a new one.

The reusable facts for the new document come from what the pipeline actually does and from the repository state: `main` is the remote HEAD, the current work happens on an issue-specific branch checked out in a worktree outside the primary checkout, commits carry documentation and OpenSpec changes, one pull request per issue is the review surface, and a change is archived after merge. The repository does not document Git mechanics today.

## Goals / Non-Goals

**Goals:**

- Give the documentation set one place that explains how Git is used from issue branch to cleanup.
- Describe each step through the artifact it produces (branch, worktree, commit, pull request, review, merge, archive) so readers can verify it.
- Make the new document reachable from `docs/architecture.md` without disturbing the architecture document's structure.
- Keep the new document stable across environments by describing steps rather than command wrappers.
- Preserve the existing README invariant that every `docs/*.md` file appears in its documentation-set table.

**Non-Goals:**

- Editing `docs/agents-spec.md`. It keeps ownership of roles and handoffs; the new document links to it.
- Documenting tool permissions, model selection, or provider configuration.
- Mandating a commit-message format, merge strategy, release tagging, hotfix flow, or force-push policy.
- Copying Git commands from the pipeline tooling into prose.
- Changing `scripts/test-md.sh`, `.opencode/`, or `openspec/config.yaml`.

## Decisions

1. **A separate document instead of a new section in `architecture.md`.** The issue names `docs/git-workflow.md`, and branch, commit, pull request, and cleanup mechanics are a different concern from components and test setup. Alternative: extend the architecture document's change workflow section. Rejected because it would make one file answer structure and procedural Git questions and would enlarge the review surface of an existing spec.

2. **Six H2 sections: purpose, branches and worktrees, commits, pull requests, review and merge, cleanup.** The order follows the lifecycle of a change and gives every requirement a stable target. Alternative: organize by Git command type (`branch`, `commit`, `push`, `merge`). Rejected because command-oriented sections invite a command cookbook that drifts from the pipeline wrapper.

3. **Conceptual prose, not a command reference.** The pipeline wraps Git commands, and the wrapper is environment-specific, so the document names the step and the artifact it produces. Alternative: include a cookbook of `git worktree`, `git commit`, and `git push` invocations. Rejected because it would duplicate tooling, conflict with the wrapper, and stale quickly.

4. **Generic branch naming.** The current branch is named with the issue number and a short slug, while the OpenSpec change uses an `issue-` prefix. The document says "an issue-specific branch created from `main`" rather than fixing a pattern. Alternative: document the exact branch pattern. Rejected because the two naming schemes differ today and a pattern in prose would become another thing to keep in sync.

5. **Architecture links are additive, in the introduction and the change workflow section.** The introduction gains a pointer for day-to-day mechanics, and the existing change workflow paragraph gains a pointer at the point where branch and pull request steps are described. Alternative: add a new H2 section for Git. Rejected because the existing architecture requirement fixes its H2 set, and linking is enough to reach the detail.

6. **README gets one table row, nothing else.** The existing requirement says every `docs/*.md` file is listed in the documentation-set table, so adding the file without the row would break an already-approved requirement. Alternative: also add a workflow sentence linking to the new file. Rejected as unnecessary duplication; the architecture document already owns the workflow pointers, and the table row is the minimum change that keeps the invariant true.

7. **Cross-link the new file to the existing set.** `docs/git-workflow.md` links back to `README.md`, `architecture.md`, and `agents-spec.md` so a reader can move between setup, structure, roles, and mechanics. Alternative: link only to the architecture document. Rejected because the README is the entry point and the agent specification explains who performs each Git step.

## Risks / Trade-offs

- **Documentation drifts from the pipeline** -> The document names steps and artifacts, avoids command wrappers, and records the commit-format and branch-pattern questions as open rather than encoding them.
- **Overlap with `architecture.md` and `agents-spec.md`** -> Ownership is explicit: architecture covers components, test setup, and high-level flow; the agent specification covers roles and handoffs; the Git document covers branches, commits, pull requests, and cleanup.
- **A reader mistakes the document for an enforced policy** -> The proposal records this as an open question; no tooling validates agreement with the document.
- **The default branch name changes** -> The document states `main`, which matches the current remote HEAD; a future rename is a one-line edit.
- **Empty issue body leaves scope ambiguous** -> The file set and acceptance criteria come from the issue title; the proposal records assumptions and open questions so review can correct them before implementation.
- **Adding a file breaks the README documentation-set invariant** -> The tasks include the README row and a check that every `docs/*.md` file is listed exactly once.

## Migration Plan

Not applicable. The change adds one Markdown file and makes additive edits to two others. Rollback deletes `docs/git-workflow.md` and reverts the link and table-row edits; no runtime, data, or deployment impact.

## Open Questions

See `proposal.md` - Open questions. They concern whether the document is normative, whether a commit-message convention is intended, whether the exact branch pattern should be named, and whether release or hotfix flows belong in a later change. None of them changes the file set, the specification, or the task breakdown.

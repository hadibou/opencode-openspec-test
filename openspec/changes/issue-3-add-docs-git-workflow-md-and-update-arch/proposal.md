# Proposal

## Why

Issue #3 asks for a dedicated `docs/git-workflow.md` and for `docs/architecture.md` to link to it. The documentation set currently explains the project purpose, repository structure, validation flow, and agent responsibilities, but it never states how Git itself is used: where work happens, how branches and worktrees relate to an issue, what a commit or pull request carries, and which gates must pass before merge and cleanup. Readers have to infer those mechanics from tooling and commit history. A written Git workflow makes the repository's branch, commit, pull request, and cleanup rules reviewable and gives the architecture document a stable target to link to.

## What Changes

- **Create `docs/git-workflow.md`.** One H1, with H2 sections for purpose, branches and worktrees, commits, pull requests, review and merge, and cleanup. The document describes the workflow conceptually, names the artifacts each step produces, and avoids environment-specific command wrappers.
- **Update `docs/architecture.md`.** Add repository-relative links to `git-workflow.md` in the introduction and in the existing "Change Workflow" section, so a reader can move from structure and flow to the Git mechanics. Existing headings and content otherwise stay intact.
- **Update `docs/README.md` minimally.** Add `git-workflow.md` to the existing "Documentation Set" table so the table still lists every `docs/*.md` file. No section is added, removed, or reordered.
- **Cross-link, do not duplicate.** `docs/git-workflow.md` links back to `README.md`, `architecture.md`, and `agents-spec.md`. `docs/architecture.md` continues to own components, test architecture, and the high-level change flow; the new file owns the Git mechanics.
- **No tooling changes.** `scripts/test-md.sh`, `.opencode/`, and `openspec/config.yaml` are unchanged; the existing test command and strict OpenSpec validation are the acceptance gate.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `project-documentation`: adds a requirement for the Git workflow document, extends the README documentation-set listing to include it, extends the architecture document's links to it, and updates the Markdown validity and cross-reference requirements to cover the new and modified files.

## Impact

- **Files created:** `docs/git-workflow.md`.
- **Files modified:** `docs/architecture.md`, `docs/README.md`.
- **Files intentionally untouched:** `docs/agents-spec.md`, `scripts/test-md.sh`, `.opencode/`, `openspec/config.yaml`.
- **Code, APIs, dependencies:** none.
- **Validation:** `./scripts/test-md.sh` from the repository root, and `openspec validate issue-3-add-docs-git-workflow-md-and-update-arch --strict`.

## Assumptions

- The issue has no body text; the title is the full request. The deliverables are the new Git workflow document and the architecture links to it, plus the README table row required to keep the existing documentation-set invariant true.
- `docs/git-workflow.md` describes the workflow this repository actually exercises: work starts from the default branch `main`; each issue is implemented on its own branch in an isolated worktree; commits on that branch carry the OpenSpec change and the documentation edits; one pull request per issue links the issue and the change and is the review surface; review and validation pass before merge; after merge the change is archived and the branch and worktree are cleaned up.
- The document is conceptual rather than a command cookbook. Git commands are wrapped by the pipeline tooling and vary by environment, so the file names the steps and artifacts instead of copying environment-specific wrappers that would go stale.
- The default branch name `main` is taken from the repository's remote HEAD. The exact issue branch naming pattern is described generically ("an issue-specific branch created from `main`") because the current branch name and the OpenSpec change name use different prefixes.
- `docs/architecture.md` keeps its single H1 and every existing H2 and H3 section. Only links are added, in the introduction and in the existing "Change Workflow" section.
- `docs/README.md` keeps its single H1 and every existing H2 section. The only change outside the documentation-set table is none; `git-workflow.md` is added as one row.
- The new document avoids model or provider identifiers, absolute filesystem paths, the GitHub Project number, board status names, and credentials, matching the constraint already established for the documentation set.
- Detailed conflict resolution, hotfix, release-tagging, and force-push policies are out of scope. The document covers the issue-to-merge path only.
- Plan status is reported from `tasks.md` alone: the Plan block on the issue reproduces the checkbox lines of `tasks.md` verbatim, in order, with their checked state, so the issue never carries a paraphrased or stale task list.

## Open questions

- Should `docs/git-workflow.md` become a normative policy that tooling enforces (for example, a required commit-message format), or stay descriptive documentation? This plan assumes descriptive: no validation enforces agreement between the document and the pipeline.
- Is a commit-message convention (such as Conventional Commits) intended as a rule, or is the current history merely incidental? This plan does not mandate a format; it only requires commits to be focused and traceable to the issue and change.
- Should the document name the exact issue branch pattern used by the pipeline, or stay generic so it survives a naming change? This plan stays generic.
- Are release tagging, hotfix branches, or history-rewrite rules in scope for a later issue? This plan treats them as out of scope.
- These questions do not change the proposed file set or acceptance criteria; they can be answered during review without reshaping the tasks.

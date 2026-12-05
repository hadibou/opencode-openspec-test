# Tasks

## 1. Git workflow document (`docs/git-workflow.md`)

- [x] 1.1 Create `docs/git-workflow.md` with exactly one H1 and H2 sections named "Purpose", "Branches and Worktrees", "Commits", "Pull Requests", "Review and Merge", and "Cleanup"; verify the file starts with exactly one `# ` heading and no heading level skips a step.
- [x] 1.2 Under "Branches and Worktrees" and "Commits", state that `main` is the default branch, that each issue is implemented on an issue-specific branch in its own worktree created from `main`, that the primary checkout is not used, and that commits stay focused on the change and reference the issue or OpenSpec change; verify every one of those statements appears.
- [x] 1.3 Under "Pull Requests", "Review and Merge", and "Cleanup", state that one pull request per issue links the issue and the change, that review happens against the approved OpenSpec change, that `./scripts/test-md.sh` and `openspec validate --strict` pass before merge, and that the change is archived and the branch and worktree removed after merge; verify every one of those statements appears.
- [x] 1.4 Link from `docs/git-workflow.md` to `README.md`, `architecture.md`, and `agents-spec.md` with repository-relative paths; verify all three links resolve and that the file contains no absolute path, model or provider identifier, project number, board status name, credential, or environment-specific command wrapper.

## 2. Architecture links (`docs/architecture.md`)

- [x] 2.1 Add one repository-relative link to `git-workflow.md` in the introduction and one in the existing "Change Workflow" section of `docs/architecture.md`; verify both links resolve, the file still has exactly one H1, and its existing H2 and H3 headings are unchanged.

## 3. README documentation set (`docs/README.md`)

- [x] 3.1 Add one row for `git-workflow.md` to the "Documentation Set" table in `docs/README.md`; verify every `docs/*.md` file is listed exactly once, the new link resolves, and the file still has exactly one H1 and all of its existing H2 sections.

## 4. Validation

- [x] 4.1 Review `docs/git-workflow.md`, `docs/architecture.md`, and `docs/README.md` for a single H1 per file, heading levels that do not skip a level, and fenced code blocks with a language identifier; fix any violation and re-check the affected file.
- [x] 4.2 Run `openspec validate issue-3-add-docs-git-workflow-md-and-update-arch --strict` from the repository root and verify it reports no problems.
- [x] 4.3 Run `./scripts/test-md.sh` from the repository root and verify it exits with status 0.

## Workflow follow-up

- Archive the change after review and merge, and verify the archived delta updates `project-documentation` without unresolved requirements.
- Report progress from this file: every plan announcement reproduces these checkbox lines verbatim, once each and in this order, with the checked state shown here, so the issue snapshot and `tasks.md` never disagree.

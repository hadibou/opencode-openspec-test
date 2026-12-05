# Tasks

## 1. Troubleshooting guide (`docs/troubleshooting.md`)

- [ ] 1.1 Create `docs/troubleshooting.md` with exactly one H1 and H2 sections named "Purpose", "How to Use This Guide", "Planning Failures", "Implementation Failures", "Integration Failures", "Review Failures", "Validation Failures", "Failed Gates", and "Blocked or Escalated Work"; verify the file starts with exactly one `# ` heading and no heading level skips a step.
- [ ] 1.2 Under "Planning Failures" and "Implementation Failures", state the observable symptoms and the recovery route: a vague or contradictory issue is resolved by planning recording an open question or asking on the issue before implementation starts; an unexecutable task stops and is reported; a documentation defect is fixed and re-tested, while a plan gap returns the work to planning; verify every one of those statements appears.
- [ ] 1.3 Under "Integration Failures", "Review Failures", and "Validation Failures", state that integration corrects the Git state and re-establishes the pull request without changing content, that review changes return the work to implementation and require a new review, and that a failing check is reported and corrected by the responsible role and then re-run; verify every one of those statements appears.
- [ ] 1.4 Under "Failed Gates" and "Blocked or Escalated Work", name `./scripts/test-md.sh` and `openspec validate <change-name> --strict` as the gates that are run from the repository root after a fix and never waived, and state that a role that cannot proceed stops and reports the blocker on the issue without guessing or widening scope; verify every one of those statements appears.
- [ ] 1.5 Link from `docs/troubleshooting.md` to `README.md`, `architecture.md`, `agents-spec.md`, and `git-workflow.md` with repository-relative paths; verify all four links resolve and that the file contains no absolute path, model or provider identifier, project number, board status name, credential, or environment-specific command wrapper.

## 2. Agent specification (`docs/agents-spec.md`)

- [ ] 2.1 Add an H2 "Error Recovery" section between "Handoffs and Artifacts" and "Boundaries and Guardrails" in `docs/agents-spec.md`; verify the section order, the file still has exactly one H1, and every existing H2 and role subsection is unchanged.
- [ ] 2.2 In the "Error Recovery" section, state for planning, implementation, integration, review, and validation what the role does when it cannot complete its work as specified and which role receives the work next; verify all five stages are named and each failure path names both the owning role and the next role.
- [ ] 2.3 Add one pointer from the "Blocked means stop" guardrail to the "Error Recovery" section and include a repository-relative link to `troubleshooting.md` in that section; verify the guardrail and the recovery section agree, the link resolves, and the file contains no absolute path, model or provider identifier, project number, board status name, or credential.

## 3. README documentation set (`docs/README.md`)

- [ ] 3.1 Add one row for `troubleshooting.md` to the "Documentation Set" table in `docs/README.md`; verify every `docs/*.md` file is listed exactly once, the new link resolves, and the file still has exactly one H1 and all of its existing H2 sections.

## 4. Validation

- [ ] 4.1 Review `docs/troubleshooting.md`, `docs/agents-spec.md`, and `docs/README.md` for a single H1 per file, heading levels that do not skip a level, and fenced code blocks with a language identifier; fix any violation and re-check the affected file.
- [ ] 4.2 Run `openspec validate issue-4-add-docs-troubleshooting-md-and-update-e --strict` from the repository root and verify it reports no problems.
- [ ] 4.3 Run `./scripts/test-md.sh` from the repository root and verify it exits with status 0.

## Workflow follow-up

- Archive the change after review and merge, and verify the archived delta updates `project-documentation` without unresolved requirements.
- Report progress from this file: every plan announcement reproduces these checkbox lines verbatim, once each and in this order, with the checked state shown here, so the issue snapshot and `tasks.md` never disagree.

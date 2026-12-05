# Proposal

## Why

Issue #4 asks for a dedicated `docs/troubleshooting.md` and for the error-recovery guidance in `docs/agents-spec.md` to be updated. The documentation set explains the roles, their handoffs, the repository structure, and the Git mechanics, but a reader whose change has stalled has nowhere to look for the recovery path. `docs/agents-spec.md` states that a blocked role must stop and report, yet it never says what happens next or which role resumes the work. A troubleshooting guide makes failure handling reviewable and keeps the stop-and-report guardrail connected to an actual recovery route.

## What Changes

- **Create `docs/troubleshooting.md`.** One H1, with H2 sections for purpose, how to use the guide, recovery by pipeline stage (planning, implementation, integration, review, and validation), failed gates, and blocked or escalated work. Each stage section lists the symptoms a reader can observe and the recovery path that returns the work to the role that owns the fix. The guide links back to `README.md`, `architecture.md`, `agents-spec.md`, and `git-workflow.md`.
- **Update `docs/agents-spec.md`.** Add an H2 "Error Recovery" section, after "Handoffs and Artifacts" and before "Boundaries and Guardrails", that states what each role does when it cannot complete its work as specified and which role receives the work next. Add one pointer from the existing "Blocked means stop" guardrail to that section and to `troubleshooting.md`, so the two do not drift apart. Every existing H2 and role subsection stays intact.
- **Update `docs/README.md` minimally.** Add `troubleshooting.md` to the existing "Documentation Set" table so the table still lists every `docs/*.md` file. No section is added, removed, or reordered.
- **Cross-link, do not duplicate.** `docs/troubleshooting.md` owns symptom-to-recovery guidance. `docs/agents-spec.md` keeps ownership of roles, authority boundaries, and the recovery handoff between roles. `docs/git-workflow.md` keeps the branch, commit, pull request, merge, and cleanup mechanics. The troubleshooting guide links to them rather than restating them.
- **No tooling changes.** `scripts/test-md.sh`, `.opencode/`, and `openspec/config.yaml` are unchanged; the existing test command and strict OpenSpec validation remain the acceptance gate.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `project-documentation`: adds a requirement for the troubleshooting guide, adds an error-recovery requirement for the agent specification, extends the README documentation-set listing and the agent-specification structure requirement, and updates the Markdown validity and cross-reference requirements to cover the new and modified files.

## Impact

- **Files created:** `docs/troubleshooting.md`.
- **Files modified:** `docs/agents-spec.md`, `docs/README.md`.
- **Files intentionally untouched:** `docs/architecture.md`, `docs/git-workflow.md`, `scripts/test-md.sh`, `.opencode/`, `openspec/config.yaml`.
- **Code, APIs, dependencies:** none.
- **Validation:** `./scripts/test-md.sh` from the repository root, and `openspec validate issue-4-add-docs-troubleshooting-md-and-update-e --strict`.

## Assumptions

- The issue has no body text; the title is the full request. The deliverables are the new troubleshooting document and the error-recovery update in the agent specification, plus the README table row required to keep the existing documentation-set invariant true.
- "Update error recovery in `docs/agents-spec.md`" means adding a dedicated "Error Recovery" H2 section and connecting the existing "Blocked means stop" guardrail to it. It does not mean rewriting the role descriptions or moving responsibility between roles.
- `docs/troubleshooting.md` is organized by pipeline stage because the stage that failed determines which role owns the fix. Planning failures return to planning, implementation failures either return to planning (when the specification is wrong) or are corrected in place, integration failures return to integration, review failures return to implementation, and validation failures return to the role responsible for the failing check.
- Recovery advice is procedural and descriptive: identify the failing stage, determine which role owns the fix, return the work to that role, re-run the gates, and record the outcome on the issue. No tooling enforces agreement with the guide.
- The common failures named in the guide are drawn from the repository as it exists: a vague or contradictory issue, a task that cannot be executed as written, a failing documentation test, a failing strict OpenSpec validation, review changes requested, and a blocked role that needs input. The guide describes the symptom and the recovery route for each.
- The troubleshooting guide states the documented project test command exactly as `./scripts/test-md.sh` and the strict validation as `openspec validate <change-name> --strict`, because those are the gates the rest of the documentation already names. It does not reproduce pipeline command wrappers.
- `docs/architecture.md` is not modified because the issue names only `docs/agents-spec.md` for the error-recovery update. The troubleshooting guide links to the architecture document so the set stays navigable in that direction.
- The new and modified files avoid model or provider identifiers, absolute filesystem paths, the GitHub Project number, board status names, credentials, and environment-specific command wrappers, matching the constraint already established for the documentation set.
- Recovery mechanics that belong to Git itself, such as deleting a stale worktree, recreating a branch, or resolving a merge conflict, stay with `docs/git-workflow.md` and tooling. The troubleshooting guide points to them rather than duplicating them.
- Plan status is reported from `tasks.md` alone: the plan block on the issue reproduces the checkbox lines of `tasks.md` verbatim, in order, with their checked state, so the issue never carries a paraphrased or stale task list.

## Open questions

- Should `docs/architecture.md` also link to `docs/troubleshooting.md`, or is the agent specification plus the README table sufficient as the entry point? This plan leaves the architecture document unchanged to match the issue's explicit file scope.
- Should the troubleshooting guide be normative enough for tooling to enforce, or remain descriptive documentation? This plan assumes descriptive; no validation checks agreement between the guide and the pipeline.
- Should the guide include exact Git recovery commands, or stay conceptual? This plan includes the two documented validation commands and otherwise names steps and artifacts, so the guide does not conflict with the pipeline wrapper.
- Should error recovery be a new H2 section in `docs/agents-spec.md` or an expansion of the existing "Boundaries and Guardrails" section? This plan adds a new H2 and keeps the guardrail list as a summary that points to it.
- Are recovery procedures for hotfixes, release tagging, or history rewriting in scope? This plan treats them as out of scope; the guide covers the issue-to-merge path only.
- These questions do not change the proposed file set or acceptance criteria; they can be answered during review without reshaping the tasks.

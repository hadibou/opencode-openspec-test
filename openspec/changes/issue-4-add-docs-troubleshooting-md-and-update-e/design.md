# Design

## Context

See `proposal.md` - Why. The repository is documentation-only. `openspec/config.yaml` defines the deliverables as Markdown in `docs/`, and `docs/README.md`, `docs/architecture.md`, `docs/agents-spec.md`, and `docs/git-workflow.md` already exist on the default branch. `scripts/test-md.sh` checks that `docs/` exists, that every `docs/*.md` is non-empty and has a top-level `#` header, and optionally lints shell scripts. The existing `project-documentation` specification fixes the README documentation-set listing, the agent specification structure, the Git workflow document, and the Markdown quality rules, so this change extends that capability rather than introducing a new one.

The reusable facts for the new document come from the repository state and the existing documentation: the pipeline has five stages (planning, implementation, integration, review, validation), each role already has an authority boundary and a stop-and-report rule, and the two validation gates are `./scripts/test-md.sh` and `openspec validate <change-name> --strict`. The repository documents roles, structure, and Git mechanics, but it does not document what a reader does when one of those steps fails.

## Goals / Non-Goals

**Goals:**

- Give the documentation set one place that maps an observable symptom to the stage that owns the fix and the path back to that role.
- Add an error-recovery section to `docs/agents-spec.md` that describes the handoff from a blocked role to the role that resumes the work.
- Keep the new document reachable from `docs/agents-spec.md` and listed in the README documentation-set table.
- Preserve the existing structure of the agent specification, the README, and the other documents.
- Keep the guidance stable across environments by naming stages, roles, artifacts, and the two documented gate commands rather than pipeline wrappers.

**Non-Goals:**

- Rewriting the role descriptions or moving authority between roles.
- Documenting tool permissions, model selection, or provider configuration.
- Copying Git recovery commands such as worktree deletion, branch recreation, or force-push procedures from the tooling into prose.
- Adding release, hotfix, or history-rewrite recovery.
- Changing `scripts/test-md.sh`, `.opencode/`, or `openspec/config.yaml`.
- Modifying `docs/architecture.md` or `docs/git-workflow.md`.

## Decisions

1. **A separate troubleshooting document instead of more prose in `agents-spec.md`.** The issue names `docs/troubleshooting.md`, and symptom-level recovery is a different concern from role definitions. Alternative: append a long recovery subsection to the agent specification. Rejected because it would mix a role contract with an operational playbook and enlarge an already-approved requirement.

2. **Organize the guide by pipeline stage, not by tool or alphabetical symptom.** Each stage maps to one owning role, so a stage section can name the symptoms, the role that owns the fix, and the handoff that follows. Alternative: a flat symptom index or one section per command. Rejected because a command-oriented guide duplicates tooling and does not answer who resumes the work.

3. **A new H2 "Error Recovery" section in `docs/agents-spec.md`.** The existing "Boundaries and Guardrails" section is a short list of constraints; recovery is a procedure with handoffs. A dedicated H2 keeps the constraints readable and gives the troubleshooting guide a stable target. Alternative: expand the "Blocked means stop" bullet. Rejected because a multi-step recovery path does not belong inside one guardrail bullet.

4. **Place "Error Recovery" between "Handoffs and Artifacts" and "Boundaries and Guardrails".** Recovery consumes the handoff artifacts and precedes the guardrails that constrain it, so the order follows the reader's questions: who hands off, what happens on failure, what is never allowed.

5. **The guardrail points to the recovery section instead of repeating it.** The "Blocked means stop" bullet keeps its constraint and gains a pointer to the error-recovery section and `troubleshooting.md`, so the two cannot drift into conflicting advice. Alternative: duplicate the recovery steps in both places. Rejected because duplicated procedures diverge.

6. **README gets one table row, nothing else.** The existing requirement says every `docs/*.md` file is listed in the documentation-set table, so adding the file without the row would break an already-approved requirement. Alternative: also add a workflow sentence linking to the guide. Rejected because the table row is the minimum change that keeps the invariant true and the agent specification already provides the contextual link.

7. **`docs/architecture.md` is not modified.** The issue names only `docs/agents-spec.md` for the error-recovery update. The troubleshooting guide links to the architecture document, so the set stays navigable without widening the requested deliverable. This is recorded as an open question in case review wants the reverse link added.

8. **Conceptual guidance plus the two documented validation commands.** The guide includes `./scripts/test-md.sh` and `openspec validate <change-name> --strict` because those gates are already named across the documentation set, and it avoids pipeline command wrappers. Alternative: a full command cookbook. Rejected because it would duplicate environment-specific tooling and stale quickly.

9. **Recovery is described as a routing decision, not a repair recipe.** The guide tells a reader which stage failed, which role owns the correction, and where the work is handed next. The actual repair stays with that role and its existing authority boundary. Alternative: prescribe edits for each failure. Rejected because the guide would then compete with the role contract and the implementation tasks.

## Risks / Trade-offs

- **Overlap with `agents-spec.md` and `git-workflow.md`** -> Ownership is explicit: the agent specification keeps roles, authority boundaries, and the recovery handoff; the Git workflow document keeps branch, commit, pull request, and cleanup mechanics; the troubleshooting guide keeps symptom-to-recovery routing and links to both.
- **The guide drifts from the pipeline** -> It names stages, roles, artifacts, and the two already-documented gate commands, and it avoids command wrappers and status names.
- **Adding a file breaks the README documentation-set invariant** -> The tasks include the README row and a check that every `docs/*.md` file is listed exactly once.
- **The new H2 changes the agent specification's structure** -> The delta updates the structure requirement to include the error-recovery section, and the tasks verify that every existing H2 and role subsection is unchanged.
- **A reader mistakes the guide for an enforced policy** -> The proposal records this as an open question; no tooling validates agreement with the guide.
- **The guide becomes a catch-all** -> The section set is fixed by the spec delta, and content that belongs to roles, structure, or Git mechanics is linked rather than restated.
- **Empty issue body leaves scope ambiguous** -> The file set and acceptance criteria come from the issue title; the proposal records assumptions and open questions so review can correct them before implementation.

## Migration Plan

Not applicable. The change adds one Markdown file and makes additive edits to two others. Rollback deletes `docs/troubleshooting.md` and reverts the agent-specification and table-row edits; no runtime, data, or deployment impact.

## Open Questions

See `proposal.md` - Open questions. They concern whether the architecture document should also link to the guide, whether the guide is normative, whether exact commands belong in it, and whether error recovery is a new section or an expansion of the guardrails. None of them changes the file set, the specification, or the task breakdown.

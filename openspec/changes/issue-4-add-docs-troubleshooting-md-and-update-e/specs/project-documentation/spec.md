# Spec Delta

## MODIFIED Requirements

### Requirement: README documents purpose and test setup

The repository SHALL provide `docs/README.md` as the primary entry point. It SHALL describe the project purpose, prerequisites, repository layout, and the exact documentation test command. It SHALL list every file in the documentation set with a repository-relative link, and SHALL link to `docs/agents-spec.md`, `docs/git-workflow.md`, and `docs/troubleshooting.md`.

#### Scenario: README structure

- **WHEN** a reader opens `docs/README.md`
- **THEN** the file starts with exactly one H1 title and contains H2 sections for overview, prerequisites, repository layout, running the tests, the documentation set, and the OpenSpec workflow

#### Scenario: Exact test command is documented

- **WHEN** a reader looks for how to validate the documentation
- **THEN** `docs/README.md` shows the test command exactly as `./scripts/test-md.sh` and states that it is run from the repository root
- **AND** the Windows/Git Bash wrapper from `.opencode/pipeline.json` does not appear in the documented command

#### Scenario: README links to the architecture document

- **WHEN** a reader follows the architecture link in `docs/README.md`
- **THEN** the link resolves to `docs/architecture.md` using a repository-relative path

#### Scenario: README navigation covers the documentation set

- **WHEN** a reader opens the documentation set section in `docs/README.md`
- **THEN** every Markdown file in `docs/` is listed with a repository-relative link
- **AND** following the `agents-spec.md` entry resolves to `docs/agents-spec.md`
- **AND** following the `git-workflow.md` entry resolves to `docs/git-workflow.md`
- **AND** following the `troubleshooting.md` entry resolves to `docs/troubleshooting.md`

#### Scenario: README workflow links to the agent specification

- **WHEN** a reader reads the OpenSpec workflow section in `docs/README.md`
- **THEN** it links to `docs/agents-spec.md` using a repository-relative path for the roles that execute the workflow

### Requirement: Agent specification documents each pipeline role

`docs/agents-spec.md` SHALL document every role in the issue-to-merge pipeline: planning, implementation, integration, review, and validation. For each role, it SHALL state the inputs consumed, the outputs produced, and where the role's authority ends.

#### Scenario: Agent specification structure

- **WHEN** a reader opens `docs/agents-spec.md`
- **THEN** the file starts with exactly one H1 title and contains H2 sections for purpose, agent roles, handoffs and artifacts, error recovery, and boundaries and guardrails

#### Scenario: Roles cover the whole pipeline

- **WHEN** a reader looks for which roles take part in a change
- **THEN** the document describes planning, implementation, integration, review, and validation as separate roles

#### Scenario: Every role states inputs and outputs

- **WHEN** a reader checks any role subsection in the agent specification
- **THEN** it names what that role consumes, what it produces, and the point at which it stops or hands off to another role

### Requirement: Documentation uses valid Markdown structure and links

All documentation files created or modified by this change SHALL use valid Markdown: exactly one H1 per file, heading levels that do not skip a level, fenced code blocks annotated with a language, and repository-relative links that resolve to existing paths.

#### Scenario: Heading hierarchy is valid

- **WHEN** any documentation file created or modified by this change is checked
- **THEN** it has exactly one H1 and every heading level increases by at most one from the previous heading

#### Scenario: Code blocks declare a language

- **WHEN** any documentation file created or modified by this change contains a fenced code block
- **THEN** the opening fence is followed by a language identifier such as `bash`, `text`, or `markdown`

#### Scenario: Relative links resolve

- **WHEN** a relative link in any documentation file created or modified by this change is resolved from that file's directory
- **THEN** the target file exists in the repository

#### Scenario: Documentation cross-references stay connected

- **WHEN** the documentation set is checked after this change
- **THEN** `docs/README.md` lists `docs/troubleshooting.md`, `docs/agents-spec.md` links to `docs/troubleshooting.md`, and `docs/troubleshooting.md` links back to `docs/README.md`, `docs/architecture.md`, `docs/agents-spec.md`, and `docs/git-workflow.md` using repository-relative paths
- **AND** the cross-references already established for `docs/git-workflow.md` remain intact

#### Scenario: Repository test command succeeds

- **WHEN** `./scripts/test-md.sh` is run from the repository root after this change
- **THEN** it exits with status 0 after confirming that `docs/` exists and that every `docs/*.md` file is non-empty and contains a top-level `#` header, and that `shellcheck` passes on `scripts/*.sh` when it is installed

## ADDED Requirements

### Requirement: Agent specification defines error recovery

`docs/agents-spec.md` SHALL state what a role does when it cannot complete its work as specified and which role receives the work next. It SHALL link to `docs/troubleshooting.md` for symptom-level recovery guidance.

#### Scenario: Blocked role stops and reports

- **WHEN** a reader checks what a role does when its work cannot be completed as specified
- **THEN** the document states that the role stops and reports the problem instead of guessing, silently widening scope, or editing the specification to match the implementation

#### Scenario: Recovery names the role that owns the fix

- **WHEN** a reader follows the error recovery section of `docs/agents-spec.md`
- **THEN** each failure path names the role that owns the correction and the role that receives the work next

#### Scenario: Error recovery links to the troubleshooting guide

- **WHEN** a reader follows the troubleshooting link in the error recovery section
- **THEN** the link resolves to `docs/troubleshooting.md` using a repository-relative path

#### Scenario: Guardrail and recovery section agree

- **WHEN** a reader compares the "Blocked means stop" guardrail with the error recovery section
- **THEN** the guardrail points to the recovery section and the troubleshooting guide without contradicting them

### Requirement: Troubleshooting guide is organized by pipeline stage

`docs/troubleshooting.md` SHALL provide one entry point for recovering a stalled change. It SHALL organize guidance by the pipeline stage where work stalled and SHALL use exactly one H1 followed by H2 sections.

#### Scenario: Troubleshooting structure

- **WHEN** a reader opens `docs/troubleshooting.md`
- **THEN** the file starts with exactly one H1 title and contains H2 sections for purpose, how to use the guide, planning, implementation, integration, review, validation, failed gates, and blocked or escalated work

#### Scenario: Every pipeline stage is covered

- **WHEN** a reader looks for guidance on a stage that failed
- **THEN** the guide has a dedicated section for planning, implementation, integration, review, and validation

### Requirement: Planning and implementation failures have recovery paths

For planning and implementation failures, `docs/troubleshooting.md` SHALL name observable symptoms and the recovery path that returns the work to the role that owns the fix.

#### Scenario: Planning failure returns to planning

- **WHEN** a reader checks what to do when an issue is too vague, missing information, or contradictory
- **THEN** the guide states that planning records the open question or asks on the issue and that implementation does not start until the plan is unambiguous

#### Scenario: Implementation failure stops or returns to planning

- **WHEN** a reader checks what to do when a task cannot be executed as written
- **THEN** the guide states that implementation stops and reports the problem
- **AND** it states that a defect in a documentation file is corrected and re-tested, while a gap or contradiction in the plan returns the work to planning

### Requirement: Integration, review, and validation failures have recovery paths

For integration, review, and validation failures, `docs/troubleshooting.md` SHALL name observable symptoms and the recovery path that returns the work to the role that owns the fix.

#### Scenario: Integration failure returns to integration

- **WHEN** a reader checks what to do when a commit, branch, worktree, or pull request step fails
- **THEN** the guide states that integration corrects the Git state and re-establishes the pull request without changing the documentation content or reinterpreting the plan

#### Scenario: Review failure returns to implementation

- **WHEN** a reader checks what to do when review requests changes or rejects the work
- **THEN** the guide states that implementation addresses the review comments and that the work is reviewed again before it proceeds

#### Scenario: Validation failure returns to the responsible role

- **WHEN** a reader checks what to do when a validation check fails
- **THEN** the guide states that the failing command is reported, the role responsible for the failing area corrects it, and the gates are run again rather than waived

### Requirement: Troubleshooting guide defines failed gates and blocked work

`docs/troubleshooting.md` SHALL state which validation gates must pass after a fix and what a role does when it cannot proceed at all.

#### Scenario: Gates are rerun after a fix

- **WHEN** a reader checks how a failed validation is cleared
- **THEN** the guide names `./scripts/test-md.sh` and `openspec validate <change-name> --strict` as the gates that must pass from the repository root before the work continues

#### Scenario: Blocked work is reported on the issue

- **WHEN** a reader checks what to do when no role can unblock the work
- **THEN** the guide states that the blocking role stops, reports the blocker on the issue, and does not guess or silently widen scope

### Requirement: Troubleshooting guide connects to the documentation set

`docs/troubleshooting.md` SHALL link to the other documentation files so a reader can move from a symptom to the relevant structure, role, or Git guidance. Every link SHALL use a repository-relative path.

#### Scenario: Troubleshooting links resolve

- **WHEN** a reader follows a link in `docs/troubleshooting.md`
- **THEN** it resolves to `docs/README.md`, `docs/architecture.md`, `docs/agents-spec.md`, or `docs/git-workflow.md` using a repository-relative path

#### Scenario: Troubleshooting does not duplicate other documents

- **WHEN** a reader compares `docs/troubleshooting.md` with the rest of the documentation set
- **THEN** roles and handoffs remain in `docs/agents-spec.md`, components and test architecture remain in `docs/architecture.md`, and branch, commit, pull request, and cleanup mechanics remain in `docs/git-workflow.md`

### Requirement: Troubleshooting guide excludes environment-specific configuration

`docs/troubleshooting.md` SHALL describe recovery without model or provider identifiers, absolute filesystem paths, the GitHub Project number, board status names, credentials, or environment-specific command wrappers.

#### Scenario: No environment-specific values are documented

- **WHEN** `docs/troubleshooting.md` is checked for environment-specific values
- **THEN** it contains no model or provider identifier, no absolute path such as a `C:` drive path, no project number, no board status name, and no credential

#### Scenario: Recovery guidance avoids pipeline wrappers

- **WHEN** `docs/troubleshooting.md` shows how to run a validation gate
- **THEN** it uses the documented project command from the repository root and does not reproduce an environment-specific wrapper

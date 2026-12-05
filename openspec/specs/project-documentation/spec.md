# project-documentation Specification

## Purpose

Provide a human-readable entry point and architecture description for this documentation-only test project, including how the Markdown test setup works.

## Requirements

### Requirement: README documents purpose and test setup

The repository SHALL provide `docs/README.md` as the primary entry point. It SHALL describe the project purpose, prerequisites, repository layout, and the exact documentation test command. It SHALL list every file in the documentation set with a repository-relative link, and SHALL link to `docs/agents-spec.md` and `docs/git-workflow.md`.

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

#### Scenario: README workflow links to the agent specification

- **WHEN** a reader reads the OpenSpec workflow section in `docs/README.md`
- **THEN** it links to `docs/agents-spec.md` using a repository-relative path for the roles that execute the workflow

### Requirement: Architecture document describes components and test flow

The repository SHALL provide `docs/architecture.md` describing the documentation-only system. It SHALL explain the roles of `docs/`, `openspec/`, `.opencode/`, and `scripts/`, how Markdown validation runs, and how a GitHub issue becomes an OpenSpec change. It SHALL link to `docs/README.md` and `docs/git-workflow.md`.

#### Scenario: Architecture structure

- **WHEN** a reader opens `docs/architecture.md`
- **THEN** the file starts with exactly one H1 title and uses H2 sections for purpose, components, test architecture, and change workflow

#### Scenario: Documentation-only constraint is stated

- **WHEN** a reader checks what the project produces
- **THEN** `docs/architecture.md` states that the only deliverables are Markdown files in `docs/` and that the OpenSpec and `.opencode` folders are tooling rather than deliverables

#### Scenario: Test architecture is described precisely

- **WHEN** a reader checks how documentation is validated
- **THEN** `docs/architecture.md` states that `./scripts/test-md.sh` is run from the repository root and performs these checks:
  - `docs/` exists
  - every `docs/*.md` is non-empty
  - every `docs/*.md` contains a top-level `#` header
  - `shellcheck` runs on `scripts/*.sh` when it is installed

#### Scenario: Test script scope is stated

- **WHEN** a reader checks whether this change adds test tooling
- **THEN** `docs/architecture.md` states that `scripts/test-md.sh` already exists on the default branch and is out of scope for this change

#### Scenario: Architecture links back to the README

- **WHEN** a reader follows the README link in `docs/architecture.md`
- **THEN** the link resolves to `docs/README.md` using a repository-relative path

#### Scenario: Architecture links to the Git workflow

- **WHEN** a reader follows a Git workflow link in `docs/architecture.md`
- **THEN** the link resolves to `docs/git-workflow.md` using a repository-relative path
- **AND** at least one such link appears in the introduction and at least one appears in the change workflow section

### Requirement: Issue and board tracking is described generically

`docs/architecture.md` SHALL describe the issue-to-change workflow and project-board tracking without naming the GitHub Project number or specific status values.

#### Scenario: No board identifiers are documented

- **WHEN** either documentation file is checked for project-board references
- **THEN** it does not name the project number from `.opencode/pipeline.json` or any board status value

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
- **THEN** `docs/README.md` lists `docs/git-workflow.md`, `docs/architecture.md` links to `docs/git-workflow.md`, and `docs/git-workflow.md` links back to `docs/README.md`, `docs/architecture.md`, and `docs/agents-spec.md` using repository-relative paths

#### Scenario: Repository test command succeeds

- **WHEN** `./scripts/test-md.sh` is run from the repository root after this change
- **THEN** it exits with status 0 after confirming that `docs/` exists and that every `docs/*.md` file is non-empty and contains a top-level `#` header, and that `shellcheck` passes on `scripts/*.sh` when it is installed

### Requirement: Agent specification documents each pipeline role

`docs/agents-spec.md` SHALL document every role in the issue-to-merge pipeline: planning, implementation, integration, review, and validation. For each role, it SHALL state the inputs consumed, the outputs produced, and where the role's authority ends.

#### Scenario: Agent specification structure

- **WHEN** a reader opens `docs/agents-spec.md`
- **THEN** the file starts with exactly one H1 title and contains H2 sections for purpose, agent roles, handoffs and artifacts, and boundaries and guardrails

#### Scenario: Roles cover the whole pipeline

- **WHEN** a reader looks for which roles take part in a change
- **THEN** the document describes planning, implementation, integration, review, and validation as separate roles

#### Scenario: Every role states inputs and outputs

- **WHEN** a reader checks any role subsection in the agent specification
- **THEN** it names what that role consumes, what it produces, and the point at which it stops or hands off to another role

### Requirement: Agent handoffs are defined by persistent artifacts

`docs/agents-spec.md` SHALL define every handoff between roles in terms of artifacts that persist outside a conversation: the GitHub issue, the OpenSpec change directory, the issue-specific branch and Git worktree, commits and pull requests, review output, and validation output. It SHALL state that implementation runs in an isolated worktree rather than the primary checkout.

#### Scenario: Handoffs name their artifacts

- **WHEN** a reader follows the handoffs section of the agent specification
- **THEN** each transition between roles names the artifact that carries the work forward

#### Scenario: Worktree isolation is stated

- **WHEN** a reader checks how implementation work is isolated
- **THEN** the document states that each issue is implemented on an issue-specific branch in its own Git worktree, not in the primary checkout

#### Scenario: Review and validation gates are described

- **WHEN** a reader checks how work reaches the default branch
- **THEN** the document states that a change is reviewed against its OpenSpec change and that validation runs the project test command and strict OpenSpec validation before merge

### Requirement: Agent specification excludes environment-specific configuration

`docs/agents-spec.md` SHALL describe roles and handoffs without model or provider identifiers, absolute filesystem paths, the GitHub Project number, board status names, or credentials. All links in the file SHALL be repository-relative.

#### Scenario: No environment-specific values are documented

- **WHEN** `docs/agents-spec.md` is checked for environment-specific values
- **THEN** it contains no model or provider identifier, no absolute path such as a `C:` drive path, no project number, no board status name, and no credential

#### Scenario: Links are repository-relative

- **WHEN** a link in `docs/agents-spec.md` is resolved
- **THEN** it is a repository-relative path and its target exists in the repository

### Requirement: Git workflow document describes branches and worktrees

`docs/git-workflow.md` SHALL describe where work happens. It SHALL state that `main` is the default branch, that each issue is implemented on its own branch in an isolated Git worktree created from `main`, and that implementation never runs in the primary checkout.

#### Scenario: Git workflow structure

- **WHEN** a reader opens `docs/git-workflow.md`
- **THEN** the file starts with exactly one H1 title and contains H2 sections for purpose, branches and worktrees, commits, pull requests, review and merge, and cleanup

#### Scenario: Branch and worktree isolation is stated

- **WHEN** a reader checks where implementation happens
- **THEN** the document states that an issue is implemented on an issue-specific branch in its own worktree created from `main`
- **AND** it states that the primary checkout is not used for implementation

### Requirement: Git workflow document defines commits and pull requests

`docs/git-workflow.md` SHALL describe how work is recorded and proposed. It SHALL state that commits are made on the issue branch and are traceable to the issue and its OpenSpec change, and that one pull request per issue carries the change for review.

#### Scenario: Commit expectations are stated

- **WHEN** a reader checks how work is committed
- **THEN** the document states that commits are made on the issue-specific branch, stay focused on the change, and reference the issue or OpenSpec change so the history is traceable

#### Scenario: Pull request is the review surface

- **WHEN** a reader checks how completed work reaches review
- **THEN** the document states that one pull request per issue links the issue and the OpenSpec change and is the surface on which review happens

### Requirement: Git workflow document defines review, merge, and cleanup

`docs/git-workflow.md` SHALL describe the gates and the end of the workflow. It SHALL state that review against the approved OpenSpec change and validation with `./scripts/test-md.sh` and strict OpenSpec validation pass before merge, and that merge is followed by archiving the change and removing the branch and worktree.

#### Scenario: Merge gates are stated

- **WHEN** a reader checks what must happen before work is merged
- **THEN** the document states that the pull request is reviewed against the approved OpenSpec change and that `./scripts/test-md.sh` and `openspec validate --strict` pass before merge

#### Scenario: Post-merge cleanup is stated

- **WHEN** a reader checks what happens after merge
- **THEN** the document states that the OpenSpec change is archived and the issue branch and its worktree are removed

### Requirement: Git workflow document excludes environment-specific configuration

`docs/git-workflow.md` SHALL describe the workflow without model or provider identifiers, absolute filesystem paths, the GitHub Project number, board status names, credentials, or environment-specific command wrappers. All links in the file SHALL be repository-relative.

#### Scenario: No environment-specific values are documented

- **WHEN** `docs/git-workflow.md` is checked for environment-specific values
- **THEN** it contains no model or provider identifier, no absolute path such as a `C:` drive path, no project number, no board status name, and no credential

#### Scenario: Links are repository-relative

- **WHEN** a link in `docs/git-workflow.md` is resolved
- **THEN** it is a repository-relative path and its target exists in the repository

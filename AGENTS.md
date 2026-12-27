# Lexora Source Code Guidelines

## Purpose and Scope

This is the source code repository for Lexora, a web application for learning and reviewing English vocabulary. It is the home for application code, data pipelines, and deployment configuration as those components are implemented.

In the full workspace, the outer `Lexora/` directory contains the proposal and research. Consult its applicable instructions and project decisions when available, especially before changing scope or architecture. Use repository files to verify what has been implemented. Treat planned features and technologies as proposals until approved.

## Communication

- Respond to the user in Vietnamese, including progress updates, questions, and test instructions. Keep technical terms in English where useful, and explain unfamiliar terms in plain language.
- Write repository documentation, identifiers, and code comments in English.
- Before the commands for each phase, briefly explain what the phase accomplishes for Lexora and why it is needed at that point.
- For substantial tasks, share a short plan and report meaningful progress, failed checks, and blockers as they arise. Distinguish verified results from assumptions and pending checks.
- Ask focused questions when a decision materially affects the outcome. Continue work that can proceed independently.

## Development Workflow

1. Read applicable instructions and requirements. Inspect the current branch, working tree, and relevant code before editing.
2. For substantial tickets, identify the acceptance criteria, affected components, and verification steps. Confirm changes to approved architecture, business rules, or data contracts when the ticket leaves those decisions open.
3. Keep changes focused and preserve unrelated user edits. Follow existing build, run, and test instructions for the target operating system and shell.
4. Verify the change through its normal entry point and update the affected documentation. Record setup steps as complete in `setup.md` after they have been verified. Document the working directory, prerequisites, commands, and expected results where relevant.

## Code Style

- Follow the language versions, formatter settings, naming, and error-handling conventions already established in the component.
- Use descriptive names, focused functions, and straightforward control flow. Write comments that explain non-obvious intent or constraints.
- Reuse existing logic and dependencies where they fit. Preserve behavior and compatibility that callers rely on unless the ticket requires a change.
- Validate external input at the appropriate boundary. Handle relevant empty inputs, duplicates, and failure paths explicitly.

## Data and Environments

- Use disposable data for development and isolated fixtures for automated tests. Verify the target database or storage before writes or migrations. Apply test mutations only to development or test data.
- Keep secrets in ignored local configuration or an approved secret store. Use sanitized placeholders in tracked examples.
- For pipeline changes, verify relevant schemas, keys, row counts, nulls, duplicates, and transformation rules. Design jobs that may be retried so reruns produce consistent results.
- Use versioned schema migrations where applicable. Preserve existing data and obtain specific authorization before destructive changes to persistent resources.

## Verification and Handoff

- Run the relevant existing checks, such as unit tests, integration tests, lint, build, or smoke tests. Report the commands actually run, their results, and any outstanding checks. Keep failing validations visible.
- For implementation tickets, provide a numbered manual test guide in Vietnamese. Include the environment, starting directory or URL, sample data, actions, expected results, and cleanup when state changes. Cover the main workflow and relevant error, boundary, or regression cases.
- Report the assistant's checks separately from the user's manual acceptance results. At handoff, summarize the change, affected files, and any pending decisions or verification.

## Git and Pull Requests

- Keep commits focused on the ticket. Format commit subjects in English as `TECHR-[Number]: Commit Summary`, for example `TECHR-24: Update repository guidelines`.
- Commit, push, publish, open pull requests, merge, or deploy only when requested. Obtain specific authorization before destructive Git operations.
- When preparing a pull request, summarize the scope, changes, verification results, and pending checks. Follow the repository's approved branch and release policy.

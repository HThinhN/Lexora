# Lexora Source Code Guidelines

## Purpose and Scope

This repository is the source code repository for Lexora, a web application for learning and reviewing English vocabulary. It contains the application code, data workflows, and deployment configuration as those components are implemented.

In the full workspace, the outer `Lexora/` directory contains the proposal and research. Consult the parent `AGENTS.md` and relevant project decisions when available, especially before changing scope or architecture. Use the files in this repository to verify what has been implemented.

## Communication

- Always respond to the user in Vietnamese, including explanations, questions, progress updates, and completion reports.
- Keep technical terms in English when useful for clarity and accuracy.
- Write project documentation in English, including Markdown headings, prose, and table labels.
- For each phase in a plan or step-by-step guide, briefly explain what it accomplishes for Lexora and why it is needed at that point. Put this context before the commands, using one or two sentences or short comments in command-focused replies.

## Code Style

- Follow the existing conventions and formatter configuration for the language and component you are editing.
- Use descriptive names and straightforward control flow. Prefer readable code and small, focused changes. Add comments where they explain a constraint or decision that the code alone does not convey.
- Reuse existing logic where it fits. Preserve the behavior that callers rely on unless the requested change requires a different outcome.
- Write identifiers and code comments in English. Keep secrets out of source code, configuration examples, and documentation. Use placeholders in examples.

## Working in This Repository

- Inspect the relevant files before editing. Use documented build, run, and test commands when available. When giving commands, identify the working directory, target environment, and expected result.
- Verify changes through the relevant entry point when possible. Report the checks you ran, their results, and any remaining verification.
- Keep changes within scope and preserve existing user edits. Commit, push, or publish only when requested.
- Format every commit subject as `TECHR-[Number]: Commit Summary`. Replace `[Number]` with the Jira issue number, for example `TECHR-4: Add repository guidelines`.

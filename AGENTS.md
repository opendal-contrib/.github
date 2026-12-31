# AGENTS.md

Guidance for AI coding agents working in repositories in the [opendal-contrib](https://github.com/opendal-contrib) organization.

GitHub does not inherit `AGENTS.md` from an organization's `.github` repository. A repository that needs these instructions should include its own `AGENTS.md`, adapted as needed. Nested `AGENTS.md` files and repository-specific instructions take precedence.

## Project context

Repositories in opendal-contrib are community-maintained extensions, integrations, and ecosystem projects for Apache OpenDAL. They are developed and released independently of the Apache Software Foundation (ASF). The ASF and the Apache OpenDAL project have no maintenance, support, endorsement, or security responsibility for them. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

Preserve each repository's license, NOTICE, third-party attribution, and community-maintained wording. Do not describe a repository as an official ASF or PMC project, and do not add Apache logos or imply ASF endorsement. The repository's README, build files, and CI configuration are authoritative for how to build, test, and release it.

## Working agreements

- Read the repository README, existing implementation, tests, issue templates, and CI workflows before changing code.
- Keep changes focused and minimal. Update callers, tests, and documentation together, and remove code made obsolete by the change rather than leaving compatibility shims unless the task requires them.
- Preserve public APIs and behavior unless the task explicitly changes them. Call out breaking changes and migration steps in the pull request.
- Follow the repository's existing error handling, formatting, linting, and naming conventions rather than introducing a new style.
- Preserve contributor attribution and do not rewrite unrelated history.
- Never commit credentials, tokens, private service details, local absolute paths, or other secrets. Do not put private links or internal references in public commits, issues, pull requests, or comments.

## Validation

- Add or update tests for bug fixes and behavior changes, and keep existing tests meaningful.
- Use the commands documented by the repository (README, Makefile, justfile, Cargo, Maven, Gradle, or CI workflows) to run formatting, linting, build, and tests. Do not invent commands or assume another repository's workflow applies.
- Run the narrowest relevant checks first, then the repository's full required checks. For integration or live-service tests, use the repository's documented setup; if the required service or credentials are unavailable, say which checks you could not run and what was verified instead.
- Do not claim a test, build, or command passed unless it was actually run and its output inspected.

## Issues and pull requests

- Use the repository's issue templates for bug reports, feature requests, and maintainer adoption proposals.
- When opening a pull request, follow the repository's PR template and describe the problem, the resulting behavior, and the verification performed. Leave out process narration and unrelated changes.
- Do not grant yourself permissions, change repository settings, publish releases, or claim a maintainer role. Maintainer adoption requires explicit agreement from the current maintainers.
- Follow the [Code of Conduct](https://github.com/opendal-contrib/.github/blob/main/CODE_OF_CONDUCT.md).

## Security

- Do not disclose potential security vulnerabilities in public issues, pull requests, discussions, or comments.
- Do not send security reports to Apache Software Foundation channels; these repositories are not covered by ASF security support.
- Use only a private reporting channel published by the affected repository. If no such channel is available, stop and report the gap to the user or maintainer rather than posting vulnerability details publicly.

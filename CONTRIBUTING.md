# Contributing to opendal-contrib

Thank you for helping improve repositories in the [opendal-contrib](https://github.com/opendal-contrib) organization. These default guidelines apply to repositories that do not provide their own `CONTRIBUTING.md`. Repository-specific documentation, build files, and CI workflows take precedence.

Repositories in opendal-contrib are community-maintained extensions, integrations, and ecosystem projects for Apache OpenDAL. They are developed and released independently of the Apache Software Foundation (ASF), and the ASF and the Apache OpenDAL project have no maintenance, support, endorsement, or security responsibility for them. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

## Start with real use

The most useful contributions come from using a repository in a real workload and reporting what happened:

- What you were trying to do, including the environment and versions involved.
- Where the behavior broke, surprised you, or created friction.
- Concrete reproduction steps, logs with secrets removed, or measurements from the workload.

Use the issue templates for bug reports, feature requests, and maintainer adoption proposals. For open-ended ideas, start a discussion if the repository has Discussions enabled; otherwise open an issue with enough context to act on.

## Development workflow

1. Read the repository README, contributing notes, license, and CI workflows.
2. For a substantial bug fix or feature, open or find an issue first so scope can be agreed before a large patch.
3. Create a focused branch from the repository's default branch and keep each pull request to one coherent change.
4. Update tests and documentation with the code. If the change affects public behavior, describe the new behavior and any migration or breaking-change impact.
5. Run the repository's documented formatting, linting, build, and test commands before opening a pull request.

## Tests and verification

- Bug fixes should include a regression test when practical. New behavior should have tests covering its contract and edge cases.
- Run the repository's documented checks, not only a subset that hides failures. If a check requires a live service, credentials, or another environment you do not have, state exactly which checks you ran and which you could not run.
- Do not weaken or delete existing tests to make a change pass. Update tests when a contract intentionally changes and explain why.
- Keep CI workflows and test setup working; changes to build or test infrastructure should preserve coverage.

## Pull requests

- Follow the repository's pull request template. Describe the problem and the resulting behavior, and include verification results a reviewer can use.
- Keep commits and pull requests focused. Remove unrelated refactors, formatting churn, and dead code.
- Use clear commit messages. Follow any commit signing or sign-off requirements documented by the repository.
- Be responsive to review feedback and keep discussions technical and respectful.

## AI-assisted contributions

AI-assisted contributions are welcome when the author understands and verifies the change. The author is responsible for correctness, tests, licensing, and the accuracy of the pull request description. If you use a coding agent, provide it with the repository's instructions (including `AGENTS.md` if present) and review its output before submitting.

## Maintainer adoption

Repositories in opendal-contrib are community-maintained, and additional maintainers are welcome. There is no fixed checklist or guaranteed timeline; maintainers look for sustained, trustworthy participation and real use of the project.

To propose taking on maintenance responsibility for a repository, open a maintainer adoption issue using the maintainer template. Include:

- the repository and parts of the codebase you want to maintain;
- your experience using and contributing to the project;
- the maintenance work you can take on, such as triage, reviews, tests and CI, documentation, or release work within the repository's process;
- your expected cadence and any access or context you need.

Opening an issue does not grant write access or ownership. Current maintainers and organization administrators review proposals and confirm any role or access change explicitly. Maintainers are expected to follow this guide and the Code of Conduct, keep issues and pull requests moving, keep CI healthy, preserve license and attribution notices, and respect the repository's release and security processes.

## Conduct and security

Follow the [Code of Conduct](https://github.com/opendal-contrib/.github/blob/main/CODE_OF_CONDUCT.md). Do not include credentials, secrets, or vulnerability details in public issues, pull requests, or discussions. Do not send security reports to ASF security channels; repositories here are not covered by ASF security support. If the affected repository publishes a private reporting channel, use it; otherwise do not disclose potential vulnerabilities publicly.

## License and attribution

Each repository documents its own license and notices. Follow the applicable license and preserve copyright, license, NOTICE, and third-party attribution when modifying or moving code. Do not remove contributor credit.

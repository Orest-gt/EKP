# Contributing

Thank you for your interest in contributing. This repository is
**documentation-first**: at this stage all contributions are documentation,
specification, and process. There is no application code to build or run.

Please also read the [Code of Conduct](CODE_OF_CONDUCT.md) and the
[documentation standards](docs/CONVENTIONS.md) before contributing.

## Ways to contribute

- **Propose a design** by opening an [RFC](docs/rfc/).
- **Record a decision** by writing an [ADR](docs/adr/).
- **Define terminology** in the [glossary](docs/glossary/).
- **Improve existing documentation** for clarity, accuracy, or consistency.

## Workflow

1. **Discuss first for anything substantial.** Open an issue to align on
   direction before writing a large document.
2. **Create a branch** from the default branch. Use a descriptive name, for
   example `rfc/service-boundaries` or `docs/fix-glossary-typo`.
3. **Author from a template.** Copy the relevant template from
   [`docs/templates/`](docs/templates/) into the correct directory and follow
   the [naming and numbering conventions](docs/CONVENTIONS.md).
4. **Lint locally** (see below) and fix any issues.
5. **Open a pull request** using the provided template. Fill in every section.
6. **Address review feedback.** At least one approving review is expected before
   merge.

## Commit messages

- Write clear, imperative commit subjects, for example
  `Add RFC-0001 service boundaries`.
- Keep the subject line concise; use the body to explain the *why*.
- The [Conventional Commits](https://www.conventionalcommits.org/) style is
  recommended but not required.

## Linting documentation

All Markdown is linted with
[markdownlint](https://github.com/DavidAnson/markdownlint) using the rules in
[`.markdownlint.yml`](.markdownlint.yml). The same check runs in CI on every
pull request.

To run the linter locally you need [Node.js](https://nodejs.org/). No
installation step or `package.json` is required:

```bash
# Lint every Markdown file in the repository
npx --yes markdownlint-cli2 "**/*.md"
```

Fix all reported issues before opening a pull request.

## Review expectations

- Documentation must be accurate. Do not describe capabilities that do not
  exist.
- Follow the [documentation standards](docs/CONVENTIONS.md).
- Keep pull requests focused and reviewable.

## Reporting security issues

Please do not open public issues for security concerns. Follow the process in
[`SECURITY.md`](SECURITY.md).

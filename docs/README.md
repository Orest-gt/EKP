# Documentation

This directory is the home of all project documentation. The repository is
**documentation-first**: at this stage it contains only specification and
process, no application code.

Start with the [documentation standards and conventions](CONVENTIONS.md) before
authoring anything.

## Layout

| Directory | Purpose |
| --- | --- |
| [`vision/`](vision/) | Mission, long-term vision, principles, design philosophy. |
| [`constitution/`](constitution/) | Durable governing principles and project governance. |
| [`architecture/`](architecture/) | Architecture overviews and service specifications. |
| [`protocols/`](protocols/) | Protocol specifications. |
| [`rfc/`](rfc/) | Requests for Comments — proposals under discussion. |
| [`adr/`](adr/) | Architecture Decision Records and the decision log. |
| [`glossary/`](glossary/) | Canonical project terminology. |
| [`diagrams/`](diagrams/) | Text-based diagram sources. |
| [`templates/`](templates/) | Canonical templates for every document type. |

## Authoring a new document

1. Read [`CONVENTIONS.md`](CONVENTIONS.md).
2. Copy the relevant template from [`templates/`](templates/) into the correct
   directory, following the naming conventions.
3. Fill in every section and remove the template's guidance comments.
4. Open a pull request. Documentation is linted in CI and requires review.

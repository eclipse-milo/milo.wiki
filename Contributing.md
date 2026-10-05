> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

<a id="contributing"></a>

The Wiki documents using Milo. Instructions for building and changing Milo, along with its
architecture documentation, live in the source repository.

## Contributor instructions

- [Contribution process and Eclipse Contributor Agreement](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/CONTRIBUTING.md)
- [Toolchain and building from source](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/README.md)
- [Code style and formatting](Code-Style)
- [Running tests](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/.claude/docs/running-tests.md)
- [Test documentation and quality](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/.claude/docs/test-documentation-and-quality-guidelines.md)
- [Java documentation guidelines](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/.claude/docs/documentation-guidelines.md)

## Architecture

- [Sampling framework](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/docs/architecture/sampling-framework.md)
- [Reverse Connect](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/docs/architecture/reverse-connect.md)

These links use the guide's 1.2 source baseline. Contributors should follow the instructions in
the branch they are changing.

## Documentation contributions

When contributing a runnable example, submit the example and its behavioral checks together in a source pull request. The checks should assert the output and that the example closes the client or server it creates. State the Milo and Java versions the example targets. Follow the contribution process above. Maintainers editing the Wiki should link each example at an exact source revision, update navigation and related pages, and preserve existing page URLs and heading anchors.

Architecture explanations, design decisions, build procedures, and contributor testing guidance belong with the source. The Wiki should explain what an application developer needs to use the API.

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

<a id="contributing"></a>

This Wiki documents how to use Milo. Instructions for building and changing Milo, along with its architecture documentation, live in the source repository, and the links below lead there.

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

These links use the guide's 1.2 source baseline. When you contribute, follow the instructions in the branch you are changing.

## Documentation contributions

To contribute a runnable example, follow the contribution process above and submit the example and its behavioral checks together in a source pull request. The checks should assert the output and that the example closes the client or server it creates. State the Milo and Java versions it targets.

Java code blocks with a `<!-- snippet: ... -->` marker above them come from the [Wiki examples module](https://github.com/eclipse-milo/milo/blob/d44c9b0b0f51adc14870de8fdf1b103d27b9bd5b/milo-examples/wiki-examples/README.md), where the Milo build compiles them, so an API change that breaks a sample fails the build. To change one, edit the Java source in the module, then copy it into the Wiki with the module's sync tool as its README describes.

Maintainers editing the Wiki should link each example at an exact source revision, update navigation and related pages, and preserve existing page URLs and heading anchors.

Architecture explanations, design decisions, build procedures, and contributor testing guidance belong with the source. The Wiki should explain what an application developer needs to use the API.

# Contributing to Capability Slice Architecture

This repository holds a specification, not a library: the vocabulary, the five rules, and the guarantees every implementation owes. A change here changes what every implementation must do, so it starts with a discussion.

## Propose a change

- **A question** about a rule, or an idea not ready for a spec change, goes to [Discussions](https://github.com/MairwunNx/Capability-Slice-Architecture/discussions).
- **A typo, a broken link, or an unclear sentence** goes straight to a pull request.
- **A change to the vocabulary, a rule, or a guarantee** starts with a [spec change](https://github.com/MairwunNx/Capability-Slice-Architecture/issues/new?template=spec_change.yml). Show the screen where the current text fails you, propose the new text, and say what it means for implementations. Once we agree, you or I send the pull request.
- **The wiki** holds the principles, and a wiki doesn’t take pull requests. Put the page and the text you propose into the issue, and I change the page.
- **A bug in Capsa**, the Kotlin implementation, goes to [Capsa’s issues](https://github.com/MairwunNx/Capsa/issues/new/choose).

When the specification changes, Capsa follows it: I open an issue in Capsa for every change that its code owes.

## Write

- **Platform-neutral.** The specification describes behaviour any implementation can give, on any UI toolkit. Examples are Kotlin or pseudocode and never depend on Capsa internals.
- **Two languages.** README.md and README.RU.md say the same thing, so a change to one changes the other in the same pull request.
- **Examples** use domains anyone knows: a counter, a search, a like, a timer, a form.
- **Typography.** English uses curly quotes “ ” and ’, and an en dash with spaces ( – ), never an em dash. Russian uses «ёлочки», nested „лапки“, and an em dash with spaces ( — ). Neither uses a semicolon between clauses.
- **Active voice.** Name who acts: the runtime, the host, the capability.

## Diagrams

Each diagram comes in a light and a dark variant, `docs/images/*-light.svg` and `*-dark.svg`. `tools/diagrams.py` draws both from one description and needs Pillow:

```sh
python3 tools/diagrams.py          # every diagram
python3 tools/diagrams.py flow     # only the ones you name
```

Change the script, not the SVG, and commit both variants.

## Commits

A commit message reads `type(scope): short summary`: English, lower case, up to 72 characters. The types are `feat`, `fix`, `docs`, `test`, `build`, `ci`, `chore`, and `refactor`. The body is one or two short lines or nothing. One logical change goes into one commit.

```text
docs(readme): rule three names the runtime as the only bus
```

Everyone in the issues, the discussions, and the pull requests follows the [Code of Conduct](CODE_OF_CONDUCT.md).

By sending a pull request you agree to license your change under the [MIT License](LICENSE).

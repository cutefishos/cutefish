## Language

- English for code, comments, commit messages, documentation, and issue
  and PR text.

## Commits

- Conventional Commits with a one-line subject, e.g.
  `feat(shell): add desktop plugin loading`.
- A fix for an issue ends with `(#N)`, or `(owner/repo#N)` for an issue in
  another repository.
- Build the change and run the affected tests before committing. All tests
  must pass; there is no list of known failures.
- A GUI change is not ready until it has run in a real Cutefish session.
- Do not push or open a pull request unless asked.

## Code

- Match the surrounding style, including meaningful blank lines and
  multiline formatting. Do not compress code for brevity.
- Keep each source file small enough to read whole: about 1000 lines at
  most. When a change would take a file past that, first split it by
  subject as a pure move in its own commit, then make the change.
  Third-party and imported code is exempt.
- New source files start with the SPDX header their neighbours use, with
  your own name in `SPDX-FileCopyrightText`.
- New code reads no environment variables, and never suggest setting one.
- GUI layout follows [Design Rules](docs/design-rules.md):
  an element inset into a rounded container keeps one gap to every edge it
  meets, and its radius is the container radius minus that gap.

## Comments

Write a comment only for what the code cannot say on its own: an external
contract, an ordering requirement, or a workaround for a bug elsewhere.
Never narrate what the next line does. Keep it to a sentence; a longer
reason belongs in the commit message.

## Documentation

Public documentation lives in [`docs/`](docs/README.md).
Component repositories keep only a short README.

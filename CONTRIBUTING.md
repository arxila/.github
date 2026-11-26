# Contributing to Arxila

Arxila projects are open source, released under the Apache License 2.0. If you would like to contribute something, or
want to hack on the code, this document should help you get started. It applies to every Arxila project; a project
may add guidelines of its own in its README.


## Code of conduct

Arxila projects follow the [Arxila Code of Conduct][code-of-conduct]. By participating, you are expected to uphold it.
Please report unacceptable behavior to [admin@arxila.io](mailto:admin@arxila.io).


## Using GitHub issues

We use GitHub issues to track bugs and enhancements, in the repository of each project.

If you are reporting a bug, please help to speed up problem diagnosis by providing as much information as possible:
the version of the project, your operating system and environment, what you did, what you expected and what happened
instead (with the full output or stack trace). Ideally, that would include a small sample that reproduces the problem.

Please do **not** report security vulnerabilities as issues: follow the project's security policy (its own
`SECURITY.md`, or else the [Arxila one](https://github.com/arxila/.github/blob/main/SECURITY.md)).


## Before submitting a contribution

Before submitting a contribution that is not an obvious or trivial fix, open an issue to talk about your ideas with
the project maintainers. Let us discuss the possibilities with you so that we make sure your contribution goes in the
right direction and aligns with the project's standards, intentions and roadmap.

Please understand that *not all contributions will be accepted and merged into the project's repositories*. Talking
about your planned contributions with the project maintainers before creating pull requests can maximize the
possibility of your contributions being accepted.


## Use of AI tools

We accept contributions made with the help of AI tools, such as coding agents, but they must be carefully reviewed by
a human, who remains accountable for them: you must understand everything you submit, be able to explain it and
answer questions about it, and have the right to contribute it under the contribution terms, as with any other
contribution.

Contributions submitted by accounts controlled by autonomous AI agents or bots are not accepted, and such accounts
will be permanently banned.


## Contribution terms

Contributions to Arxila projects are accepted under the [Arxila contribution terms][terms], which include the
*Arxila Individual Contributor License Agreement*. Please read them carefully: among other things, contributors must
be private individuals acting in their own name, and if your employer could claim any rights over your contribution,
it must authorize it as the terms explain.

Submitting a contribution implies your full acceptance of these terms. In addition, **every pull request must state
explicitly that you have read and agree with them** (the pull request template includes this statement, for you to
tick): pull requests that do not will not be considered until they do.


## Conventions and housekeeping

### General guidelines

- Obviously, **your code must both compile and work correctly**, on every operating system the project supports.
  The addition of any new code should not render the project unstable in any way.
- All your code should be easy to read and understand by a human. The same requirement applies to documentation.
- There should be no compilation or linter warnings at all.
- All code, comments, documentation, names, log and error messages, etc. must be **in English**.
- All contributed source files must include the standard Arxila copyright header, as the project's existing source
  files do.
- Maximum line length is 120 characters. Line feeds should be UNIX-like (`\n`).
- Comments should explain the non-obvious decisions taken in the code (why it is written the way it is), not repeat
  what it does.
- Write tests for any new functionality, and a regression test for every bug fixed.
- Changes in behavior must come with the matching changes in the project's documentation.

### Java code guidelines

- All your code should compile and run in the minimum Java version of the project.
- All your code should follow the Java Code Conventions regarding variable, method and class naming.
- Indentation should be made with 4 spaces, not tabs.
- All `.java` source files should be pure ASCII. All `.properties` files should be ISO-8859-1.
- Number autoboxing and autounboxing are forbidden.
- Every class should define a constructor, even if it is the no-argument one, and include a call to `super()`.
- All method parameters should be declared `final`, so that they are never changed or reassigned in the method.
- Every non-nullable parameter of a public method should first be validated for non-nullity.
- All public classes and methods available to users should have comprehensive Javadoc, maintained along with any
  changes to them.

### Go code guidelines

- All your code should compile and run with the Go version declared in the project's `go.mod`.
- Code must be formatted with `gofmt`, and pass `go vet` and [staticcheck](https://staticcheck.dev), also for every
  other operating system the project supports (for example, `GOOS=windows`).
- Tests must pass with `go test -race ./...`, and must never touch the user's real files or folders: use temporary
  folders.
- Do not add dependencies without discussing it first: projects keep them to a minimum.

### HTML and XML guidelines

- All tags, CSS styles, file names, etc. must be **in English**.
- Lower case should be preferred for HTML and XML artifacts. The only exceptions are `DOCTYPE` and `CDATA` clauses.
- All HTML code should be XML-valid (all tags closed, attribute values quoted, etc.).
- Indentation should be made with 4 spaces, not tabs.


## Documentation and articles

The following only applies to documentation and articles meant to be published at the Arxila website.

- Topic and text structure must first be discussed and agreed upon with the project maintainers.
- Your name will be displayed as *author* of any documentation or articles you create.
- Project maintainers may edit and make small changes to your texts, of which you will be informed, before
  publishing them.
- Format and visual styles must adhere to the Arxila website standards, of which you will be informed by the project
  maintainers.


[terms]: https://github.com/arxila/arxila-org/blob/main/CONTRIBUTING.markdown
[code-of-conduct]: https://github.com/arxila/.github/blob/main/CODE_OF_CONDUCT.md

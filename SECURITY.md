# Security Policy

This policy applies to every Arxila project. A project may have a `SECURITY.md` file of its own, with details
specific to it: when it does, that file takes precedence.

## Reporting vulnerabilities

Thank you for your collaboration keeping Arxila projects safe and secure. If you believe you have found a security
issue in an Arxila project, please notify us so that we can work with you in its prompt resolution.

### Disclosure policy

- Let us know as soon as possible by sending an email to [security@arxila.io][security-email].
- Provide us a reasonable amount of time to resolve the issue before any disclosure to the public or a third party.
  Especially, **do not** create a GitHub issue yourself talking about the vulnerability. We may publicly disclose the
  issue _before_ resolving it, but only if appropriate.

### What to include in a report

Before reporting, please make sure that the issue reproduces with a supported version (see
[Supported versions](#supported-versions)), through a correct use of the project (see [Exclusions](#exclusions)).
Then, please include in your report:

- the project, and the affected versions;
- a description of the issue, and the steps to reproduce it (ideally, a minimal example);
- its potential impact;
- how you would like to be credited, if the vulnerability is confirmed (see [Credit](#credit)).

### Credit

We will credit the reporter of a confirmed vulnerability in the GitHub security advisory created for publishing it
(typically once it is fixed). If a report is the result of a joint effort, please say so when reporting it: additional
contributors can be credited, each with the credit type that reflects their actual role in that specific report (for
example finder, analyst or tool). Credits are granted at the maintainers' discretion.

### Publication

Confirmed vulnerabilities are fixed in a new release of the affected project, and published, once that release is
available, as GitHub security advisories in the project's repository (in its _Security_ tab), with a CVE identifier
requested for them.

### Exclusions

We reserve the right to consider out of the scope of the projects' security:

- Developer bad practices and inadequate uses of a project that effectively _create_ the vulnerability in the
  applications or environments using it, in particular passing external input to a project without validating it
  first. Validating input is the responsibility of the application or user that receives it, as general good practice
  requires, whether or not a project's documentation mentions it for a specific use.
- Attacks requiring physical access to the machine, or an attacker who can already change the user's files directly.
- Issues in the projects' dependencies, or in the services and package managers that distribute them, which should be
  reported to their maintainers.
- Unsupported versions (see [Supported versions](#supported-versions)).

## Supported versions

Versions of Arxila projects look like X.Y.Z, meaning X = major, Y = minor and Z = patch. We recommend keeping them
upgraded to the latest patch version.

Also please note that, in general, only the latest minor version of each project will be considered supported and
will receive timely updates and security patches.

## Artifact signatures

Artifacts released by Arxila to Maven Central are signed with a GPG key that can be verified at the
[Arxila organization repository][gpg-keys]. Projects released in other ways explain how to verify their downloads in
their own `SECURITY.md` or README.

[security-email]: mailto:security@arxila.io
[gpg-keys]: https://github.com/arxila/arxila-org/blob/main/GPG-KEYS-arxila.txt

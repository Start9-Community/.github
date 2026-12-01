# Security Policy

Every repository in this organization is a StartOS service package maintained by the community developer who submitted it. Start9 hosts, builds and publishes it. This policy applies to any package repository that has no `SECURITY.md` of its own.

## What is in scope

A package covers its own code, any patches it carries, and how it configures and runs the service. A vulnerability in the service itself belongs with its upstream project: the package's `README.md` and manifest link to it, so follow upstream's security policy. Report a vulnerability in StartOS to Start9 under the [StartOS security policy](https://github.com/Start9Labs/start-technologies/security/policy).

## Reporting a vulnerability

Report privately, never in a public issue, pull request or discussion:

- On GitHub, use the **Report a vulnerability** button on the package repository's **Security** tab, where it is shown.
- Otherwise, email [security@start9.com](mailto:security@start9.com). Start9 passes your report on to the package's developer.

To keep an exploit out of plaintext mail, encrypt it to Start9's OpenPGP key:

```
Start9 <security@start9.com>
5456 DBFF 1B9D F905 041F  A776 5259 ADFC 2D63 C217
```

```
gpg --fetch-keys https://start9.com/start9.gpg
```

Include:

- The package and its version exactly as StartOS shows it, such as `1.2.3:0`.
- What an attacker gains, and what access they need to start.
- Steps to reproduce, ideally from a fresh install.
- Whether you want credit in the release notes, and the name to use.

Fixes are the developer's to make. Start9 reviews, builds and publishes them to the Community Registry like any other change to the package.

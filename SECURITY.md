# Security Policy

HadesStudio ships software that runs on other people's servers and protects paid licenses, so we take
security seriously and welcome responsible disclosure.

## Reporting a vulnerability

**Please do not open a public issue for security problems**, and do not disclose them publicly until we have
had a chance to respond.

Instead, report privately through one of:

- GitHub's [private vulnerability reporting](https://docs.github.com/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
  on the affected repository (**Security → Report a vulnerability**), or
- our Discord, via a direct message to a staff member. <!-- TODO: add the Discord invite / security contact -->

When you report, please include:

- the affected product and version (for plugins, the output of `/hcft info` or the jar version);
- a clear description of the issue and its impact;
- steps to reproduce, a proof of concept, or affected code paths;
- any relevant logs, configuration or environment details.

## What to expect

- We aim to **acknowledge** a valid report within a few business days.
- We will keep you informed while we investigate and work on a fix.
- We will credit reporters who wish to be credited once a fix is released.

## Scope

This policy covers software published by HadesStudio, including our Minecraft plugins and the Obolus
licensing platform. Issues in third-party dependencies should be reported to the respective upstream project;
tell us as well if they affect one of our products.

## Please do not

- Run denial-of-service attacks, spam, or automated scanning against our production services.
- Access, modify or exfiltrate data that is not yours.
- Attempt to bypass or crack license validation on servers you do not own.

Thank you for helping keep HadesStudio and our users safe.

# Security Policy

The deegree security proxy (DSP) project takes the security of its
software and the systems relying on it seriously.

We appreciate the work of security researchers and users who help
identify and responsibly disclose security vulnerabilities.

## Supported Versions
The following versions are currently being supported with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 2.0.x   | :white_check_mark: |
| < 2.0   | :x:                |

Users are strongly encouraged to upgrade to the latest stable
release to benefit from security fixes and other improvements.

If you are unsure whether a particular version is affected,
please contact the maintainers.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public
GitHub issues, discussions, or pull requests.**

To report a potential security vulnerability, please use one
of the following confidential channels:

- GitHub Private Vulnerability Reporting:
  https://github.com/lat-lon/deegree-securityproxy/security/advisories/new

- Email: [security AT lat-lon.de](mailto:security@lat-lon.de) - Please include "deegree security proxy security report" in the
email subject.

## Information to Include

To help us investigate and resolve reported vulnerabilities,
please provide as much of the following information as possible:

- Description of the vulnerability and its potential impact.
- Affected DSP versions and, if known, affected components.
- Relevant configuration and deployment details.
- Steps to reproduce the vulnerability.
- Proof-of-concept code or requests, if available.
- Suggested mitigation or remediation, if known.

Reports should contain sufficient technical detail to allow
the maintainers to reproduce and assess the issue.

Please avoid including real credentials, production access
tokens, or confidential geospatial data in your report.

## Coordinated Disclosure

We follow a coordinated vulnerability disclosure process.

- Please allow the maintainers reasonable time to investigate
  and address a reported vulnerability before making it public.
- The maintainers will coordinate with the reporter regarding
  the assessment, remediation, and disclosure.
- Security fixes will be published through the project's
  official GitHub repository and release channels.
- Once a fix is available, the vulnerability and affected
  versions may be documented in a GitHub Security Advisory.

We aim to acknowledge reports within 5 business days and
provide an initial assessment as soon as reasonably possible.

The actual remediation and disclosure timeline depends on
the severity, complexity, and impact of the vulnerability.

## Scope

This policy covers security vulnerabilities in the deegree
security proxy software maintained in this repository.

This includes, but is not limited to:

- Authentication and authorization mechanisms.
- Access control and security filters for OGC web services.
- Request and response processing.
- Handling of credentials, tokens, and sensitive information.
- Security-relevant interactions with databases and backend
  OGC services.
- Vulnerabilities in third-party dependencies when they
  affect the security of DSP.

Vulnerabilities in third-party software, underlying operating
systems, application servers, databases, or backend OGC services
should generally be reported to their respective maintainers.

## Security Updates

Security fixes will be included in new releases whenever
possible.

Security advisories and relevant updates will be published
through:

- GitHub Security Advisories:
  https://github.com/lat-lon/deegree-securityproxy/security/advisories
- Project releases:
  https://github.com/lat-lon/deegree-securityproxy/releases

Users should regularly check for updates and apply security
fixes as soon as possible.

## Recognition

We appreciate responsible security research and the efforts
of individuals who help improve the security of the
deegree security proxy.

With the reporter's consent, we may acknowledge their
contribution in the corresponding security advisory.


# Security Policy

## Project maturity
This repository currently contains project documentation only. There is no installable image, package repository, update service, or supported release. Do not use this project as a production operating system.

## Reporting
Until a dedicated private security contact exists, do not publish exploit details or sensitive proof-of-concept material in public issues. Contact the project owner through a known private channel and request coordinated disclosure. Never include passwords, access tokens, private keys, or personal information in reports or commits.

## Principles
- Use supported Debian releases and security repositories.
- Prefer signed package repositories and normal APT signature verification.
- Minimize packages, enabled services, privileges, and exposed network interfaces.
- Avoid unnecessary setuid programs, privileged helpers, and broad permissions.
- Keep secrets out of source, build logs, image configuration, and artifacts.
- Review third-party repositories and packages before inclusion.
- Document firmware, codecs, drivers, non-free components, and licensing implications.
- Publish checksums for distributed images.
- Record package versions and build inputs.
- Do not claim Secure Boot, reproducible builds, or certification without evidence.

## Prototype threat model
Consider malicious or compromised package sources; compromised build dependencies or downloaded artifacts; accidental inclusion of secrets; unnecessary services or excessive privileges; unsafe installer behavior; stale or unsupported packages; and release artifact tampering. This is not a security audit.

## Release controls
Before a public release:
1. Review configured package sources.
2. Verify package signatures through Debian's trust chain.
3. Record configuration revision and package manifest.
4. Generate and publish checksums.
5. Test installation and updates in disposable VMs.
6. Review default users, services, network exposure, and privilege boundaries.
7. Publish known vulnerabilities and limitations.
8. Define security update and end-of-support processes.

## Supported versions
No project release is currently supported. A support policy and response timeline must be approved before the first public release. Upstream Debian vulnerabilities should be reported to the relevant upstream security team.

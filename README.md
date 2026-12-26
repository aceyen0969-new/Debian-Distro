# Debian-Distro

> Working repository name for an independent Debian-based Linux distribution project. The final product name and visual identity are not yet decided.

## Project status

**Stage:** Discovery and foundation  
**Current milestone:** 0.1, project documentation  
**Implementation status:** No distribution image, installer, package repository, or custom system components have been built.

This repository contains the project's charter, architecture proposals, roadmap, technical choices, security approach, contribution process, and learning record.

## Project goal

Explore and build a general-purpose Linux distribution based on Debian, with a coherent desktop experience, sensible defaults, maintainable system integration, and clear documentation.

The project is educational and experimental at this stage. It is not an official Debian project and must not imply Debian endorsement.

## Current design direction

These are planning defaults, not all final decisions:

- **Base:** Debian 13 (Trixie) stable, following supported point releases and security updates.
- **Initial architecture:** amd64.
- **Initial test target:** UEFI virtual machine.
- **Desktop candidate:** KDE Plasma on Wayland.
- **Package model candidate:** APT for Debian packages, with Flatpak considered for selected desktop applications.
- **Init and service manager:** systemd.
- **Image tooling candidate:** Debian Live `live-build`, `live-boot`, and `live-config`.
- **Virtual-machine testing:** QEMU, with acceleration where available.

Every provisional choice must be validated before it becomes a release commitment.

## Documentation

- [Project charter](PROJECT_CHARTER.md)
- [Architecture](ARCHITECTURE.md)
- [Roadmap](ROADMAP.md)
- [Technology stack](TECH_STACK.md)
- [Security policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Decision log](DECISIONS.md)
- [Learning progress](LEARNING_PROGRESS.md)

## Working principles

1. Understand a subsystem before implementing it.
2. Prefer upstream Debian components over unnecessary reinvention.
3. Keep changes small, reviewable, testable, and documented.
4. Make builds reproducible and record their inputs.
5. Never claim hardware compatibility, security guarantees, or release readiness without evidence.
6. Do not perform destructive operations or change the host system without explicit review and approval.

## Repository status

The repository currently establishes project documentation only. There is no installable image. See [the roadmap](ROADMAP.md) for proposed next milestones.

## Naming and trademark note

“Debian-Distro” is the repository name, not a final product name. Any eventual distribution branding must clearly identify the project as independent and must comply with the [Debian trademark policy](https://www.debian.org/trademark).

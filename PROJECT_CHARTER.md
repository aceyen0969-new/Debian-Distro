# Project Charter

## Purpose
Build an independent, Debian-based general-purpose Linux distribution as a long-term learning and engineering project. The work should teach the full distribution lifecycle: base selection, package composition, boot and live-system configuration, installation, updates, security maintenance, testing, and releases.

## Vision
Provide a dependable, understandable, maintainable desktop experience using established upstream components. “General-purpose” is an aspiration for broad usefulness, not a claim that one image supports every device or workflow.

## Initial target
- Debian 13 (Trixie) stable.
- amd64 architecture.
- UEFI virtual-machine boot.
- A minimal live image before adding a full desktop.
- QEMU testing, with acceleration where available.

Physical hardware, other architectures, installer polish, and public releases come later.

## Principles
- Upstream first: prefer Debian packages and documented mechanisms.
- Small steps: prove a minimal system before adding features.
- Reproducibility: record package sources, versions, configuration, and build inputs.
- Security: minimize privileges, update supported components, and publish limitations.
- Maintainability: use standard tools and modular configuration.
- Accessibility: treat keyboard navigation, readable defaults, and assistive technology as requirements.
- Honesty: distinguish proposed, implemented, tested, and released capabilities.
- Learning: understand each subsystem before implementing it.

## Intended audience
General desktop users are the long-term audience. The first prototype is for development and evaluation, not production deployment.

## Scope
In scope: Debian image composition, desktop evaluation, boot/live configuration, package policy, installer evaluation, VM and hardware testing, security maintenance, and release documentation.

Out of scope for the initial prototype: universal hardware support, a custom kernel or init system without a demonstrated need, a large independent package archive, replacing Debian infrastructure, and unsupported enterprise or long-term-support claims.

## Success criteria
The first prototype must be buildable from documented configuration, boot in the declared amd64 UEFI test environment, report its base and package provenance accurately, pass documented smoke tests, and be inspectable by another contributor.

A public release requires separate acceptance criteria for installation, upgrades, recovery, security, accessibility, and supported hardware.

## Constraints and risks
Development uses Windows 11 with Ubuntu under WSL2. WSL memory is limited, so builds and VM tests may need to run sequentially. KVM device access is available but actual accelerated VM operation remains untested. Product name, artwork, release cadence, installer, and support policy remain undecided.

## Governance
The project owner approves scope changes, branding, release commitments, and host-system or user-data changes. Record material technical decisions in [DECISIONS.md](DECISIONS.md).

# Roadmap

Milestones require evidence and review; starting work does not make a milestone complete.

## 0.1 — Project foundation
**Status:** In progress
- [x] Inspect the empty GitHub repository.
- [x] Research Debian stable, Debian Live, WSL2, QEMU, and derivative branding.
- [x] Verify Ubuntu starts under WSL2 and systemd is running.
- [x] Confirm `/dev/kvm` access for the development user.
- [ ] Review initial project documentation and cross-links.
- [ ] Record the documentation foundation commit.

Exit criteria: scope, proposals, risks, and open decisions are documented without claiming unimplemented features.

## 0.2 — Design validation
- Confirm Debian suite and repository configuration.
- Choose image type and firmware target.
- Validate Debian Live build behavior in WSL2.
- Test QEMU KVM acceleration from this environment.
- Define package and firmware policy.
- Approve bootloader and UEFI test plan.

Exit criteria: reviewed design with explicit package sources, image settings, and test criteria.

## 0.3 — Minimal live image
- Add only necessary live-build configuration.
- Build an amd64 image from documented inputs.
- Record logs, package manifest, and checksum.
- Boot in QEMU and test boot, session, networking expectations, and shutdown.

Exit criteria: repeatable minimal live image boots in the declared VM environment.

## 0.4 — Desktop evaluation
- Benchmark candidate desktops within available memory.
- Evaluate KDE Plasma on Wayland for resources, accessibility, reliability, and compatibility.
- Add desktop packages in small increments.
- Test display, input, networking, audio expectations, and session behavior.

Exit criteria: desktop live image passes documented VM smoke tests.

## 0.5 — Installation and lifecycle
- Evaluate installer options.
- Define disk layout and account behavior.
- Test installation, first boot, upgrades, recovery, and rollback in disposable virtual disks.
- Document firmware modes and limitations.

Exit criteria: repeatable installation tested in a disposable VM. No destructive host-disk testing.

## 0.6 — Release engineering
- Define versioning and cadence.
- Establish artifact checksums and signing.
- Document package provenance and update policy.
- Create release notes and known-issues process.
- Review security, licensing, accessibility, and support claims.

Exit criteria: release candidate meets an explicit acceptance checklist and has a maintenance owner.

## Later possibilities
arm64, broader hardware testing, Secure Boot, installer polish, and optional editions are possibilities, not commitments. Each requires a feasibility review.

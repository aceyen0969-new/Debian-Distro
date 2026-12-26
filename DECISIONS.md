# Architecture Decision Records

## Status definitions
- **Accepted:** approved direction for the stated scope; revisitable with evidence.
- **Proposed:** leading candidate awaiting validation or approval.
- **Open:** undecided.
- **Superseded:** replaced by a later decision.

## D-001 — Debian as the base
- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The project owner selected Debian as the preferred base.
- **Decision:** Build an independent Debian derivative tracking a supported Debian stable release.
- **Consequences:** Preserve package provenance, avoid mixing unrelated distribution repositories, respect Debian policies and trademarks, and state independent status clearly.

## D-002 — General-purpose goal
- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Product priority is a universal, general-purpose distribution.
- **Decision:** Optimize the long-term design for broad everyday use while narrowing the first prototype to a testable platform.
- **Consequences:** “Universal” is an aspiration, not a compatibility guarantee. First prototype targets amd64 UEFI VMs.

## D-003 — amd64 UEFI virtual-machine target
- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** A controlled target is needed before broad hardware support.
- **Decision:** First bootable prototype targets amd64 UEFI in QEMU.
- **Consequences:** Other architectures, legacy boot modes, and physical hardware are deferred until initial tests pass.

## D-004 — Debian Live tooling
- **Status:** Proposed
- **Date:** 2026-12-26
- **Context:** Need a maintainable method to compose a live image from Debian packages.
- **Decision:** Evaluate `live-build`, `live-boot`, and `live-config`.
- **Consequences:** Validate build behavior in WSL2 and bootloader behavior for the selected image type.

## D-005 — systemd
- **Status:** Proposed
- **Date:** 2026-12-26
- **Context:** Need standard service management on Debian stable.
- **Decision:** Retain systemd as the proposed init and service manager.
- **Consequences:** Avoid a custom init system without a concrete requirement.

## D-006 — KDE Plasma on Wayland
- **Status:** Proposed
- **Date:** 2026-12-26
- **Context:** Target is a general-purpose desktop distribution.
- **Decision:** KDE Plasma on Wayland is the leading candidate.
- **Consequences:** Benchmark resource use and test accessibility, reliability, compatibility, and maintainability.

## D-007 — APT with possible Flatpak
- **Status:** Proposed
- **Date:** 2026-12-26
- **Context:** System packages and desktop apps have different integration needs.
- **Decision:** APT remains the system package manager; evaluate Flatpak for selected desktop apps.
- **Consequences:** If adopted, document permissions, storage, updates, and source trust.

## D-008 — Separate repository slug from product branding
- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Repository is named `Debian-Distro`, but product name is undecided and Debian has trademark rules.
- **Decision:** Keep repository name for now; choose distinct product identity later and clearly communicate independence.
- **Consequences:** Do not imply Debian endorsement or misuse Debian branding.

## D-009 — Bootloader selection
- **Status:** Open
- **Date:** 2026-12-26
- **Context:** Debian Live defaults can depend on image type and configuration.
- **Decision:** Do not lock GRUB or another bootloader until the image configuration is built and inspected.
- **Consequences:** Verify the actual boot chain in the UEFI test VM.

## D-010 — Build under the WSL Linux filesystem
- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Linux tools work naturally on the Linux filesystem; crossing into Windows-mounted paths can affect performance and permissions.
- **Decision:** Keep the working copy under Ubuntu home (for example, `/home/keat_pineda/Debian-Distro`), not `/mnt/c`.
- **Consequences:** Use Windows-mounted paths only for deliberate file exchange.

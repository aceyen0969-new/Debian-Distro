# Architecture

## Status
This is a proposed architecture, not a description of an existing implementation. It favors upstream compatibility, reproducible builds, package provenance, secure defaults, and incremental testing.

## Base system
**Candidate:** Debian 13 (Trixie) stable. At the project foundation date (2026-12-26), Debian release information identifies Debian 13 as stable and 13.8 as its latest point release. Builds should track supported Debian 13 repositories and security updates rather than permanently pinning an obsolete point-release snapshot.

References: [Debian releases](https://www.debian.org/releases/), [Trixie release information](https://www.debian.org/releases/trixie/), [Debian security](https://www.debian.org/security/).

## Initial platform
- Architecture: amd64.
- Firmware: UEFI.
- Test environment: QEMU virtual machine.
- First artifact: live image.
- Physical hardware: unsupported until tested and documented.

Legacy BIOS, Secure Boot, and additional architectures are later investigations.

## System layers
### Package foundation
Use Debian's package and dependency model. APT is the primary system package manager. Package sources must be explicit and documented.

### Kernel and hardware
Start with Debian-supported kernel and firmware packages appropriate to the image and licensing policy. Avoid a custom kernel until a concrete requirement justifies its maintenance cost.

### Init and services
systemd is the proposed service manager. Every project-added service needs a clear purpose, least-privilege configuration, and documented enablement behavior.

### Desktop
KDE Plasma on Wayland is the leading candidate, pending evaluation of resource use, accessibility, hardware compatibility, session reliability, and maintenance. Build a minimal live system first.

### Applications
APT handles OS packages and system integration. Flatpak is a candidate for selected desktop applications, not a replacement for APT. Evaluate storage, permissions, update behavior, and user experience before adoption.

### Boot and live system
Leading tools: Debian Live `live-build` for image composition, `live-boot` for live boot, and `live-config` for session configuration. Select the bootloader only after choosing the image type and firmware matrix. GRUB is a candidate, not a locked choice; Debian Live defaults can vary by image type and configuration.

Reference: [Debian Live Manual](https://live-team.pages.debian.net/live-manual/html/live-manual/).

## Build pipeline proposal
1. Version-control the live-build configuration.
2. Declare suite, architecture, package lists, repositories, and image options.
3. Build inside the Ubuntu WSL Linux filesystem, not a Windows-mounted path such as `/mnt/c`.
4. Capture logs and configuration revision.
5. Verify the artifact and checksum.
6. Boot in QEMU.
7. Run repeatable smoke tests and record results.

## Development environment snapshot (2026-12-26)
- Windows 11 Home with Ubuntu 26.04.1 LTS under WSL2.
- WSL kernel 6.18.58.1; systemd is PID 1.
- Git 2.53.0 installed.
- `/dev/kvm` is readable and writable by the development user after group membership was refreshed.
- WSL reports about 2.8 GiB total memory and 1 GiB swap.
- QEMU and Debian Live tools are not installed.

KVM presence and permissions do not prove that QEMU acceleration works. Given the memory limit, initially run image builds and VM tests sequentially.

## Repository layout proposal
The repository begins as documentation-only. Once implementation is approved, a possible layout is:
```text
config/
  package-lists/
  hooks/
  includes.chroot/
scripts/
tests/
docs/
```
Create directories only when they have a defined purpose.

## Security boundaries
Do not embed credentials or personal data. Prefer signed Debian repositories. Minimize services and privileges. Document non-free components and licensing. Publish checksums. Do not claim reproducible builds or Secure Boot support without repeatable evidence.

## Open questions
Final product identity; desktop choice; Flatpak inclusion; bootloader and firmware matrix; installer; firmware policy; update channel and release cadence; build reproducibility and artifact signing.

## Derivative relationship
The project is independent. Preserve Debian package provenance, respect Debian policies and trademarks, identify derivative status clearly, and avoid implying endorsement. See [Debian derivatives](https://www.debian.org/derivatives/) and [Debian trademark policy](https://www.debian.org/trademark).

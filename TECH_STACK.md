# Technology Stack

Candidates for the first prototype. Provisional items require validation before implementation.

| Area | Candidate | Status | Notes |
|---|---|---|---|
| Base | Debian 13 (Trixie) stable | Selected direction | Track supported point releases and security updates. |
| Architecture | amd64 | Initial target | Other architectures later. |
| Image composition | Debian Live `live-build` | Provisional | Validate in WSL2. |
| Live boot | `live-boot` | Provisional | Part of Debian Live toolchain. |
| Live configuration | `live-config` | Provisional | Configure live-session behavior. |
| Init/services | systemd | Proposed default | Keep services minimal. |
| System packages | APT / dpkg | Selected direction | Use Debian package repositories. |
| Desktop | KDE Plasma / Wayland | Provisional | Evaluate resources, accessibility, reliability. |
| Desktop apps | Flatpak | Provisional | Evaluate permissions, storage, and updates. |
| Bootloader | GRUB or Debian Live default | Open | Decide after image and firmware tests. |
| Virtualization | QEMU + KVM | Provisional | Verify actual acceleration in WSL2. |
| Development host | Windows 11 + WSL2 Ubuntu | Current | Build under Linux home filesystem. |
| Version control | Git + GitHub | Selected | Small commits and review. |
| Automation | POSIX shell | Candidate | Keep scripts portable and auditable. |

## Environment observations (2026-12-26)
Ubuntu 26.04.1 LTS under WSL2; systemd active; Git 2.53.0 installed; KVM device permissions available; QEMU and Debian Live tools not installed; WSL reports about 2.8 GiB total memory and 1 GiB swap.

## Selection criteria
Evaluate upstream maintenance, security support, Debian integration, reproducibility, resource use, accessibility, licensing, and long-term maintainability.

## References
- [Debian Live Manual](https://live-team.pages.debian.net/live-manual/html/live-manual/)
- [Debian packages](https://packages.debian.org/)
- [QEMU documentation](https://www.qemu.org/docs/master/)
- [Flatpak documentation](https://docs.flatpak.org/)
- [KDE documentation](https://docs.kde.org/)

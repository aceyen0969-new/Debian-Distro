# Learning Progress

This file tracks concepts studied, practical evidence, and open questions. It is not a record of private conversations.

## Learning method
For each subsystem: explain the concept and purpose; study internals; compare implementations and tradeoffs; design a small change; implement after review; test; record lessons and uncertainties.

## Environment foundations

### Windows virtualization and WSL2
- [x] Identify CPU virtualization requirement.
- [x] Enable AMD SVM in firmware.
- [x] Start Ubuntu under WSL2.
- [x] Confirm systemd is PID 1.
- [x] Identify WSL memory and filesystem constraints.

### KVM access
- [x] Confirm `/dev/kvm` exists.
- [x] Inspect device group ownership.
- [x] Add development user to existing `kvm` group.
- [x] Restart WSL distribution and verify read/write access.
- [ ] Verify actual QEMU KVM acceleration with a small test VM.

### Git and repository workflow
- [x] Confirm Git is installed.
- [ ] Clone project into Ubuntu home.
- [ ] Inspect status, branches, history, and remotes.
- [ ] Practice a small documentation change and review.
- [ ] Establish commit checkpoint routine.

## Distribution engineering topics

| Topic | Status | Next action |
|---|---|---|
| Debian release lifecycle | Studied | Review current stable and security support before image work. |
| Debian derivatives and branding | Studied | Choose independent product identity before public release. |
| Debian Live architecture | Studied | Read Live Manual and validate live-build in WSL2. |
| Linux boot process | Not started | Study firmware, bootloader, kernel, initramfs, and systemd. |
| Package management | Not started | Study APT sources, dpkg, dependencies, and signatures. |
| Desktop integration | Not started | Compare desktop environments and Wayland sessions. |
| Installer design | Not started | Evaluate after a live image works. |
| Image security | Not started | Study trust chains, signing, firmware, and threat modeling. |
| Reproducible builds | Not started | Define inputs and compare independent builds. |

## Environment snapshot (2026-12-26)
- Windows 11 Home host.
- Ubuntu 26.04.1 LTS under WSL2.
- WSL kernel 6.18.58.1.
- Git 2.53.0.
- systemd active as PID 1.
- `/dev/kvm` readable and writable by development user.
- WSL reports approximately 2.8 GiB total memory and 1 GiB swap.
- QEMU and Debian Live build tools are not installed.

## Reflection log
After each milestone, record: what was understood; what was built or verified; what failed and why; evidence supporting results; and the next investigation.

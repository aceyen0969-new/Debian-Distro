# Contributing

This project is at an early design stage. Clear reasoning and small, reviewable changes are especially valuable.

## Before contributing
- Read [README.md](README.md), [PROJECT_CHARTER.md](PROJECT_CHARTER.md), and [ARCHITECTURE.md](ARCHITECTURE.md).
- Check [ROADMAP.md](ROADMAP.md) and [DECISIONS.md](DECISIONS.md).
- Open an issue or discussion before substantial work.
- Do not assume a proposed feature or technology is approved merely because it appears in a planning document.

## Workflow
1. Describe the problem and intended outcome.
2. Research relevant Debian documentation and upstream behavior.
3. Propose a small design and identify risks.
4. Obtain approval for changes affecting scope, host systems, user data, release policy, or security boundaries.
5. Work on a focused branch.
6. Keep commits small and explain why each change exists.
7. Test and record exact commands and results.
8. Update relevant documentation and changelog.
9. Submit a pull request for review.

## Commit messages
Use concise imperative messages with a meaningful scope, such as `docs: clarify initial architecture`, `build: add minimal live-build configuration`, or `test: document UEFI smoke test`. Do not bundle unrelated changes.

## Code and configuration
- Prefer readable, modular, maintainable configuration.
- Avoid unexplained magic values and unnecessary abstractions.
- Make scripts safe by default and destructive behavior explicit.
- Never store credentials, private keys, access tokens, or chat transcripts.
- Do not commit generated ISOs, VM disks, or sensitive logs.
- Include tests or reproducible validation steps for behavior changes.
- Cite upstream documentation for non-obvious behavior.

## Host safety
Do not run destructive disk, partitioning, bootloader, firmware, or system-configuration commands on the development host as routine tests. Use disposable VMs and disks. Explain host-level changes and obtain explicit approval before performing them.

## Documentation and licensing
Keep status accurate: proposed, accepted, implemented, and tested are distinct. Update [DECISIONS.md](DECISIONS.md), [CHANGELOG.md](CHANGELOG.md), and [LEARNING_PROGRESS.md](LEARNING_PROGRESS.md) when relevant. Check licensing and attribution before using code, artwork, trademarks, or documentation.

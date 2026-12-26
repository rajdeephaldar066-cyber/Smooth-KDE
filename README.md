# Smooth KDE

A KDE Plasma–native Linux adaptation of [Smooth](https://github.com/fursonek/smooth), the Rust desktop shell for Windows.

**Status: Planning and upstream audit.** This repository does not yet contain a working Linux shell or renderer.

## Project principle

> Keep the foundation; replace operating-system dependencies; redesign features where KDE offers a better solution.

Preserve Smooth's architectural separation and reusable Rust logic where possible. Replace Windows-specific rendering and platform services with Linux-native implementations, initially targeting Fedora KDE Plasma on Wayland.

## Goals

- Keep shared Rust logic independent of operating-system APIs.
- Preserve the separation between animation/visual primitives, core logic, rendering, platform integration, and shell orchestration.
- Build a KDE-native experience that coexists with Plasma by default.
- Prefer supported Wayland, KWin, D-Bus, XDG Portal, and Freedesktop interfaces.
- Establish a reproducible Fedora build before large UI implementation.
- Keep idle resource use low and animations smooth on integrated GPUs.

## Feature direction

| Smooth feature | KDE-native direction |
|---|---|
| Floating taskbar | Optional floating dock/panel that coexists with Plasma |
| Start menu | Fast application launcher |
| Alt+Tab | KWin-integrated or KWin-compatible switcher |
| Quick settings | KDE-aware control centre |
| Media controls | MPRIS over D-Bus |
| Notifications | Freedesktop / Plasma notification service |
| Clipboard | KDE clipboard integration |
| System monitor | Linux system interfaces and supported services |
| Calendar | KDE calendar integration where practical |
| Animation | Preserve interruptible spring dynamics |
| Themes | Smooth appearance system with KDE-aware defaults |
| Multi-monitor | Per-output layout, scaling, and hotplug support |

## Architecture

The intended boundaries are:

- **Shared foundation:** `motion`, `shapes`, and `core` are reuse candidates, subject to source and license audit.
- **Linux composition:** replaces Windows-specific Direct2D / DirectComposition / DirectWrite and compositor effects.
- **Linux platform:** adapters for KWin, Wayland, D-Bus, portals, MPRIS, notifications, clipboard, and system services.
- **Shell:** application orchestration and KDE-oriented user interface.

See [Architecture](docs/ARCHITECTURE.md) and [ADR-0001](docs/decisions/0001-platform-and-rendering.md).

## How we begin

1. Complete the [upstream audit milestone](docs/MILESTONES.md).
2. Map every upstream crate and module as REUSE, ADAPT, REPLACE, DROP, or INVESTIGATE.
3. Prove the shared crates can build on Linux.
4. Compare rendering approaches before committing to Qt Quick/QML or a Rust-native renderer.
5. Build platform adapters behind explicit interfaces.

See the [roadmap](docs/ROADMAP.md) and [Fedora development setup](docs/DEVELOPMENT.md).

## Upstream attribution

This is an adaptation effort based on [fursonek/smooth](https://github.com/fursonek/smooth). Verify repository and per-crate licenses before copying code. Preserve required notices and audit third-party dependencies. See [LICENSING.md](LICENSING.md).

## Contributors and AI-assisted development

Human maintainers own architecture and acceptance decisions. AI assistants (including ChatGPT and Antigravity) may implement bounded tasks, but generated changes require review, tests, and reproducible validation. See [CONTRIBUTING.md](CONTRIBUTING.md).

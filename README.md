# Smooth KDE

A community-driven Linux desktop experience inspired by [Smooth](https://github.com/fursonek/smooth), beginning with KDE Plasma.

**Status: Planning and upstream audit.** This repository does not yet contain a working Linux shell or renderer. KDE Plasma is the first development and validation target; broader desktop-environment and distribution support will follow through community contributions.

## Project direction

**Linux-first architecture, KDE-first development.**

Build one shared Linux codebase with clear boundaries between platform-independent logic, rendering, desktop-environment integration, and distribution packaging. KDE Plasma is the initial supported desktop environment, not a permanent limitation on the project's scope.

The first development environment is Fedora KDE Plasma on Wayland. Other distributions should be able to use the same KDE backend; distribution-specific work should primarily concern packaging, dependencies, and validation rather than separate code forks.

## Goals

- Keep shared Rust logic independent of operating-system and desktop-environment APIs.
- Preserve the separation between animation/visual primitives, core logic, rendering, platform integration, and shell orchestration.
- Deliver a KDE-native experience that coexists with Plasma by default.
- Prefer standard Linux interfaces where suitable, and isolate KDE/KWin-specific capabilities behind adapters.
- Establish a reproducible Fedora KDE build before broadening support.
- Keep idle resource use low and animations smooth on integrated GPUs.
- Make future desktop integrations and distribution packaging possible without fragmenting the upstream codebase.

## Initial scope

- **Desktop integration:** KDE Plasma on Wayland.
- **Development distribution:** Fedora KDE.
- **Initial packaging:** Fedora first; additional distribution packages can be maintained by community contributors.
- **Other desktop environments:** architectural consideration only; no compatibility claim until implemented and tested.

## Feature direction

| Smooth feature | Initial KDE-oriented direction |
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

- **Shared Linux core:** reusable, platform-independent logic and visual/animation models.
- **Rendering:** a replaceable backend, selected after a measured prototype comparison.
- **Desktop adapters:** standard Linux interfaces where possible, with KDE/KWin-specific adapters for capabilities that require them.
- **Distribution packaging:** separate packaging and validation for each distribution, without maintaining separate application forks.
- **Shell:** application orchestration and the initial KDE-oriented user interface.

See [Architecture](docs/ARCHITECTURE.md) and [ADR-0001](docs/decisions/0001-platform-and-rendering.md).

## How we begin

1. Complete the [upstream audit milestone](docs/MILESTONES.md).
2. Map every upstream crate and module as REUSE, ADAPT, REPLACE, DROP, or INVESTIGATE.
3. Prove the shared crates can build on Linux.
4. Compare rendering approaches before committing to Qt Quick/QML or a Rust-native renderer.
5. Build the first KDE platform adapters behind explicit interfaces.
6. Add distribution packaging and other desktop integrations incrementally, when maintainers and test environments are available.

See the [roadmap](docs/ROADMAP.md) and [Fedora KDE development setup](docs/DEVELOPMENT.md).

## Upstream attribution

This is an adaptation effort based on [fursonek/smooth](https://github.com/fursonek/smooth). Verify repository and per-crate licenses before copying code. Preserve required notices and audit third-party dependencies. See [LICENSING.md](LICENSING.md).

## Contributors and AI-assisted development

Human maintainers own architecture and acceptance decisions. Community contributors may maintain distribution packages or desktop-environment adapters under the shared project architecture. AI assistants (including ChatGPT and Antigravity) may implement bounded tasks, but generated changes require review, tests, and reproducible validation. See [CONTRIBUTING.md](CONTRIBUTING.md).

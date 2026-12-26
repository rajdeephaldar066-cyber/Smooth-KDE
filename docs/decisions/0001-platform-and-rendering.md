# ADR-0001: Linux-first platform and rendering strategy

- **Status:** Proposed; implementation decision deferred.
- **Date:** 2026-12-26

## Context

Upstream Smooth is a Windows 11 shell built around Rust, Windows APIs, and Windows compositor-specific rendering. The project intends to become a community-driven Linux desktop experience, beginning with KDE Plasma.

Distribution support and desktop-environment support are separate concerns. Different distributions running KDE should share the same KDE integration backend; distribution-specific work should primarily cover packaging, dependencies, and validation. Other desktop environments may require different adapters and capabilities.

Fedora KDE on Wayland is the first development and validation target. Wayland restricts global input interception, unrestricted window enumeration/control, and arbitrary panel replacement.

## Decision

1. Adopt a **Linux-first architecture with KDE-first development**.
2. Treat Fedora KDE Plasma on Wayland as the initial supported baseline.
3. Keep shared crates independent of OS, desktop-environment, and GUI APIs.
4. Separate shared Linux services, desktop-specific adapters, rendering, shell orchestration, and distribution packaging.
5. Prefer standard Linux interfaces where suitable; isolate KDE/KWin-specific capabilities behind adapters.
6. Do not create separate application forks for each distribution.
7. Treat other distributions and desktop environments as future community-supported targets, requiring maintainers and reproducible testing before support is claimed.
8. Do not commit to Qt Quick or a Rust-native renderer until prototype comparison.
9. Plasma coexistence is the default; replacing its panel is not an initial requirement.

## Rendering candidates

### Qt Quick / QML

**Advantages:** mature scene graph, animation, accessibility, and strong KDE ecosystem alignment.

**Trade-offs:** introduces a Qt/QML frontend and Rust integration boundary; packaging and ownership need design.

### Rust-native rendering

**Advantages:** keeps more implementation in Rust and may reuse Rust-side state more directly.

**Trade-offs:** may require more work for accessibility, KDE integration, blur, window management, and desktop-specific behaviour.

## Consequences

- A short rendering spike is required before final selection.
- Platform APIs must be isolated behind interfaces.
- Some original Windows features will be redesigned or omitted.
- Generic Wayland or multi-desktop compatibility must not be claimed until tested on those environments.
- Community packaging contributions can expand distribution coverage without changing the initial KDE development target.

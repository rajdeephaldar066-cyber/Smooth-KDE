# ADR-0001: Linux platform and rendering strategy

- **Status:** Proposed; implementation decision deferred.
- **Date:** 2026-12-26

## Context

Upstream Smooth is a Windows 11 shell built around Rust, Windows APIs, and Windows compositor-specific rendering. A KDE port must retain reusable logic while replacing OS dependencies.

Fedora KDE on Wayland is the first target. Wayland restricts global input interception, unrestricted window enumeration/control, and arbitrary panel replacement.

## Decision

1. Preserve separation between shared logic, visual/animation primitives, rendering, platform services, and shell orchestration.
2. Keep shared crates independent of OS and GUI APIs.
3. Prefer supported KDE/Wayland interfaces and graceful capability detection.
4. Do not commit to Qt Quick or a Rust-native renderer until prototype comparison.
5. Plasma coexistence is the default; replacing its panel is not an initial requirement.

## Candidates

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
- Generic Wayland compatibility must not be claimed until tested on multiple compositors.

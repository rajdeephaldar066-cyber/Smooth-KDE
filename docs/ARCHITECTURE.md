# Architecture

## Objective

Build one Linux-first codebase with explicit boundaries between shared logic, rendering, desktop-environment integration, and distribution packaging.

**Initial implementation target: Fedora KDE Plasma on Wayland.** KDE is the first desktop integration, not the limit of the project's intended Linux scope. The application should complement Plasma rather than replace KWin or the desktop shell wholesale.

## Compatibility model

Treat these as separate dimensions:

- **Distribution:** Fedora, Arch Linux, Ubuntu/Debian, openSUSE, and others.
- **Desktop environment/compositor:** KDE Plasma/KWin first; other environments only when an integration is implemented and tested.

Different distributions running KDE should use the same KDE integration backend wherever possible. Distribution maintainers should primarily own packaging, dependency mapping, and validation—not long-lived application forks.

Do not claim support for a distribution or desktop environment until it has reproducible builds and a defined test baseline.

## Logical layers

### Shared Linux foundation

- `motion`: interruptible spring dynamics and animation state.
- `shapes`: geometry, colours, palettes, and visual primitives.
- `core`: settings, state machines, launcher/search logic, parsers, dates, and platform-independent behaviour.

These are **reuse candidates**, not approved copies. Audit their dependencies, tests, and licenses first. Shared crates must not depend on Win32, WinRT, Wayland, KWin, Qt, or any desktop API.

### Rendering and composition

The Linux implementation must replace Windows Direct2D, DirectComposition, DirectWrite, and Windows compositor-specific effects.

Candidates:

1. **Qt Quick / QML frontend**, with Rust core exposed through a narrow FFI or IPC boundary.
2. **Rust-native renderer**, using an appropriate GPU/windowing stack and explicit desktop integration.

Benchmark startup, idle CPU, memory, frame pacing, accessibility, blur/effects, HiDPI, multi-monitor behaviour, and packaging before choosing. See ADR-0001.

### Desktop-environment adapters

Keep desktop services behind interfaces. Prefer standard Linux interfaces when they provide the required capability; use environment-specific adapters when necessary.

Initial KDE/Wayland candidates:

- KWin-supported interfaces for window management.
- D-Bus for desktop services and MPRIS.
- XDG Desktop Portal for permission-mediated global shortcuts and capabilities.
- Freedesktop notification protocol.
- StatusNotifierItem where tray integration is needed.
- KDE clipboard facilities and supported Wayland protocols.
- PipeWire / WirePlumber for audio integration where required.
- `/proc`, `/sys`, and supported services for system information.

Future desktop integrations may implement the same internal interfaces for other environments. Do not build speculative adapters before there is a maintainer and a test environment.

Verify exact API availability on supported versions. Isolate undocumented or version-sensitive interfaces behind adapters.

### Distribution packaging

Keep packaging separate from the shared application core and desktop adapters.

- Initial build and packaging baseline: Fedora KDE.
- Future community-maintained packaging may include Arch, Debian/Ubuntu, and openSUSE.
- Share build instructions and dependency definitions where practical.
- Avoid distribution-specific source forks.

### Shell UI

Owns user-facing surfaces and coordinates shared state with platform services. It must not contain scattered low-level system calls.

## Wayland capability constraints

| Capability | Constraint / likely integration |
|---|---|
| Draw own windows | Supported through selected toolkit/backend |
| Global shortcuts | Portal permission or compositor-specific integration |
| Enumerate/control all windows | Restricted; investigate supported KWin interfaces |
| Replace Plasma panel | Not a normal app capability; consider Plasma widget integration |
| Notifications | D-Bus notification service |
| Media metadata/control | MPRIS where players expose it |
| Clipboard | Focus and protocol restrictions apply |
| Arbitrary global input hooks | Not generally available to ordinary apps |
| Multi-monitor UI | Supported, but output changes and scaling need explicit handling |

Never bypass Wayland security boundaries. Provide capability detection and graceful degradation.

## Dependency direction

Allowed:

- Shell -> shared core interfaces.
- Shell -> desktop service interfaces.
- KDE adapter -> KDE / Wayland / Linux APIs.
- Renderer -> shared visual/animation models.
- Packaging -> build outputs and declared dependencies.

Not allowed:

- Shared core -> OS APIs, desktop APIs, or GUI toolkit.
- Desktop adapter -> shell implementation details.
- UI -> unmanaged system calls scattered through components.
- Distribution-specific code paths in shared application logic without a demonstrated need.

## Proposed workspace shape

Do not lock this layout until the upstream audit is complete.

```text
crates/
  motion/          # shared animation model
  shapes/          # shared geometry and palette primitives
  core/            # platform-independent logic
  compose-linux/   # Linux rendering/composition backend
  platform-linux/  # shared Linux service abstractions
  platform-kde/    # initial KDE / KWin adapters
  shell/           # orchestration and UI
```

If Qt Quick is selected, the QML frontend may live separately. Do not force QML into a Rust-only abstraction if that increases complexity.

## Engineering constraints

- KDE Plasma is the first supported desktop target; avoid assuming all Wayland compositors expose identical features.
- Capability detection and graceful fallback are mandatory.
- Never hide or replace Plasma's panel by default.
- Consider fractional scaling and multi-monitor early.
- Prefer event-driven D-Bus/protocol updates over constant polling.
- Preserve low idle resource use and interruptible animations.
- Keep distribution packaging independent of desktop-environment implementation.

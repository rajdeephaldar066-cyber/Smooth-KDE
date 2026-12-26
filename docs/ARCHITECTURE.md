# Architecture

## Objective

Retain Smooth's separation of concerns while introducing a strict platform boundary. Shared crates must not depend on Win32, WinRT, Wayland, KWin, Qt, or any OS API.

Initial target: Fedora KDE Plasma on Wayland. The application should integrate with Plasma rather than replace KWin or the desktop shell wholesale.

## Logical layers

### Shared Rust foundation

- `motion`: interruptible spring dynamics and animation state.
- `shapes`: geometry, colours, palettes, and visual primitives.
- `core`: settings, state machines, launcher/search logic, parsers, dates, and platform-independent behaviour.

These are **reuse candidates**, not approved copies. Audit their dependencies, tests, and licenses first.

### Rendering and composition

The Linux implementation must replace Windows Direct2D, DirectComposition, DirectWrite, and Windows compositor-specific effects.

Candidates:

1. **Qt Quick / QML frontend**, with Rust core exposed through a narrow FFI or IPC boundary.
2. **Rust-native renderer**, using an appropriate GPU/windowing stack and explicit KDE integration.

Benchmark startup, idle CPU, memory, frame pacing, accessibility, blur/effects, HiDPI, multi-monitor behaviour, and packaging before choosing. See ADR-0001.

### Platform adapters

Keep OS services behind interfaces. Candidate integrations:

- KWin-supported interfaces for window management.
- D-Bus for desktop services and MPRIS.
- XDG Desktop Portal for permission-mediated global shortcuts and capabilities.
- Freedesktop notification protocol.
- StatusNotifierItem where tray integration is needed.
- KDE clipboard facilities and supported Wayland protocols.
- PipeWire / WirePlumber for audio integration where required.
- `/proc`, `/sys`, and supported services for system information.

Verify exact API availability on the supported Fedora and Plasma versions. Isolate undocumented or version-sensitive interfaces behind adapters.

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
- Shell -> platform service interfaces.
- Linux platform adapter -> Linux APIs.
- Renderer -> shared visual/animation models.

Not allowed:
- Shared core -> OS APIs or GUI toolkit.
- Platform adapter -> shell implementation details.
- UI -> unmanaged system calls scattered through components.

## Proposed workspace shape

Do not lock this layout until the upstream audit is complete.

```text
crates/
  motion/          # shared animation model
  shapes/          # shared geometry and palette primitives
  core/            # platform-independent logic
  compose-linux/   # Linux rendering/composition backend
  platform-linux/  # KDE / Wayland / D-Bus adapters
  shell/           # orchestration and UI
```

If Qt Quick is selected, the QML frontend may live separately. Do not force QML into a Rust-only abstraction if that increases complexity.

## Engineering constraints

- No assumption that all Wayland compositors expose identical features.
- Capability detection and graceful fallback are mandatory.
- Never hide or replace Plasma's panel by default.
- Consider fractional scaling and multi-monitor early.
- Prefer event-driven D-Bus/protocol updates over constant polling.
- Preserve low idle resource use and interruptible animations.

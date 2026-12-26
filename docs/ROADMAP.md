# Roadmap

Statuses: PLANNED / IN PROGRESS / BLOCKED / DONE.

## Phase 0 — Upstream audit (PLANNED)

- [ ] Record upstream commit SHA and audit date.
- [ ] Map workspace crates, modules, features, and build scripts.
- [ ] Identify Windows-only dependencies and APIs.
- [ ] Audit per-crate licenses and third-party notices.
- [ ] Classify reusable and replaceable code.
- [ ] Record upstream tests and build status.
- [ ] Produce module-by-module porting table.

**Exit:** reviewed audit report and agreed Linux-first architecture.

## Phase 1 — Linux portability foundation (PLANNED)

- [ ] Separate target-specific Cargo dependencies.
- [ ] Keep shared crates free of OS and desktop-environment APIs.
- [ ] Add Fedora KDE CI for shared crates.
- [ ] Build workspace/shared crates on Linux.
- [ ] Add dependency-boundary checks where practical.

**Exit:** reproducible Fedora build and passing shared-crate tests.

## Phase 2 — Rendering technology spike (PLANNED)

- [ ] Prototype Qt Quick integration.
- [ ] Assess a Rust-native alternative.
- [ ] Compare performance and KDE integration.
- [ ] Test animation continuity, HiDPI, fractional scaling, multi-monitor.
- [ ] Select renderer through an ADR.

**Exit:** measured prototype and documented decision.

## Phase 3 — Initial KDE platform services (PLANNED)

- [ ] D-Bus abstraction.
- [ ] MPRIS media controls.
- [ ] Notifications.
- [ ] Global shortcuts via supported portal/KWin integration.
- [ ] KWin window-management capability spike.
- [ ] Clipboard integration.
- [ ] System monitoring.
- [ ] Capability detection and graceful fallbacks.

**Exit:** reproducible tests for the supported KDE/Wayland baseline.

## Phase 4 — First usable KDE shell (PLANNED)

- [ ] Main surface and settings.
- [ ] Application launcher.
- [ ] Floating dock/panel concept that coexists with Plasma.
- [ ] Quick control centre.
- [ ] Media and notification surfaces.
- [ ] Keyboard navigation and accessibility.
- [ ] Theme and animation controls.

**Exit:** daily-usable KDE alpha without replacing Plasma.

## Phase 5 — Fedora hardening and first release (PLANNED)

- [ ] Multi-monitor and hotplug testing.
- [ ] Sleep/resume and session restart.
- [ ] Crash recovery and safe shutdown.
- [ ] Idle CPU, memory, and frame-pacing benchmarks.
- [ ] Fedora packaging.
- [ ] Documentation and release process.

**Exit:** reproducible Fedora KDE release candidate.

## Phase 6 — Community expansion (FUTURE)

- [ ] Define a documented packaging-maintainer process.
- [ ] Accept and validate community-maintained packages for additional distributions.
- [ ] Add desktop-environment adapters only when there is an active maintainer and test environment.
- [ ] Establish compatibility matrices and release qualification.

Potential distribution packaging targets include Arch Linux, Debian/Ubuntu, and openSUSE. Potential desktop targets may include GNOME and others. These are future community goals, not current support claims.

**Exit:** each added target has a named maintainer, reproducible build instructions, and passing release checks.

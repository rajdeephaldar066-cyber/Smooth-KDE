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

**Exit:** reviewed audit report and agreed target architecture.

## Phase 1 — Linux portability foundation (PLANNED)

- [ ] Separate target-specific Cargo dependencies.
- [ ] Keep shared crates free of OS APIs.
- [ ] Add Fedora CI for shared crates.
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

## Phase 3 — KDE platform services (PLANNED)

- [ ] D-Bus abstraction.
- [ ] MPRIS media controls.
- [ ] Notifications.
- [ ] Global shortcuts via supported portal/KWin integration.
- [ ] KWin window-management capability spike.
- [ ] Clipboard integration.
- [ ] System monitoring.
- [ ] Capability detection and graceful fallbacks.

**Exit:** reproducible tests for supported services.

## Phase 4 — First usable shell (PLANNED)

- [ ] Main surface and settings.
- [ ] Application launcher.
- [ ] Floating dock/panel concept that coexists with Plasma.
- [ ] Quick control centre.
- [ ] Media and notification surfaces.
- [ ] Keyboard navigation and accessibility.
- [ ] Theme and animation controls.

**Exit:** daily-usable alpha without replacing Plasma.

## Phase 5 — Hardening and release (PLANNED)

- [ ] Multi-monitor and hotplug testing.
- [ ] Sleep/resume and session restart.
- [ ] Crash recovery and safe shutdown.
- [ ] Idle CPU, memory, and frame-pacing benchmarks.
- [ ] Fedora packaging.
- [ ] Documentation and release process.

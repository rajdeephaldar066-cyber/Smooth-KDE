# First milestone: establish the facts

The first milestone is an architecture audit, not UI implementation.

## M0.1 — Capture upstream baseline

- Record upstream URL and exact commit SHA.
- Record Rust toolchain and target assumptions.
- List workspace members and build scripts.
- Record repository and per-crate license metadata.

## M0.2 — Classify source modules

For each module choose:

- `REUSE`: platform-independent and license-compatible.
- `ADAPT`: reusable logic with platform-specific edges.
- `REPLACE`: Windows-specific implementation.
- `DROP`: not appropriate for KDE.
- `INVESTIGATE`: insufficient evidence.

Include rationale and source paths for every classification.

## M0.3 — Dependency and API map

Identify Windows crates/APIs, compositor/rendering dependencies, global keyboard hooks, window enumeration, taskbar manipulation, tray, media, clipboard, notifications, networking, power, and system metrics APIs.

## M0.4 — Linux portability experiment

Create a branch that:
- Uses Cargo target-specific dependencies.
- Builds only genuinely portable shared crates.
- Does not create fake Linux implementations for Windows-only features.
- Adds CI for the supported Fedora target.

## Definition of done

- [ ] Audit report committed under `docs/audit/`.
- [ ] Architecture decision reviewed.
- [ ] Linux build command documented and reproducible.
- [ ] No placeholder is presented as a completed feature.

## Initial upstream inspection commands

```bash
git clone https://github.com/fursonek/smooth.git upstream-smooth
cd upstream-smooth

git rev-parse HEAD
rustc --version
cargo --version
cargo metadata --format-version 1 --no-deps > cargo-metadata.json
cargo tree > dependency-tree.txt
```

Inspect workspace manifests, crate manifests, build scripts, and imports of `windows`, `windows-core`, `windows-numerics`, `windows-sys`, `windows-collections`, Win32, and WinRT APIs.

Keep the upstream clone read-only. Do port work in Smooth KDE.

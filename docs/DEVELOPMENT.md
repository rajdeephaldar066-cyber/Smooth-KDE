# Fedora development setup

## Initial target

Fedora KDE Plasma on Wayland. Record Fedora, Plasma, Qt, Rust, and kernel versions in bug reports and test notes.

## Baseline tools

```bash
sudo dnf install git rustup gcc gcc-c++ cmake pkgconf-pkg-config \
  wayland-devel wayland-protocols-devel dbus-devel
```

The exact packages depend on the renderer selected later. Do not install a large Qt or GPU toolchain until the rendering decision is made.

Install stable Rust:

```bash
rustup toolchain install stable
rustup default stable
rustup component add rustfmt clippy
```

## Diagnostics

```bash
cat /etc/fedora-release
echo "$XDG_SESSION_TYPE"
echo "$XDG_CURRENT_DESKTOP"
plasmashell --version
rustc --version
cargo --version
```

The primary test session should report `wayland`.

## Development rules

- Keep upstream source untouched as a reference.
- Use small feature branches and focused commits.
- Run `cargo fmt --check`, `cargo clippy`, and relevant tests.
- Include exact reproduction steps for desktop integration bugs.
- Test with Plasma's own panel enabled.
- Test idle behaviour as well as active animation.
- Never claim Wayland support based only on an X11 test.

## Performance baseline

Measure idle CPU, resident memory, startup time, animation frame pacing, GPU activity where observable, battery behaviour, and multi-monitor/fractional-scaling behaviour.

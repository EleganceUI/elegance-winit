# eleganceui-winit

A fork of [winit](https://github.com/rust-windowing/winit) 0.30.13 for the [Elegance](https://github.com/EleganceUI) UI framework, published on crates.io as `eleganceui-winit` (this repository is `elegance-winit`). **Not affiliated with the winit project.** The library is still named `winit` (`use winit::...`), so it replaces winit in a dependency list:

```toml
winit = { package = "eleganceui-winit", version = "0.30" }
```

Do not depend on both `winit` and `eleganceui-winit` in one build: they would be two different crates with the same library name.

Changes on top of the unchanged 0.30.13 (each is a commit of its own, `git log`):

- Wayland: a window can be an `xdg_popup` of another (`WindowAttributesExtWayland::with_popup`, `WindowExtWayland::set_popup_rect`, `supports_popups`).
- Wayland: files dropped on a window are delivered through `wl_data_device`.
- X11: `_NET_WM_SYNC_REQUEST` is handled, and the application acknowledges with `WindowExtX11::ack_sync_request` when it has drawn.
- X11: `xinput2_touch` does not synthesize `WindowEvent::CursorMoved` alongside touch events.
- Windows: `WindowExtWindows::is_in_size_move`.
- Windows: touch-emulated mouse messages are filtered via `GetMessageExtraInfo()`, `WM_POINTER*` focuses on `PT_TOUCH` so pen falls through, and `POINTER_FLAG_CANCELED` / touch `WM_POINTERCAPTURECHANGED` emit `TouchPhase::Cancelled`.

The crate version follows its own numbering: `0.30.13` is winit 0.30.13 plus these changes, and later releases of this fork bump the patch number whether or not winit has released that version. Check the branch for the winit version it is based on.

Licence: Apache-2.0, as winit; the `LICENSE` file and the copyright of the winit contributors are kept. The rest of this file is winit's own README, without its badges and install line.

---

## winit - Cross-platform window creation and management in Rust

## [Documentation](https://docs.rs/eleganceui-winit)

For features _within_ the scope of winit, see [FEATURES.md](FEATURES.md).

For features _outside_ the scope of winit, see [Are we GUI Yet?](https://areweguiyet.com/) and [Are we game yet?](https://arewegameyet.rs/), depending on what kind of project you're looking to do.

## Contact Us

Join us in our [![Matrix](https://img.shields.io/badge/Matrix-%23rust--windowing%3Amatrix.org-blueviolet.svg)](https://matrix.to/#/#rust-windowing:matrix.org) room.

The maintainers have a meeting every friday at UTC 15. The meeting notes can be found [here](https://hackmd.io/@winit-meetings).

## Usage

Winit is a window creation and management library. It can create windows and lets you handle
events (for example: the window being resized, a key being pressed, a mouse movement, etc.)
produced by the window.

Winit is designed to be a low-level brick in a hierarchy of libraries. Consequently, in order to
show something on the window you need to use the platform-specific getters provided by winit, or
another library.

## CONTRIBUTING

For contributing guidelines see [CONTRIBUTING.md](https://github.com/rust-windowing/winit/blob/master/CONTRIBUTING.md) of winit.

## MSRV Policy

This crate's Minimum Supported Rust Version (MSRV) is **1.70**. Changes to
the MSRV will be accompanied by a minor version bump.

As a **tentative** policy, the upper bound of the MSRV is given by the following
formula:

```
min(sid, stable - 3)
```

Where `sid` is the current version of `rustc` provided by [Debian Sid], and
`stable` is the latest stable version of Rust. This bound may be broken in case of a major ecosystem shift or a security vulnerability.

[Debian Sid]: https://packages.debian.org/sid/rustc

The exception is for the Android platform, where a higher Rust version
must be used for certain Android features. In this case, the MSRV will be
capped at the latest stable version of Rust minus three. This inconsistency is
not reflected in Cargo metadata, as it is not powerful enough to expose this
restriction.

All crates in the [`rust-windowing`] organizations have the
same MSRV policy.

[`rust-windowing`]: https://github.com/rust-windowing

### Platform-specific usage

Check out the [`winit::platform`](https://rust-windowing.github.io/winit/winit/platform/index.html) module for platform-specific usage.

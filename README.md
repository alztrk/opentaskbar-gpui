# gpui 0.2.2 fork for OpenTaskbar

This repository contains the `gpui` 0.2.2 crate source from crates.io, published by the Zed project, with one manifest-only change for OpenTaskbar.

## Change

`image` is pinned to its default feature set minus the AVIF encoder:

- `default-features = false`
- explicit features: `rayon`, `bmp`, `dds`, `exr`, `ff`, `gif`, `hdr`, `ico`, `jpeg`, `png`, `pnm`, `qoi`, `tga`, `tiff`, `webp`

This matches Zed's upstream change in `zed-industries/zed#60897`. It removes the unused `rav1e` and `ravif` encoder dependency while keeping every other image format and all runtime behavior unchanged. AVIF decoding was never enabled (it requires the separate non-default `avif-native` feature), so no supported behavior is lost.

No Rust source is modified.

## Upstream

- Crate: `gpui` 0.2.2
- Upstream repository: <https://github.com/zed-industries/zed>
- License: Apache-2.0, see `LICENSE-APACHE`

OpenTaskbar consumes this fork through a pinned `[patch.crates-io]` git revision.

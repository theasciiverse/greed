# Asciiverse changes

Greed's source is ESR's, unchanged; only the build differs.

- Windows ARM64 (aarch64-pc-windows-msvc, 5.2-av.2): built natively on a
  windows-11-arm runner beside the x64 build (Rust 1.93.1 installed with
  rustup-init when the image has none). No source change.
- macOS archives in 5.2-av.2 are carried over unchanged from 5.2-av.1 (Mac
  runners oversubscribed; no Mac-side change).

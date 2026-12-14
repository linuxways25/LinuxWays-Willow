Willow v0.3.0
Small Footprint. Extraordinary Power.

Willow is a lightweight, GPU-accelerated, Rust-native terminal emulator engineered by LinuxWays for LinuxWays Core OS and all major Linux distributions.

What's New in v0.3.0
True Soft-Wrap Line Reflow: Logical lines unwrap and re-wrap seamlessly on window/pane resize.
GPU-Rendered UI: Top tab bar, split-pane borders (#38BDF8 active / #1E293B inactive), interactive search overlay (Ctrl+Shift+F), and match highlighting (#86EFAC).
Developer Productivity: Vertical/horizontal splits (Ctrl+Shift+D / Ctrl+Shift+E), pane cycling, session layout save/restore, Ctrl++/-/0 font zoom, Ctrl+Click URL opening, and OSC 133 prompt jumping (Ctrl+Shift+Up/Down).
Protocol Depth: SGR mouse reporting (?1006h), Kitty keyboard protocol (CSI u), chunked Kitty Graphics, and a Sixel (DCS ... q) state-machine decoder.
Hardening: cargo-fuzz target for willow-parser, expanded conformance tests, and strict deny.toml license/advisory checks.
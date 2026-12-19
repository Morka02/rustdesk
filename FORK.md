# About this fork

Based on [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0).

Goal: keep RustDesk's engine (networking, codecs, input injection) and replace
its controls and UI so remote control works the way AnyDesk does.

- Builds run on GitHub Actions runners.
- Testing: both the controlling and the controlled side run on one PC.

## Builds

One workflow, `windows.yml`: a single Windows runner builds the pure-Rust (Sciter UI, no Flutter) app and uploads `rustdesk.exe` as an artifact.

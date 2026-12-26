---
name: rust
description: Sean Kelleher's rules for command-line tools written in Rust, covering source layout, errors, tests and code style. Use before writing, changing or reviewing Rust code.
---

# Rust

Read these before you start, and follow them. The paths are relative to the
directory of this skill.

- [`docs/rust.md`](../../docs/rust.md): source layout, errors and tests
- [`docs/code_style.md`](../../docs/code_style.md): style in every language
- [`docs/rust_style.md`](../../docs/rust_style.md): style in Rust

Don't run `rustfmt` or `cargo fmt`, because they undo the style rules. The
linters don't check all of these rules, so check your changes against
`docs/rust_style.md` before you open a PR.

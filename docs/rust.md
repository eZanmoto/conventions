Rust Tools
==========

About
-----

This document describes how command-line tools are written in Rust. It builds on
the rules in [`projects.md`](projects.md). Code style is covered in
[`code_style.md`](code_style.md) and [`rust_style.md`](rust_style.md).

Source layout
-------------

* `main.rs` reads the arguments, calls the right module, prints errors, and sets
  the exit code. Anything else is moved to another module.
* Each command or stage has its own module, e.g. `init.rs` and `rebuild.rs`, or
  `lexer` and `eval`.
* Helper modules are named for what they contain, e.g. `canon_path.rs` or
  `trie.rs`. Names like `utils.rs` aren't used.
* A module becomes a directory with a `mod.rs` once it needs several files.

Errors
------

Errors are defined using [SNAFU](https://crates.io/crates/snafu). Each part of
the program has its own error type, which is an `enum` that derives `Snafu` and
whose name ends with `Error`.

There are two kinds of error variant:

* A "failed operation" error contains a nested error. Its name ends with
  `Failed`, and the nested error is the first field.
* A "root" error is any other variant. It's named for the problem.

For example:

    enum InstallError {
        ReadStateFileFailed{source: IoError, path: PathBuf},
        NoDepsFileFound,
    }

`.context()` is used to wrap errors, and adds the details that are needed to
understand what failed, such as the path of a file:

    fs::read_to_string(&path)
        .context(ReadStateFileFailed{path: path.clone()})?;

Types that only have root errors also derive `Snafu`, so that they can be nested
in other errors.

Errors are only turned into text for the user at the top level, in `main.rs` or
in a module beside it. `.expect()` is only used in tests.

Tests
-----

Tools are tested from the outside by default: a test runs the program and checks
its output and exit code. These tests don't depend on how the program is
implemented, so they stay the same when it's refactored.

* If a test is only input and output, then it's defined in a text file in
  `tests/stdout/`, and `build.rs` generates the Rust test for it. See
  [Ash](https://github.com/eZanmoto/ash/tree/main/tests/stdout) for an example.
* If a test needs setup, such as files or Docker, then it's written in Rust in
  `tests/cli/`. See
  [Dock](https://github.com/eZanmoto/dock/tree/main/tests/cli) for an example.

Tests are only added to `src/` for self-contained data structures and parsers.

Checks
------

* `check_style` checks the length of lines, and checks comments using
  [`comment_style`](https://github.com/eZanmoto/comment_style).
* `check_lint` runs Clippy, with `clippy::pedantic`, `clippy::cargo` and all
  warnings denied. Individual lints are allowed in the `Justfile`.
* `check_unit` runs `cargo test`.

These don't cover all of the rules in [`rust_style.md`](rust_style.md), so
Claude checks its changes against that document before opening a PR.

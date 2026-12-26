Code Style
==========

About
-----

This document describes the style of code in every language. It's based on the
[Trustap Code
Style](https://trustap.atlassian.net/wiki/spaces/ENGINEERING/pages/427950081/Trustap+Code+Style),
which is the main reference for code style in all projects. That page also has
the full reasons for these rules, further examples, and the rules for Go.

If something isn't covered here, then follow that page. The rules for a specific
language are in [`rust_style.md`](rust_style.md) and [`vue.md`](vue.md), and
come before the rules here where they differ. For Go, follow the "Guidelines for
Go Code" section of the page.

Golden rule
-----------

Stay consistent with the codebase that's being changed, even where it doesn't
follow these rules. A codebase is brought in line with the rules in its own PR,
not as part of other changes.

Clean code
----------

*Clean Code* by Robert C. Martin is also used as a reference, though not all of
its rules are adopted. The most important parts are:

* Chapter 2, "Meaningful Names"
* Chapter 3, "Functions", particularly that functions do one thing, work at one
  level of abstraction, and don't have side effects
* Chapter 4, "Comments", particularly that comments don't make up for bad code
* Chapter 7, "Error Handling", particularly "Don't Return Null" and "Don't Pass
  Null"

Names
-----

### Prefer underscores to hyphens

Use underscores instead of hyphens in names of all kinds, including:

* files and directories,
* repositories and branches,
* URLs,
* error codes, and the fields and values of APIs and configuration, and
* variables, in languages that use `snake_case`.

For example, use `user_not_found` instead of `user-not-found`, and
`build_release.sh` instead of `build-release.sh`.

The reasons for this are:

* Tools tend to treat `user_not_found` as one word, but `user-not-found` as
  three. This makes names with underscores easier to search for, select and
  auto-complete.
* Hyphens aren't allowed in identifiers in most languages. For example,
  JavaScript can access `response.access_token`, but needs
  `response['access-token']`.

Hyphens are only used where something outside the project decides the name or
doesn't allow underscores, such as `package-lock.json`, command-line flags like
`--dry-run`, HTTP headers, CSS properties and domain names.

### Events

The names of broadcast events are in the past tense, and end with the past
participle, e.g. `user_paid` or `listing_enabled`.

### Units

Include the unit in a name when the type doesn't show it, e.g.
`timeout_seconds` or `body_weight_kg`.

### Parsing and rendering

When parsing, the input is called `raw_x` and the output is called `x`. When
rendering, the input is called `x` and the output is called `rendered_x`. For
example:

    let id = parse_id(raw_id)?;
    let rendered_id = render_id(&id);

### Conversions

Functions that convert between representations are named
`<model>_<source>_to_<target>`, e.g. `user_internal_to_external`. Short names
like `to_external` are avoided because they don't show what the input is.

### Delegated functions

A function that was split from a specific caller, and that isn't meant to be
reused, starts with `handle_`.

Comments
--------

* Use proper grammar and full sentences.
* Use line comments instead of multi-line comments, in languages that have both.
* Put comments on their own line, not at the end of a line of code.
* Use Markdown, e.g. put names from the code in backticks.
* Start each line of a comment with exactly one space.

[`comment_style`](https://github.com/eZanmoto/comment_style) checks most of
these.

Formatting
----------

If a project uses an automatic formatter, such as Prettier, then the formatter
decides. Otherwise:

* Don't leave a blank line at the start or end of a block.
* If a list of parameters, arguments or fields is split over several lines, then
  put each item, and each delimiter, on its own line.

For example, don't do either of the following:

    f(a, b,
        c, d)

    f(
        a, b,
        c, d,
    )

Do either of the following:

    f(a, b, c, d)

    f(
        a,
        b,
        c,
        d,
    )

Debugging code
--------------

Don't leave debugging code, such as extra print statements, in finished code.
If information was needed to find a bug, then add it to the logs or to the
context of an error, because it's likely to be needed again.

Shell
-----

These rules also apply to shell code in other files, such as Dockerfiles.

* Scripts don't start with a shebang line. They're run using a shell directly,
  e.g. `bash scripts/build_release.sh`.
* Use `$(...)` instead of backticks.
* Quote all substitutions, unless they're meant to be split or expanded.
* Use the long form of arguments, e.g. `--silent` instead of `-s`.
* Put a command and its subcommands on one line, and then each argument on its
  own line. Commands with a single argument can stay on one line.
* Indent arguments by one level, or by two levels if the command is part of a
  chain.

Scripts start with the following layout:

    # `$0 <first_param> <second_param>` does this and that with `first_param`
    # and `second_param`.

    set -o errexit

    if [ $# -ne 2 ] ; then
        echo "usage: $0 <first_param> <second_param>" >&2
        exit 1
    fi

    first_param="$1"
    second_param="$2"

Commands are laid out as follows:

    curl \
        --fail \
        --show-error \
        --silent \
        --location \
        'https://example.com'

    swagger generate client \
            --spec 'swagger.yaml' \
            --name 'example' \
        || cat \
            swagger.log

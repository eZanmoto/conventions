Projects
========

About
-----

This document describes what every project has in common, regardless of its
language. See [`rust.md`](rust.md) and [`vue.md`](vue.md) for the rules that are
specific to those kinds of project, and [`code_style.md`](code_style.md) for how
code is written.

Files
-----

Every project contains the following:

* `README.md`
* `AGENTS.md`, and `CLAUDE.md` as a symbolic link to it
* `build.Dockerfile`
* `dock.yaml`
* `Justfile`
* `.gitignore`
* `docs/`

Public projects also contain `LICENCE`, which is the MIT licence, and start each
code file with a copyright header:

    # Copyright 2026 Sean Kelleher. All rights reserved.
    # Use of this source code is governed by an MIT
    # licence that can be found in the LICENCE file.

### `README.md`

The README uses the following sections, in this order. Sections that would be
empty are left out.

* About
* Overview
* Installation
* Usage
* Development

### `AGENTS.md`

`AGENTS.md` starts with a link to this project and the command that runs the
checks, followed by the rules that only apply to that project. Shared rules
aren't copied into it.

`CLAUDE.md` is committed as a symbolic link to `AGENTS.md`. Both need to be
committed in order to be seen by cloud sessions, so neither should be ignored by
a global Git configuration.

Build environment
-----------------

`build.Dockerfile` defines the tools that are needed to build and check the
project, and `dock.yaml` defines how
[Dock](https://github.com/eZanmoto/dock) runs it.

Older projects run `build.Dockerfile` using `scripts/with_build_env.sh`. This is
deprecated, but is still supported: new projects always use Dock, and existing
projects are migrated to it.

### Dockerfiles

Each Dockerfile defines one image; multi-stage builds aren't used. The exception
is an extra `FROM <image> AS <alias>`, without instructions of its own, that's
used as an alias for an image that files are copied from. Such a section is
introduced by this comment:

    # This section defines aliases for other images that we copy files from,
    # otherwise we don't use multi-stage builds in order to keep Dockerfiles
    # simple (i.e. one image per Dockerfile).

### Versions of dependencies

All dependencies are pinned to an exact version. This includes libraries, base
images, and the tools that are installed in `build.Dockerfile`. Lock files are
committed.

Upgrades are done by hand, in a branch that starts with `refactor_upgrade_`.

Checks
------

Every project has a `Justfile` with the following recipes:

* `check`: Runs all of the recipes below.
* `check_style`: Checks for style issues.
* `check_lint`: Checks for semantic issues.
* `check_unit`: Runs the tests.

If the language has its own way of defining commands, such as the scripts in
`package.json`, then the recipes call those.

GitHub Actions runs `just check` for every PR and for `main`. It does this using
Dock, so that the checks run in the environment defined by `build.Dockerfile`,
in the same way as they're run locally:

    dock run-in build: just check

The environment is called `build` in `dock.yaml`.

Decisions
---------

The reason for a change is recorded in the description of its commit; see
"Description" in [`git.md`](git.md). `docs/decisions.md` is for choices that
someone is likely to question later, such as why a part of the design is
unusual. Most changes don't need an entry.

Versions
--------

Tools that people install have a version, which follows [Semantic
Versioning](https://semver.org/). Web apps don't have a version, because only
the deployed version exists.

The version is raised in the same commit as the change that requires it:

* MAJOR: Something that users rely on is changed or removed, e.g. a command-line
  argument.
* MINOR: A feature is added.
* PATCH: The program changes in a way that doesn't affect the above, e.g. a bug
  is fixed or a dependency is upgraded.

The version isn't raised if the program doesn't change, e.g. when only tests or
documentation are updated.

Before 1.0.0, MINOR is raised instead of MAJOR. A project becomes 1.0.0 when its
owner decides that others can rely on it.

### Releases

The project's owner decides when to release a version, by tagging a commit on
`main`. The tag is the version by itself, e.g. `0.37.0`, without a leading `v`.
A GitHub workflow then builds the release and attaches its files.

Migrating projects
------------------

New projects follow these rules from the start. When an existing project doesn't
follow them, a TODO is created for migrating it, instead of mixing the migration
with other work. The old setup is supported until then.

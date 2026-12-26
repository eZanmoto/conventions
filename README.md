Conventions
===========

About
-----

This project contains the conventions that I use for my projects. They're
written for people and for AI tools, and are also packaged as skills for
[Claude Code](https://claude.com/claude-code).

Overview
--------

* [Git](docs/git.md): Commits, branches, pull requests and merging
* [Projects](docs/projects.md): What every project has in common
* [Code style](docs/code_style.md): Names, comments, formatting and shell code
* [Rust tools](docs/rust.md): Source layout, errors and tests
* [Rust code style](docs/rust_style.md): How Rust code is formatted
* [Vue web apps](docs/vue.md): Tools, source layout, components and style

Installation
------------

The conventions can be read without installing anything. To add the skills to
Claude Code, run the following in it:

    /plugin marketplace add eZanmoto/conventions
    /plugin install conventions@ezanmoto

Usage
-----

Projects refer to the conventions from their `AGENTS.md`; see "`AGENTS.md`" in
[`docs/projects.md`](docs/projects.md).

Once the plugin is installed, Claude Code uses the following skills when they're
relevant:

* `conventions:git`
* `conventions:projects`
* `conventions:style`
* `conventions:rust`
* `conventions:vue`

Development
-----------

The rules are in `docs/`. The skills in `skills/` refer to these documents, so
rules only need to be changed in one place.

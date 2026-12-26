Git
===

About
-----

This document describes how Git and GitHub are used across projects: commits,
branches, pull requests (PRs) and merging.

Commits
-------

### Subject

The first line of a commit message:

* is at most 50 characters long,
* is written as an instruction, e.g. "Add", "Correct" or "Rename",
* starts with a capital letter,
* doesn't end with a full stop,
* puts names from the code in backticks, and
* doesn't have a type prefix, such as `feat:`; the name of the branch already
  carries the type.

For example:

    Add `clean` subcommand
    Show path to type mismatch in equality error
    Move `docker` items into their own module

### Description

A description is only added when the reason for a change isn't clear from its
diff, for example:

* the cause of a bug,
* the reason for choosing one tool or approach over another, or
* why something was removed or left undone.

The description is separated from the subject by a blank line, is wrapped at 72
characters, and explains what was changed and why, rather than how. For
example:

    Don't duplicate FD ownership

    Using `File::from_raw_fd` resulted in two references to the same FD, and
    when both references attempted to close the FD as a result of dropping
    out of scope, an I/O panic was raised.

Choices that are likely to be questioned later also belong in
`docs/decisions.md`; see "Decisions" in [`projects.md`](projects.md).

### Scope

Each commit is one logical change. Renames, moves and clean-up are separate
commits that come before the change that they prepare for.

All of the project's checks pass at every commit, so that any commit can be
tested or reverted by itself.

Tests and documentation can be separate commits from the change that they belong
to if they're in the same PR. If a PR has only one commit, or a change is
committed directly to `main`, then its tests and documentation are part of that
commit.

### Commits by Claude

Commits made by Claude have Claude as the author and end with a
`Co-Authored-By` line. They don't include a link to the Claude session.

Branches
--------

### When to use a branch

The project's owner can commit directly to `main` when each commit is complete
by itself. Work that needs several commits to make sense gets a branch.

Claude always uses a branch and a PR, even for small changes, and even if
GitHub would allow it to push to `main`. The one exception is the first commit
of an empty repository, because a PR needs a branch to target.

### Names

Branches are named using `snake_case`, and start with the intent of the branch:

* `feat_`: Changes what users of the project can do or see, whether by adding,
  changing or removing something.
* `fix_`: Corrects a single bug.
* `refactor_`: Everything else, including documentation, tests and upgrades.

For example, `feat_init_subcommand`, `fix_terminal_sizing` and
`refactor_upgrade_dependencies`.

A branch has one intent. Work with several intents is split into several
branches.

If the environment assigns a branch name that doesn't follow these rules, then
Claude points this out.

### Tests in `refactor_` branches

A refactor doesn't change behaviour, and the existing tests are the proof of
that. As such, in a `refactor_` branch:

* Tests can be moved, renamed and added.
* What an existing test expects can't change, unless the cause is outside the
  project, e.g. a new version of a tool prints different output. A change like
  this gets its own commit.

If the change itself requires a different expectation, then it belongs in a
`feat_` or `fix_` branch.

Pull requests
-------------

### Scope

PRs are small and focused. In particular, features and refactorings aren't mixed
in the same PR.

Large changes are ideally split into a sequence of PRs, where each one can be
merged before the ones that follow it. If the work is too complex to split, then
one PR with well-ordered commits is sufficient.

### Dependent PRs

A PR that depends on another PR targets the branch of that PR, instead of
`main`. When the first PR is merged and its branch is deleted, GitHub retargets
the dependent PR to the branch that the first PR was merged into.

The order of PRs isn't put in their titles, e.g. "part 2 of 5".

### Titles

The title of a PR follows the same rules as the subject of a commit.

### Descriptions

A PR is described in the same way as a good commit: a short paragraph on what
changes and why. A list is only used if there are several separate points, and
headings aren't used. Anything that must be done before merging is also
mentioned, such as applying a database migration.

### Before opening a PR

The author reviews their own changes first. Claude checks the following before
it opens a PR:

* The branch has one intent, and its name matches it.
* Functional and non-functional changes are separate.
* The change could not reasonably be split into smaller PRs.
* The project's checks pass at every commit.
* The design fits the rest of the project.
* The change does what its users need, and any UI changes have been looked at.
* Anything that runs in parallel is safe.
* The code isn't more complex than it needs to be, and doesn't prepare for needs
  that don't exist yet.
* There are appropriate, well-designed tests.
* Names are clear, and comments mostly explain why instead of what.
* The documentation is up to date.
* The code follows [`code_style.md`](code_style.md) and the style of its
  language.

### Proofs of concept

A proof of concept is opened as a draft PR, and is never merged. It only needs
to be complete enough to show the idea. Once the idea is accepted, the work is
split into PRs that follow the rules above.

Merging
-------

PRs are always merged with a merge commit, even if they contain a single commit,
so that the whole merge can be undone. PRs aren't squashed or rebased.

A branch doesn't need to be up to date with `main` before it's merged. If there
are conflicts, `main` is merged into the branch, and any errors are fixed on the
branch. An accurate history is more important than a flat one.

Repository settings
-------------------

Repositories on GitHub are configured as follows:

* Only merge commits are allowed for PRs.
* Head branches are automatically deleted after merging.
* PRs can't be merged into `main` until the checks pass. The project's owner can
  bypass this.
* `main` can't be force-pushed.

GitHub may not offer branch protection for private repositories, depending on
the plan. The rules still apply where they can't be enforced.

Sources
-------

These rules are based on the following:

* [Trustap Git Guidelines](https://trustap.atlassian.net/wiki/spaces/ENGINEERING/pages/1181745156/Git+Guidelines)
* [How to Write a Git Commit Message](https://cbea.ms/git-commit/)
* [How to Make Your Code Reviewer Fall in Love with
  You](https://mtlynch.io/code-review-love/)
* [What to look for in a code
  review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
* [Trunk Based Development](https://trunkbaseddevelopment.com/)

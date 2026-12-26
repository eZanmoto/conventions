---
name: git
description: Sean Kelleher's rules for Git and GitHub. Use before creating a branch, writing a commit message, opening or describing a pull request, resolving conflicts, merging, or changing a repository's settings.
---

# Git

Read [`docs/git.md`](../../docs/git.md) before you start, and follow it. The
path is relative to the directory of this skill.

These are the rules that are easiest to miss:

- Work on a branch and open a PR. Don't commit to `main`.
- Name the branch `feat_`, `fix_` or `refactor_`, followed by `snake_case`.
- Keep the first line of a commit to 50 characters. Count them.
- End commits with the `Co-Authored-By` line, but without a session link.
- Run the project's checks before every commit, not only the last one.
- Resolve conflicts by merging `main` into the branch. Don't rebase.
- Go through "Before opening a PR" in the document before you open one.

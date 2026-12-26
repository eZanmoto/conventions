Vue Web Apps
============

About
-----

This document describes how web apps are written using Vue. It builds on the
rules in [`projects.md`](projects.md).

Tools
-----

New web apps use the following:

* Vue, with Vuetify for components
* Vite, with routes generated from the files in `src/pages/`
* Vitest for tests, and Storybook for previewing components
* yarn for dependencies and scripts
* Supabase for both data and authentication

Source layout
-------------

* `src/pages/` contains one file for each route. Pages load and save data.
* `src/components/` contains components, which get their data from the page and
  report changes back to it.
* `src/plugins/` contains the code for outside services, which pages access
  using properties such as `$storage`.
* `src/utils/` contains plain functions and types, grouped by subject.
* `test/` mirrors the structure of `src/`.
* `configs/build/` contains the configuration of build tools.

Only pages use `$storage`, and only plugins know which service is behind it.
This means that components can be tested and previewed without a database, and
that a service can be replaced without changing pages or components.

Components
----------

Components are written using the Options API, with `defineComponent`. The
Composition API and `<script setup>` aren't used, so that all apps read the
same.

TypeScript
----------

* All code in `src/` is TypeScript. Tests and stories can be JavaScript.
* New shared code, i.e. in `src/utils/` and for storage, avoids `any`. Older
  code can stay as it is.
* In new projects, `just check` includes type checking.

Database
--------

* Changes to the database are numbered SQL files in `migrations/`.
* Row-level security is enabled for tables from the start.

Style
-----

Formatting is decided by tools. The rules in [`code_style.md`](code_style.md),
such as those for names and comments, also apply.

* Prettier, with its default settings, for formatting
* ESLint for JavaScript, TypeScript and Vue
* Stylelint for CSS
* `sqlfluff` for SQL

All of these are run by `just check`, using the scripts in `package.json`.

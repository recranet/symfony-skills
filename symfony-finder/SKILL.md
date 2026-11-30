---
name: symfony-finder
description: Find and iterate files with symfony/finder - name, path, content, date, size and depth filters, excludes, .gitignore support, sorting. Use instead of glob, scandir, or RecursiveDirectoryIterator/RecursiveIteratorIterator whenever Symfony code walks directories.
---

# symfony/finder

- Dot files and dot directories (`.env`, `.github/`) and VCS directories are
  skipped by default: `ignoreDotFiles(false)`, `ignoreVCS(false)`.
  `ignoreVCSIgnored(true)` applies every `.gitignore` from the repository root
  (found by walking up from `in()` to `.git`) down, plus `.git/info/exclude`.
- `in()` throws `DirectoryNotFoundException` at once for a missing directory
  (a `*` pattern must match at least one).
- The Finder is mutable: every filter call changes the instance. `clone` a
  shared base before adding per-search filters. Each iteration rescans the disk.
- `exclude()` takes directories relative to `in()` and excludes directories
  only (use `notPath()`/`notName()` for files). `exclude('cache')` skips every
  directory named `cache` at any depth; `exclude('a/b')` matches that path
  anywhere; a leading `/` matches nothing.
- `path('data')` and `notPath()` match a substring of the relative pathname
  (so also `metadata/`), or take a regex. Use `/` as separator on every OS.
  `useUnixPaths()` returns paths with `/` on Windows too.
- Glob bracket negation is not supported: `[!a]` and `[^a]` match `!`/`^` or
  `a`. Use a regex in `name()` instead.
- `filter($closure, prune: true)` does not descend into directories the
  closure rejects, instead of filtering their contents afterwards.
- Overlapping `in()`/`append()` sources collide on keys: use
  `iterator_to_array($finder, false)`.

https://symfony.com/doc/8.1/components/finder.html

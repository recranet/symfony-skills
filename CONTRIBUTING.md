# Contributing

## Branches

The repo follows the Symfony branching model: one branch per maintained Symfony version.

| Branch | Symfony version |
|--------|-----------------|
| `7.4` | 7.4 LTS, the lowest maintained version |
| `8.1` | 8.1 (covers 8.0 and 8.1) |
| `8.2` | 8.2, latest stable, the default branch |

Each branch describes exactly its own version, so skills contain no version gating
("requires >= 8.1", "verify the installed version"). A feature added in 8.1 exists only on
`8.1` and up. Something deprecated in 7.4 appears on `7.4` as deprecated, with its
replacement. Something removed in 8.0 does not appear on `8.x`.

There are no "what's new" files or sections. A feature lives in the skill or reference it
belongs to, on every branch whose version has it, and is never described as "new", "added
in X" or "since X". Each branch reads as if its version had always been the current one.

To find what a version changed, look it up at the source while improving a skill. The repo
keeps no notes on it. Use:

- the "New in Symfony X.Y" posts and release announcements on https://symfony.com/blog/
- `UPGRADE-X.Y.md` and the component's `CHANGELOG.md` in symfony/symfony on that branch
- the versioned docs at `https://symfony.com/doc/X.Y/`

Changes cascade upward and the branches never diverge:

1. Make every change on the lowest branch it applies to, usually `7.4`.
2. Merge `7.4` into `8.1`, then `8.1` into `8.2`.
3. After each merge, commit only what that version changes: lines added, removed or
   altered because Symfony added, removed or changed something. Every other line stays
   byte-identical to the branch below.

Never make a general improvement on a higher branch only. It would be missing from the
branches below, and the next merge would conflict with it.

Keep the history clean. Fix a mistake that hasn't been pushed by amending or rewriting the
commit and redoing the merges, not by adding a revert or fix-up commit.

When Symfony releases a new minor, branch it from the latest branch and apply that
version's changes. When a version stops being maintained, stop merging into its branch.

## Source of truth

symfony.com is the single source of truth: the docs at `https://symfony.com/doc/<version>/`
and the blog at https://symfony.com/blog/. Every fact in a skill is condensed from them, or
from the symfony/symfony source for that branch, and checked there, never copied from older
text in this repo. When they and the source disagree, the source of that branch wins.

The docs lag behind the blog. Features, options and arguments that only the "New in Symfony
X.Y" posts and other blog posts describe belong in the skills too, once verified in the
source: they are exactly what Claude can't find in the docs. Write them as short bullets that
say what is possible, not how the blog explains it.

The `CHANGELOG.md` of each component and the `UPGRADE-X.Y.md` files in symfony/symfony list
every change, including ones neither the docs nor the blog mention. Go through them for each
branch: every deprecation appears with its replacement, everything removed is deleted from
the first branch whose version no longer has it, and non-minor changes Claude wouldn't know
get a bullet.

The repo does not restate symfony.com in reference files. A `references/` file is only for
house conventions it doesn't cover, such as `symfony-doctrine/references/imports.md`.

## What a skill contains

The reader is Claude, working in a Symfony project. A skill is a shorter reference than the
Symfony docs. It holds only what Claude would otherwise get wrong, miss, or have to look
up. The goal is that most work needs only the skill, not symfony.com.

Keep:

- APIs, attributes, config keys and defaults that are new or changed in recent versions
- deprecations and removals for the branch's version, with what to use instead
- non-obvious gotchas and surprising defaults
- house conventions, such as Messenger flush ownership, sync-dispatched side effects for
  bulk writes, the Doctrine import `clear()` pattern and "fetch relations inside the
  loop". These are team decisions: shorten them but never drop them.
- the `composer require` line for components Claude may not know yet
- a frontmatter `description` that triggers the skill. It carries the "use the Symfony
  component instead of X" steer. Quote it when it contains `: ` or `#`.

Drop:

- general Symfony or PHP knowledge Claude already has
- "When to use" prose, "Replaces" lists, install steps for well-known packages,
  motivation and tutorials
- examples that only show the obvious API

Use terse bullets. Code blocks cost tokens on every load, so prose is the default:

- Name an attribute, option, method or config key inline in a bullet, with its arguments
  when they matter (`#[Map(target: 'email')]`, `processOnlyLastMissedRun(true)`).
- Use a block only when a sentence can't carry the shape and Claude would otherwise get it
  wrong: a non-obvious multi-line pattern, a house convention, or a file Claude must write
  verbatim.
- A block holds only the lines that make the point: no imports, class shells,
  constructors, return statements or other boilerplate Claude writes anyway, and no lines
  that repeat a bullet.

Each skill needs one docs link for its branch
(`https://symfony.com/doc/<version>/...`). Verify every non-obvious claim against the docs
and source for that exact version. Remove contradictions between skills, between a skill
and the hub `symfony/` skill, and between branches. A topic has one owning skill; other
skills point to it instead of repeating it.

ddev-specific commands and any explanation of the `ddev` prefix belong only in the
`symfony-ddev` skill.

Code examples never fall back with `??` on data that must exist; they throw instead. Their
comments explain only important decisions.

Secrets never enter Claude's context: a skill never has Claude read, print or pass one.
Filter secret output in the shell or send it to a file, and leave storing secrets to the
user. Tests use made-up values.

## Improving a skill with agents

Improve one skill at a time with two agents: a writer and a reviewer.

1. The **writer** reads the skill, the docs and the blog posts for each version, rewrites
   the skill on `7.4`, and derives `8.1` and `8.2` from it as described under Branches.
2. The **reviewer** checks the result without editing files: correctness per version,
   minimality (every line must be something Claude would get wrong or not know without the
   skill), missing non-obvious content, contradictions, and the description.
3. The writer applies the findings and the changed skills pass the Snyk scan (below). Then
   the change is committed on `7.4` and merged up, with a separate alteration commit on each
   higher branch.
4. Start a new writer and a new reviewer for the next skill, so no context carries over.

Neither agent uses Claude's memory. Both work only from the repo, these rules and the
Symfony docs.

## Security scan

Every changed skill is verified with Snyk before it is committed, on every branch it
changes, so the skills are safe to install. This requires the `snyk` CLI. A skill with
findings is not committed until they are fixed.

## Adding and removing component skills

The skill set follows Symfony's component list. Check it for every new branch.

- **Symfony adds a component:** create `symfony-<component>/SKILL.md` on the first branch
  whose version has it. Merging carries the skill up to the newer branches. Add it to the
  hub `symfony/SKILL.md` and to the table in `README.md` on the same branch.
- **Symfony removes a component:** delete its skill, and its hub and README entries, on
  the first branch whose version no longer has it. The lower branches keep it.
- A component Claude already knows fully may stay a hub catalog entry without a skill of
  its own.

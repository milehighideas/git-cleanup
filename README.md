# git-cleanup

Removes worktrees you have finished with and deletes branches that are already
merged, locally and on the remote. Run it in any repository.

It exists because agent tooling creates a lot of worktrees. After a few weeks of
`git worktree add` you have a dozen checkouts, half of them merged months ago,
and no quick way to tell which ones still hold work. Deleting them by hand is
tedious enough that nobody does it, so they pile up.

The whole point is that it refuses to delete anything you might still want.

## Install

Clone it and put the script on your `PATH`, or point an alias at it:

```bash
git clone git@github.com:milehighideas/git-cleanup.git
alias git-cleanup="$PWD/git-cleanup/git-cleanup"
```

Needs bash 4 or newer for `mapfile`. macOS ships bash 3.2, so install a current
one with `brew install bash` if you have not already. The script picks up
whichever bash comes first on your `PATH`.

## Usage

```bash
git-cleanup --dry-run    # print what would happen, change nothing
git-cleanup              # do it
git-cleanup --discard    # also remove dirty and unmerged worktrees
```

Always run `--dry-run` first. Every action prints as `would run: ...` so you can
read the exact commands before any of them execute.

## What it will not touch

1. The main branch, and the branch you have checked out.
2. Any branch git does not agree is merged. Local deletions use `git branch -d`,
   never `-D`, so git enforces this a second time.
3. A worktree with uncommitted changes, unless you pass `--discard`.
4. A worktree outside the configured locations. See below.
5. A worktree whose HEAD is not already contained in the main branch, unless you
   pass `--discard`.

Rule 5 is the one that does the most work in practice. A clean worktree sitting
on an unmerged branch looks disposable, and it is not. Removing it strands the
branch: `git branch -d` then refuses to delete it, so the commits survive but
the checkout is gone and you have to remember the branch name to get back to it.

Both the local main branch and its remote-tracking ref count as "merged". Either
one can be stale, since the local branch lags until you pull and the remote ref
lags until you fetch. Checking only one of them means the tool stops working
right after a merge, which is exactly when you want it.

## Configuration

Optional. The defaults are what most repositories want.

Copy `git-cleanup.conf.example` to either location:

```text
~/.config/git-cleanup/config    every repository
<repo>/.git-cleanup.conf        one repository, and wins over the above
```

The per-repository file matters more than it sounds, because worktree layout is
usually a property of the project rather than of you.

The file is sourced as bash rather than parsed as key=value, so that
`WORKTREE_PATTERNS` can be a real array of globs that interpolate `$ROOT` and
`$SLUG`. That means the config runs as code, the same trust model as `.bashrc`.
Do not point git-cleanup at a config file you did not write.

Settings are `MAIN_BRANCH`, `REMOTE`, `PROTECTED_BRANCHES`, and
`WORKTREE_PATTERNS`. The example file documents each one with its default.

`WORKTREE_PATTERNS` is the setting worth reading before you run this. It lists
the locations a worktree has to live in to be eligible for removal. The defaults
cover three layouts: `.claude/worktrees/` inside the repo, a sibling
`<repo>-worktrees/` directory, and the Claude Code session scratchpad. If your
worktrees live somewhere else, git-cleanup will report them as out of scope and
leave them alone until you add the pattern.

## Known limitations

**Squash merges read as unmerged.** The check is whether the worktree's HEAD is
an ancestor of the main branch. A squash merge rewrites the commits, so a
squash-merged branch fails that test and its worktree survives. You will have to
delete those by hand. This is the same blind spot `git branch --merged` has, and
it errs toward keeping things, which is the right direction for a tool that runs
`rm -rf`.

**Dry-run counts are optimistic.** Under `--dry-run` nothing actually executes,
so a deletion that would fail is still counted as a success. The most common
case is a branch still checked out in a worktree, which git refuses to delete. A
real run reports it as `could not delete, left in place` and carries on.

**Remote deletions are real.** Section 3 runs `git push --delete`. It only
touches branches merged into the remote main branch, and it skips protected
ones, but it does reach the remote. Read the dry-run.

## How worktree removal works

A clean worktree is removed with `git worktree remove`. A dirty one, which only
happens under `--discard`, is removed by deleting the directory and letting
`git worktree prune` drop the registration afterward. That is the path git
provides for a worktree whose directory has gone away, and it is also why a
stale registration pointing at a directory you already deleted gets cleaned up
for free.

## License

MIT

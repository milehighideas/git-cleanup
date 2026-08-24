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
git-cleanup --dry-run         # print what would happen, change nothing
git-cleanup                   # do it
git-cleanup --discard-landed  # also drop dirty worktrees holding nothing new
git-cleanup --discard=foo     # also drop worktree foo, whatever is in it
git-cleanup --discard         # also drop every dirty and unmerged worktree
```

A dirty worktree is never removed by default, which is usually right and
occasionally annoying: a worktree holding nothing but spent churn will pin its
branch forever, because git refuses to delete a branch that is checked out
anywhere. The three discard flags are the ways out, in increasing bluntness.

`--discard-landed` is the one to reach for first. It removes a dirty worktree
only when nothing would be lost: every changed file is byte-identical to the
copy upstream, and anything absent upstream matches `EPHEMERAL_PATHS`. It says
what it found before acting.

```text
⚠ competitor-firearmdistributors — 3 change(s) already landed
  (2 identical to main, 1 ephemeral: packages/backend/.changelog/…txt), discarding
```

`--discard=<name>` takes a worktree directory name or full path, comma-separated
for several, and throws away whatever is in those and only those. Reach for it
when one worktree holds junk and another holds work you care about.

A bare `--discard` is the blunt one. It applies to every dirty worktree and also
overrides the unmerged check. Read a `--dry-run` before using it.

Only `--discard`, bare or named, overrides the unmerged check, because only
those carry a decision about a specific checkout. `--discard-landed` relaxes the
dirty check alone: its whole premise is that the work already exists upstream.

Always run `--dry-run` first. Every action prints as `would run: ...` so you can
read the exact commands before any of them execute.

## What it will not touch

1. The main branch, and the branch you have checked out.
2. Any branch whose work has not landed. Reachable branches are removed with the
   safe delete, so git confirms the decision a second time. Squash-merged
   branches are the exception, covered below.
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

## Squash-merged branches

If you merge pull requests with squash, the commits get rewritten and the branch
tip stops being an ancestor of the main branch. `git branch --merged` then
reports the branch as unmerged forever, and it accumulates. This is the single
biggest source of stale branches on a GitHub-style workflow, so git-cleanup
handles it by default.

Detection compares patch content rather than reachability: a branch qualifies
only when every commit on it already exists in the main branch as an equivalent
patch. The report names the commit it became, so you can see the reasoning
before anything happens:

```text
▸ fix/vercelignore-pwa-test-route — landed as 5bb369211 fix(deploy): stop
  excluding the pwa/test route from the Vercel build (#396)
```

This costs a real guarantee, and you should know that before trusting it. The
safe delete refuses these branches, so removal uses the force flag, which means
git is no longer independently confirming the decision. The patch-content check
is what replaces it. The residual risk is a patch-id collision, two genuinely
different commits with byte-identical diffs, which is uncommon but not
impossible: a revert and reapply, or the same one-line fix landed twice.

Set `DETECT_SQUASH_MERGES=false` to turn it off and keep the stricter rule.

The same check applies to worktrees and to remote branches, so a worktree
sitting on a squash-merged branch is cleaned up rather than stranded, and the
remote half of the sweep works at all.

That last part is not a nicety. Where pull requests are squashed on merge,
reachability matches almost nothing on the remote: measured on the repository
this was built against, **0 of 23** remote branches were reachable from the
remote main branch while **20** were squash-merged. Without this check the
remote pass runs, reports zero, and looks like it worked.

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

Settings are `MAIN_BRANCH`, `REMOTE`, `PROTECTED_BRANCHES`, `WORKTREE_PATTERNS`,
`DETECT_SQUASH_MERGES`, `SQUASH_SCAN_LIMIT`, and `EPHEMERAL_PATHS`. The example
file documents each one with its default.

`EPHEMERAL_PATHS` is only consulted by `--discard-landed`. It lists files that
may be dropped even though they do not exist upstream, defaulting to changelog
fragment directories. Those are the motivating case: a release folds the
fragment into `CHANGELOG.md` and deletes it, so a fragment left behind in a
worktree is spent rather than unlanded, and without the allowance one stale
fragment pins an otherwise redundant worktree forever. Every path it covers is
named in the report, so the allowance is never silent.

`WORKTREE_PATTERNS` is the setting worth reading before you run this. It lists
the locations a worktree has to live in to be eligible for removal. The defaults
cover three layouts: `.claude/worktrees/` inside the repo, a sibling
`<repo>-worktrees/` directory, and the Claude Code session scratchpad. If your
worktrees live somewhere else, git-cleanup will report them as out of scope and
leave them alone until you add the pattern.

## Known limitations

**Dry-run counts can still be optimistic.** Nothing executes under `--dry-run`,
so a deletion that would fail for a reason git only discovers at the time is
still counted as a success. A rejected `push --delete` is the realistic case.

The one failure this used to get wrong is now handled: a branch checked out in a
worktree cannot be deleted, and a worktree the earlier pass decided to keep
pins its branch silently. That is reported rather than promised.

```bash
⚠ feat/blog — checked out in competitor-firearmdistributors, cannot delete
✓ local branches deleted: 0, 3 pinned by a worktree
```

The pin follows the decision rather than the current state, so discarding the
worktree in the same run releases the branch and it is deleted normally.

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

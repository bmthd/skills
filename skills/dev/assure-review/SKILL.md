---
name: assure-review
description: A review that confirms by running, one at a time, each behavior the change promises, checks whether tests guard that behavior (whether breaking it makes a test fail), and finds what is missing from the spec. Use when invoked by name as /assure-review, and when reviewing a diff whose PR description, spec, or ticket states what should hold after the change. Hunting for bugs by trying to break things belongs to break-review, and how screens look belongs to look-review.
argument-hint: "[PR number / branch / commit range; defaults to the current branch]"
---

# assure-review

**A behavior is guaranteed only when both "it works now" and "breaking it makes a test fail" hold.**
Confirm both by running them for each promise, and hand over what is missing as tests that can be pasted as is.

## Rules

- Never write anything to the user's worktree. Do the checks in a disposable worktree
- Do not fix product code, commit, or push. Post to the PR only when asked
- Check local targets only. Never hit preview, production, or shared environments
- Run browser checks one at a time, in order. Use `playwright-cli` if it is available;
  otherwise a script that uses Playwright directly. Keep the script outside the worktree

## Steps

### 1. Fix the target and create a disposable worktree

- From the argument (PR number, branch, or commit range; the current branch if omitted),
  settle base (what to compare against; by default the merge-base with `origin/<default branch>`) and head.
  Uncommitted changes are out of scope. If they should be included, ask the user to commit them
- For a PR, fetch its head with `git fetch origin pull/<number>/head` (a PR from a fork has no branch on origin) and check its state (open, merged, closed).
  If merged, head is the PR's last commit (`headRefOid`) and base is the merge-base of head and the PR's `baseRefOid`.
  This holds whether it was merged with a merge commit, a squash, or a rebase
- Record the user's worktree `git status --porcelain` (used during cleanup)
- Create a disposable worktree with `git worktree add -b test/arv-<slug> <temporary directory outside the user's worktree> <head>`.
  Do not check out the target branch itself: cleanup deletes the branch along with the worktree

### 2. List the promises

From the PR description, ticket, spec, and commit messages, write down "what should hold after this change",
one item per line. Give each item its source. Do not create items without a source.
Code comments inside the diff may serve as a source, but mark them "(comment)".
Include what the PR description says "does not change" and its "side effects" among the promises.

Then write down the questions the spec does not address but that the nature of the change calls for settling.
For example: on failure, when empty, from the second time on, stale data, differences between callers, screen width, display language.
Keep these separately, not as promises but as "questions to confirm".

### 3. Look for gaps (promises not implemented)

For each promise, identify where it is made to hold. Some promises hold outside the diff (in existing code or mechanisms).
A promise that cannot be found anywhere is "not implemented".

### 4. Confirm two things for each promise by running

**Does it work**: write a disposable test or script that checks the promise, run it on head, and confirm it behaves as expected.

**Is it guarded**: break the place that implements it and see whether an existing test fails. Choose how to break it in this order:

1. Revert only the lines that implement the promise to their base version
2. If that is not possible (new behavior, a promise that holds outside the diff, a promise about how something is written),
   make the smallest change that stops the promise from holding

After breaking it, run the existing tests, then put it back. Start with the tests in the directory closest to what you broke,
and widen to the whole suite only when nothing failed.
Record the names of the tests that failed.

For a promise where no existing test failed, write a test that guards it. Put that test in the report only after confirming by running
that it passes on head and fails with the breakage above.

A promise whose final state or output does not change from head even when broken (something else produces the same result)
cannot be guarded by a test. Judge it "not observable" and do not write a test.

### 5. Judge

| Verdict          | Condition                                                                            |
| ---------------- | ------------------------------------------------------------------------------------ |
| Guaranteed       | Works on head, and breaking it makes an existing test fail                           |
| Unguarded        | Works on head, but breaking it makes no existing test fail                           |
| Does not work    | Does not behave as expected on head (ran twice, same result both times)              |
| Not observable   | Breaking it does not change the result (note as a question whether it needs to stay) |
| Not implemented  | There is no place anywhere that makes it hold                                        |
| Unconfirmed      | Could not be run, or the result flickered (give the reason)                          |

### 6. Report

1. The conclusion in one line (e.g. "Of 7 promises: 4 guaranteed, 2 unguarded, 1 not implemented")
2. Table of promises: promise / source / verdict / evidence (the name of the guarding test, or the command and output of the tests that passed despite the breakage)
3. Details of "does not work" and "not implemented": what was expected and what actually happened
4. Tests to add: for each "unguarded" promise, the path to put it at and the full test code.
   Attach the output showing it passes on head and fails when broken
5. Questions to confirm: for each question listed in 2, how the current code behaves (state whether it was confirmed by running or only by reading the code)
6. Unconfirmed: the item and the reason
7. Time taken

When asked to post to the PR, post only one comment per PR with the same structure:

- Do not include local paths
- Do not write `#number` or `@name` in the body (they become auto-links and notifications)
- Add the URL of the posted comment to the report

### 7. Clean up

- Remove the disposable worktree and branch with `git worktree remove --force <path>` and `git branch -D test/arv-<slug>`. Do not delete the target branch
- Confirm the user's worktree `git status --porcelain` matches what was recorded in 1

## When in doubt

| What you thought                                                        | What to actually do                                                                                         |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| There is a test file, so it must be guarded                             | Until you see it fail after breaking, treat it the same as "unguarded"                                      |
| The tests I wrote were only for checking, so delete them                | Put the full test for every "unguarded" promise in the report. The files may be deleted during cleanup      |
| The original PR or history has the answer, so follow it                 | Take expected values from the sources in 2. Use history only as a clue for finding where things are implemented |
| I would like to raise questions the spec does not cover too             | Put them under "questions to confirm", not as findings. The user decides                                    |

## Working environment

### Facts about each repository

- If the repository under review has `.claude/review-env.md`, read it first; it overrides this skill's defaults
- If it does not, work out from the README, CLAUDE.md, AGENTS.md, Makefile, scripts in package.json and the like, and CI config
  how to install dependencies, run tests, start the app, and log in.
  Put what you found at the end of the report as a "draft of review-env.md". Do not write it to a file

### Worktree

- Install dependencies and build inside the disposable worktree. Do not share dependencies or build output with the user's worktree
- If the setup shares a DB, ports, or caches with other work, give this one its own names and ports. If you cannot separate them, move that check to unconfirmed

### Running tests

- Name disposable tests with `arv-probe` and keep them out of the existing test runs. After placing one, confirm the test runner picks it up
- If there is a retry-on-failure setting, run with it disabled (e.g. `--retry=0`). Retries hide the first failure
- If a test that looks unrelated to the change fails, run it on base too; exclude the ones that also fail on base as environmental, and list their names in the report

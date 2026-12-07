---
name: assure-review
description: A review that confirms by running, one at a time, each behavior the change promises, checks whether tests guard that behavior (whether breaking it makes a test fail), and finds what is missing from the spec. Use when invoked by name as /assure-review, and when reviewing a diff whose PR description, spec, or ticket states what should hold after the change. Hunting for bugs by trying to break things belongs to break-review, and how screens look belongs to look-review.
argument-hint: "[PR number / branch / commit range; defaults to the current branch]"
---

# assure-review

**A behavior is guaranteed only when both "it works now" and "breaking it makes a test fail" hold.**
Confirm both by running them for each promise, and hand over what is missing as tests that can be pasted as is.

## User input

```text
$ARGUMENTS
```

## Rules

- Never write anything to the user's worktree. Do the checks in a disposable worktree
- Do not fix product code, commit, push, or post to the PR
- Check local targets only. Never hit preview, production, or shared environments
- Run browser checks one at a time, in order

## Steps

### 1. Fix the target and create a disposable worktree

- Settle base (what to compare against; by default the merge-base with `origin/<default branch>`) and head.
  Uncommitted changes are out of scope. If they should be included, ask the user to commit them
- Record the user's worktree `git status --porcelain`
- Cut a disposable branch `test/arv-<slug>` from head and create a disposable worktree with it checked out
  (see "Working environment" for how). Do not check out the target branch itself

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
and widen to the whole suite only when nothing failed. Name disposable tests with `arv-probe` and keep them out of the existing test runs.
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

### 7. Clean up

- Remove the disposable worktree and the `test/arv-<slug>` branch cut in 1. Do not delete the target branch
- Confirm the user's worktree `git status --porcelain` matches what was recorded in 1

## Done when

- The report from 6 has been given
- In 7, the user's worktree was confirmed to be in the same state as at the start

## When in doubt

| What you thought                                                        | What to actually do                                                                                         |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| There is a test file, so it must be guarded                             | Until you see it fail after breaking, treat it the same as "unguarded"                                      |
| The tests I wrote were only for checking, so delete them                | Put the full test for every "unguarded" promise in the report. The files may be deleted during cleanup      |
| The original PR or history has the answer, so follow it                 | Take expected values from the sources in 2. Use history only as a clue for finding where things are implemented |
| I would like to raise questions the spec does not cover too             | Put them under "questions to confirm", not as findings. The user decides                                    |

## Working environment

Follow [`Working environment for reviews that verify by running`](#working-environment-for-reviews-that-verify-by-running) for how to create and remove the worktree and how to run tests.

### Working environment for reviews that verify by running

The rules break-review, assure-review, and look-review share when they run things in a disposable worktree.
`<prefix>` is each skill's prefix (`brv` / `arv` / `lrv`).

#### Which review to use

| Diff                                                                                      | Method                     |
| ----------------------------------------------------------------------------------------- | -------------------------- |
| The code that runs does not change (only comments, wording, config values, dependency versions, etc.) | Read only                  |
| Changes logic, data transformation, order of processing, caching, or state                | Read only + break-review   |
| The PR description, spec, or ticket states what should hold after the change              | Read only + assure-review  |
| Changes how a screen looks, its layout, or what shows while loading                       | Read only + look-review    |

- If the first row applies, do not use the three rows below it. But a diff that changes how things look (CSS only, wording only, etc.) still gets look-review
- Use every one of the three lower rows that applies. Each takes 10–30 minutes

#### Getting the facts about each repository

- If the repository under review has `.claude/review-env.md`, read it first; it overrides the defaults in this section
- If it does not, work out from the README, CLAUDE.md, AGENTS.md, Makefile, scripts in package.json and the like, and CI config
  how to install dependencies, run tests, start the app, and log in.
  Put what you found at the end of the report as a "draft of review-env.md". Do not write it to a file

Worth writing in `.claude/review-env.md`: how to install dependencies and build, how to run tests (unit, browser, backend),
tests that always fail in this environment, how to start the app, per-PR preview environments and how to confirm their version,
how to get a login, URLs that create data just by being opened, controls that save to the server when pressed, and data to use for each state.

#### Worktree

- Create: `git worktree add -b test/<prefix>-<slug> <temporary directory outside the user's worktree> <head>`
- Install dependencies and build inside the worktree. Do not share dependencies or build output with the user's worktree
- Remove: `git worktree remove --force <path>` and `git branch -D test/<prefix>-<slug>`
- If the setup shares a DB, ports, or caches with other work, give this one its own names and ports. If you cannot separate them, move that check to unverified

#### Running tests

- Name disposable tests with `<prefix>-probe` and keep them out of the existing test runs. After placing one, confirm the test runner picks it up
- If there is a retry-on-failure setting, run with it disabled (e.g. `--retry=0`). Retries hide the first failure
- If a test that looks unrelated to the change fails, run it on base too; exclude the ones that also fail on base as environmental, and list their names in the report

#### Screens

- Drive the browser with `playwright-cli` if it is available; otherwise with a script that uses Playwright directly. Keep the script outside the worktree
- If the app cannot be started, move the screen checks to unverified and say why

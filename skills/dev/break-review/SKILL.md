---
name: break-review
description: A review that does not stop at reading the diff but actually tries to break it, and reports only the bugs it could reproduce. Use when invoked by name as /break-review, and when reviewing a diff that changes logic, data transformation, order of processing, caching, or state. Checking that promises are guarded by tests belongs to assure-review, and how screens look belongs to look-review.
argument-hint: "[PR number / branch / commit range; defaults to the current branch]"
---

# break-review

**What could not be reproduced is not a finding.** Treat anything that looks suspicious on reading as a hypothesis for an attack,
and report as findings only what was confirmed by running it. Do not raise design, naming, or taste remarks.

## User input

```text
$ARGUMENTS
```

## Rules

- Never write anything to the user's worktree. Attack in a disposable worktree
- Only review; do not fix. Do not edit product code, commit, push, or post to the PR
- Attack local targets only. Never hit preview, production, or shared environments
- Run browser attacks one at a time, in order (they share the real mouse and session).
  When you hand attacks that do not use the browser to subagents, give their file names and session names a unique prefix

## Steps

### 1. Fix the target and create a disposable worktree

- Settle base (what to compare against; by default the merge-base with `origin/<default branch>`) and head.
  Uncommitted changes are out of scope for the review. If they should be included, ask the user to commit them
- Record the user's worktree `git status --porcelain` (used during cleanup)
- Cut a disposable branch `test/brv-<slug>` from head and create a disposable worktree with it checked out
  (see "Working environment" for how). Do not check out the target branch itself: cleanup deletes the branch along with the worktree

### 2. Write down what the change promises

From the PR description, commit messages, ticket, spec, existing tests, and types,
list as bullets "what should hold after this change". Give each item its source.
The promises written here are the expected values used later for judging.

### 3. Form attack hypotheses

Write each hypothesis in three parts: "with which input or state → what breaks and how → expected value (a promise from 2)".
Think from at least these angles:

- Lost behavior (does something else take over the role the deleted lines played?)
- Every caller (places that call a changed function with arguments or in an order the change did not anticipate)
- Failure paths (exceptions, timeouts, empty, huge, invalid values)
- Order and duplication (double execution, races, retries, repeated mount and unmount)
- Lingering state (caches, storage, stale values after logout or after switching)

### 4. Attack

For each hypothesis, confirm it by running it in the disposable worktree. Pick the lightest means first:
disposable test → script → local API → screen started locally.

- If the local environment cannot be started, move screen attacks to "unverified"
- If a new hypothesis comes up while attacking, add it to 3 and continue

### 5. Judge

| Verdict      | Condition                                                  | Where it goes                                  |
| ------------ | ---------------------------------------------------------- | ---------------------------------------------- |
| Reproduced   | Meets all three conditions below                           | Findings                                       |
| Existing bug | Breaks the same way on base                                | Existing problems (not counted as findings)    |
| Held         | Ran, but did not break                                     | Attacks that held                              |
| Inconclusive | The result changes between runs, or cannot be explained    | Unverified                                     |
| Unverified   | Could not be run (give the reason)                         | Unverified                                     |

The three conditions for "Reproduced":

1. Running it on head produced output different from the expected value
2. Running the same reproduction steps on base behaves as expected. For new behavior that base does not have,
   there is at least one source for the expected value (a promise from 2)
3. Running the same reproduction steps twice gave the same result both times

To run on base, revert only the changed files to their base versions in the disposable worktree.

### 6. Report

1. The conclusion in one line ("Reproduced bugs: N" or "No reproduced bugs")
2. Findings: for each one, write
   - What breaks (one line)
   - Reproduction steps (test code or a command that can be pasted as is)
   - The output on head and the output on base (for new behavior, the source of the expected value)
   - Impact (which callers, screens, or users it reaches)
3. Attacks that held: the hypothesis and the means used, one line each
4. Unverified: the hypothesis and why it could not be run, one line each
5. Existing problems (if any)
6. Time taken

### 7. Clean up

- Remove the disposable worktree and the `test/brv-<slug>` branch cut in 1. Do not delete the target branch
- Confirm the user's worktree `git status --porcelain` matches what was recorded in 1

## Done when

- The report from 6 has been given
- In 7, the user's worktree was confirmed to be in the same state as at the start

## When in doubt

| What you thought                                                   | What to actually do                                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| It is obvious from reading, so no need to run it                   | Unless it is run, it does not go in the findings. If it is obvious, reproducing it is quick |
| It broke once, so it is fine to report even if it flickers         | A flickering result is "inconclusive". Re-judge only once you can explain the cause         |
| Comparing with base would be faster in the user's worktree         | Do not touch the user's worktree. It risks wiping uncommitted changes                       |
| I would like to point out naming or commit messages while I am at it | Do not. This review reports only reproduced bugs                                          |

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

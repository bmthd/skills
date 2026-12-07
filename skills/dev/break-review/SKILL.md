---
name: break-review
description: A review that does not stop at reading the diff but actually tries to break it, and reports only the bugs it could reproduce. Use when invoked by name as /break-review, and when reviewing a diff that changes logic, data transformation, order of processing, caching, or state. Checking that promises are guarded by tests belongs to assure-review, and how screens look belongs to look-review.
argument-hint: "[PR number / branch / commit range; defaults to the current branch]"
---

# break-review

**What could not be reproduced is not a finding.** Treat anything that looks suspicious on reading as a hypothesis for an attack,
and report as findings only what was confirmed by running it. Do not raise design, naming, or taste remarks.

## Rules

- Never write anything to the user's worktree. Attack in a disposable worktree
- Only review; do not fix. Do not edit product code, commit, or push. Post to the PR only when asked
- Attack local targets only. Never hit preview, production, or shared environments
- Run browser attacks one at a time, in order (they share the browser session).
  Use `playwright-cli` if it is available; otherwise a script that uses Playwright directly. Keep the script outside the worktree
- When you hand attacks that do not use the browser to subagents, give their file names and session names a unique prefix

## Steps

### 1. Fix the target and create a disposable worktree

- From the argument (PR number, branch, or commit range; the current branch if omitted),
  settle base (what to compare against; by default the merge-base with `origin/<default branch>`) and head.
  Uncommitted changes are out of scope. If they should be included, ask the user to commit them
- For a PR, fetch its head with `git fetch origin pull/<number>/head` (a PR from a fork has no branch on origin) and check its state (open, merged, closed).
  If merged, head is the PR's last commit (`headRefOid`) and base is the merge-base of head and the PR's `baseRefOid`.
  This holds whether it was merged with a merge commit, a squash, or a rebase
- Record the user's worktree `git status --porcelain` (used during cleanup)
- Create a disposable worktree with `git worktree add -b test/brv-<slug> <temporary directory outside the user's worktree> <head>`.
  Do not check out the target branch itself: cleanup deletes the branch along with the worktree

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

To run on base, create a second disposable worktree with `git worktree add -b test/brv-<slug>-base <temporary directory outside the user's worktree> <base>`,
install dependencies and build there too, and run the same reproduction steps. Do not revert files in head's worktree instead:
files added or renamed on head stay behind, and dependencies and build output stay those of head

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

When asked to post to the PR, post only one comment per PR with the same structure:

- Do not include local paths
- Do not write `#number` or `@name` in the body (they become auto-links and notifications)
- Add the URL of the posted comment to the report

### 7. Clean up

- Remove the disposable worktrees and branches with `git worktree remove --force <path>` and `git branch -D test/brv-<slug> test/brv-<slug>-base`. Do not delete the target branch
- Confirm the user's worktree `git status --porcelain` matches what was recorded in 1

## When in doubt

| What you thought                                                   | What to actually do                                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| It is obvious from reading, so no need to run it                   | Unless it is run, it does not go in the findings. If it is obvious, reproducing it is quick |
| It broke once, so it is fine to report even if it flickers         | A flickering result is "inconclusive". Re-judge only once you can explain the cause         |
| Comparing with base would be faster in the user's worktree         | Do not touch the user's worktree. It risks wiping uncommitted changes                       |
| I would like to point out naming or commit messages while I am at it | Do not. This review reports only reproduced bugs                                          |

## Working environment

### Facts about each repository

- If the repository under review has `.claude/review-env.md`, read it first; it overrides this skill's defaults
- If it does not, work out from the README, CLAUDE.md, AGENTS.md, Makefile, scripts in package.json and the like, and CI config
  how to install dependencies, run tests, start the app, and log in.
  Put what you found at the end of the report as a "draft of review-env.md". Do not write it to a file

### Worktree

- Install dependencies and build inside the disposable worktree. Do not share dependencies or build output with the user's worktree
- If the setup shares a DB, ports, or caches with other work, give this one its own names and ports. If you cannot separate them, move that check to unverified

### Running tests

- Name disposable tests with `brv-probe` and keep them out of the existing test runs. After placing one, confirm the test runner picks it up
- If there is a retry-on-failure setting, run with it disabled (e.g. `--retry=0`). Retries hide the first failure
- If a test that looks unrelated to the change fails, run it on base too; exclude the ones that also fail on base as environmental, and list their names in the report

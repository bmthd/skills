---
name: look-review
description: A review that opens the screens a diff touches in a real browser and reports only the visual problems it could reproduce in a screenshot. Use when invoked by name as /look-review, and when reviewing a diff that changes how a screen looks, its layout, or what shows while loading. Trying to break logic belongs to break-review, and checking that promises are guarded by tests belongs to assure-review.
argument-hint: "[PR number / branch / commit range; defaults to the current branch]"
---

# look-review

**What did not show up in a screenshot is not a finding.** Treat anything that looks suspicious on reading the diff as a hypothesis of "which screen breaks in which state",
and report as findings only what was captured on screen. Do not raise design taste or wording preferences.

## User input

```text
$ARGUMENTS
```

## Rules

- Never write anything to the user's worktree. When starting screens locally, do it in a disposable worktree
- Only review; do not fix. Do not edit product code, commit, or push. Post to the PR only when asked
- Only look at screens. Do not create, change, or delete data in shared accounts.
  If `.claude/review-env.md` lists URLs that create data just by being opened or controls that save to the server when pressed, follow it
- Target elements to press in automation by name. Do not target by position, such as "the nth button": it can press a control that changes state
- Use the browser one at a time, in order. Name `playwright-cli` sessions with `lrv-<slug>`.
  When shooting repeated combinations of width, theme, and language, a script that uses Playwright directly is fine. Keep the script outside the worktree

## Steps

### 1. Fix the target and where to open it

- Settle base (what to compare against; by default the merge-base with `origin/<default branch>`) and head.
  Uncommitted changes are out of scope. If they should be included, ask the user to commit them
- For a PR, check its state (open, merged, closed). If merged, head is the PR's last commit
  and base is the parent of the merge commit
- Decide where to open head and where to open base. If `.claude/review-env.md` describes per-PR preview environments, use them;
  otherwise start it locally in a disposable worktree. For a version that is deployed nowhere, start it yourself and open it
- Before shooting, confirm head and base are what is deployed where you open them, via an endpoint that returns the version (`version.json` etc.) or `git rev-parse HEAD` in the worktree you started
  - A version built by merging the target into the default branch (such as an open PR's preview): the target is among the version's parents
  - Otherwise: the `git diff` between the opened version and the target version is empty, or the files that differ do not appear on the screens being shot.
    A squash merge does not put head among the parents, so parentage cannot decide it
- After shooting, check the opened version again. If it differs from before shooting, reshoot on the version it changed to

### 2. List the screens and states to look at

From the components, styles, and loading code the diff touches, find every screen where they appear.
For a shared component, make one row per screen that uses it. For each screen, write down the states where the diff takes effect:

- Loading → loaded (first visit on a slow connection with the cache disabled)
- Empty (0 items), 1 item, many, long names or long strings
- Before and after operations the diff affects, such as opening and closing, switching, scrolling
- Flags on and off

For each state, look for data that has that state where you open it.
For a state with no such data, where creating it would change data, shoot it from a Story with the same state in Storybook or similar if there is one; otherwise mark it unverified.
Say in the report which ones were shot from a Story.

The number of screen-and-state pairs (rows of this list) is the "screens × states" count in the report. Width, theme, and language are not counted.

### 3. Shoot

For each screen-and-state pair, shoot 2 widths × 2 themes:

- Widths: phone 390×844 (touch, device pixel ratio 2) and desktop 1440×900
- Themes: light and dark (light only for apps without a dark mode)
- Languages: for a diff that affects wording, buttons, headings, or the width of elements laid out side by side, also shoot every language the app supports, at phone width in light.
  For apps that remember the language in a cookie or similar, clear it and then switch the browser context's `locale`
- For states that include loading, open in light on a slow connection (about 150ms latency, 1.6Mbps down) with the cache disabled,
  and record a video while recording `layout-shift` via `PerformanceObserver` with `buffered: true`.
  Record each shift down to the element that moved and how far (the rectangles before and after). Dark only changes colors, so shoot it after loading on a normal connection
- For apps with a Service Worker, open with Service Workers blocked in the browser context (otherwise disabling the cache has no effect)
- If you captured an error screen (such as a 503 during a deploy), discard it and reshoot

While shooting, look for the following. Do not stop at looking: when something seems off, back it up with the element's rectangle and computed style:

- Broken layout, overflow, overlap, clipping (a horizontal scrollbar appears, an element sticks out of its parent, text is hidden)
- Unintended wrapping or truncation (buttons, headings, numbers), a number update changing width and shifting its neighbor
- Shift between loading and loaded (skeleton dimensions differing from the real thing, elements inserted later)
- Colors that are invisible or lose contrast in dark mode, spots where light colors remain
- Overflow, wrapping, or truncation caused by language
- Missing pieces in empty or failure states, misaligned spacing or alignment

### 4. Judge

| Verdict      | Condition                                                       | Where it goes                                  |
| ------------ | --------------------------------------------------------------- | ---------------------------------------------- |
| Reproduced   | Meets all three conditions below                                | Findings                                       |
| Existing bug | Breaks the same way on base                                     | Existing problems (not counted as findings)    |
| No problem   | Shot, and nothing broke                                         | Screens looked at                              |
| Inconclusive | The result changes each time it is shot and the cause is unexplained | Unverified                                |
| Unverified   | Could not open it or could not create the state (give the reason) | Unverified                                   |

The three conditions for "Reproduced":

1. The breakage shows in head's screenshot (or video or shift record)
2. Shooting the same screen and state on base shows no breakage. For a new screen, there is at least one reason
   it counts as breakage (inconsistency with other elements on the same screen, how the design system's component is meant to look, the PR description)
3. Shooting once more with the same steps captured the same breakage

When the content differs between head and base (item counts, history, banners shown, etc.), first check whether it is a difference in data.
If the same API returns different responses for head and base, exclude it from the comparison as data-driven and give the reason under unverified.

### 5. Report

1. The conclusion in one line ("Reproduced breakage: N" or "No reproduced breakage")
2. Findings: for each one, write
   - What breaks and how (one line)
   - The screen's URL, width, theme, state, and the steps to get there
   - The paths of head's and base's screenshots side by side (for shifts, also the record of how far things moved)
   - Impact (which users and devices see it)
3. Screens looked at: a table of screen × state × width × theme (including no-problem and unverified)
4. Unverified: the item and the reason
5. Existing problems (if any)
6. Time taken

Put screenshots and videos outside the user's worktree (in the session's temporary directory) and give absolute paths in the report.

When asked to post to the PR, post only one comment per PR with the same structure:

- Do not include local paths. Attach the screenshots and replace the image references in the body with the attachment URLs
- Do not write `#number` or `@name` in the body (they become auto-links and notifications)
- Add the URL of the posted comment to the report

### 6. Clean up

- If screens were started locally, remove the disposable worktree and branch. Do not delete the target branch
- Close the `playwright-cli` session `lrv-<slug>`
- If you did create data in a shared account, delete it

## Done when

- The report from 5 has been given
- The cleanup in 6 is done

## When in doubt

| What you thought                                                     | What to actually do                                                                        |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Reading the CSS makes the breakage obvious, so no need to shoot      | Unless it is shot, it does not go in the findings. If it is obvious, shooting it is quick  |
| Looking at phone width alone is enough                               | Shoot both widths. Some breakage only shifts neighbors when the width changes on desktop   |
| Opened it on a fast connection and nothing broke, so no problem      | Screens involving loading are also shot on a slow connection with the cache disabled       |
| I would like to share my taste in colors and spacing too            | Do not. This review reports only breakage that was captured and how it differs from base   |

## Working environment

Follow [`Working environment for reviews that verify by running`](#working-environment-for-reviews-that-verify-by-running) for how to create and remove the worktree.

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

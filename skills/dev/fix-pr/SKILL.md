---
name: fix-pr
description: Use when the user wants to make a GitHub pull request mergeable, resolve PR review comments (inline code comments, conversation comments, and review bodies), failing checks, merge conflicts, or update a branch from main. Invoke as /fix-pr [PR_NUMBER] [--auto].
argument-hint: "[PR_NUMBER] [--auto]"
---

# Fix PR

Bring a GitHub pull request to a mergeable state without guessing about review feedback.

## Steps

### 1. Identify the PR

Read `args`.

- If `args` contains a PR number, use it.
- Otherwise, if the current conversation clearly names the working PR, use that PR.
- Otherwise, run `gh pr view --json number,url,headRefName,baseRefName` from the current repo to identify the PR for the current branch.
- If no PR can be identified, ask the user for the PR number and stop.

Set `auto=true` only when `args` contains `--auto`.

### 2. Inspect Before Editing

Collect the current state:

```bash
gh pr view <PR> --json number,title,url,state,isDraft,mergeStateStatus,reviewDecision,headRefName,baseRefName,statusCheckRollup
gh pr checks <PR>
git status --short
```

`gh pr view --json` has no `reviewThreads` field and never returns inline code comments, so do not rely on it for feedback. Collect comments from all three sources separately, every time, with the REST API (`{owner}/{repo}` is filled in by `gh` from the current repo):

```bash
# 1. Inline code comments (on a file/line, including single "Add single comment" ones)
gh api --paginate 'repos/{owner}/{repo}/pulls/<PR>/comments?per_page=100' \
  --jq '.[] | {id, in_reply_to_id, user: .user.login, path, line: (.line // .original_line), created_at, body}'
# 2. Conversation comments (posted directly on the PR's Conversation tab)
gh api --paginate 'repos/{owner}/{repo}/issues/<PR>/comments?per_page=100' \
  --jq '.[] | {id, user: .user.login, created_at, body}'
# 3. Review summaries (the body of Approve / Comment / Request changes)
gh api --paginate 'repos/{owner}/{repo}/pulls/<PR>/reviews?per_page=100' \
  --jq '.[] | select(.body != "") | {id, user: .user.login, state, submitted_at, body}'
```

To learn which inline threads are resolved, query review threads:

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr=<PR> -f query='
query($owner:String!,$repo:String!,$pr:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$pr){
  reviewThreads(first:100){nodes{isResolved isOutdated comments(first:100){nodes{databaseId}}}}}}}'
```

If GraphQL is unavailable, use whatever REST route the environment offers for review threads; if none, treat every inline thread as unresolved rather than skipping it.

If any of these commands fails, fix the command or report the failure. Never treat a failed or empty fetch from one source as "no comments".

Also inspect failing check logs with `gh run view --log-failed` when a failing run is available.

Do not modify unrelated dirty files. If local changes directly conflict with required fixes, ask the user how to proceed.

Before editing, ensure the worktree is on the PR head branch:

- If already on `headRefName`, continue.
- If not on `headRefName` and there are unrelated local changes, ask before switching branches.
- Otherwise check out the PR branch with the repository's normal workflow, such as `gh pr checkout <PR>`.
- Never commit or push to a branch other than the PR `headRefName`.

### 3. Review Comment Policy

Review comments are not automatically correct.

Build the list of comments to handle from all three sources gathered in step 2: inline code comments, conversation comments, and review summaries. A comment written directly on the PR counts exactly like a formal review comment. Include comments from bots and AI reviewers as well as humans.

Leave a comment out only when one of these holds:

- Its inline thread is resolved.
- It contains no request or question (approval, thanks, CI or deploy bot status).
- It was posted by you (the agent) or is a reply in a thread that you already answered, and no newer comment follows it.
- A later commit or reply clearly settled it; cite that commit or reply in the table.

When unsure, include it. Process threads as a whole: read every reply, and use the newest message to decide what is being asked.

If there are actionable comments and `--auto` was NOT provided, output a table and wait for user confirmation before editing code:

| Comment | Proposed action | Reason | Risk |
|---|---|---|---|
| `<file:line or conversation/review: author, summary>` | accept / reject / investigate | `<why>` | low / medium / high |

If `--auto` was provided, handle comments autonomously:

- Apply clearly correct requested changes.
- Investigate ambiguous suggestions before editing.
- Do not apply technically wrong suggestions; explain why in the final report.
- Prefer minimal fixes over broad refactors.

### 4. Make It Mergeable

Work through blockers in this order:

1. Requested changes and unresolved review threads.
2. Failing required checks.
3. Branch out of date with base.
4. Merge conflicts.
5. Missing local verification.

For each code or behavior fix, follow test-driven-development when feasible: reproduce the failure first, make the smallest fix, then verify it passes.

Use normal non-interactive commands. If the branch needs updating from base, first confirm you are on the PR head branch. Prefer the repository's documented merge/rebase convention. If no convention exists, prefer a non-rewriting merge from the base branch. Do not rebase, force-push, or otherwise rewrite published PR history without explicit user approval.

### 5. Verify and Push

Run targeted tests or checks that cover the fixes. If the repo has an obvious full validation command and it is reasonable to run, run it too.

Before pushing, inspect:

```bash
git status --short
git diff
```

Only commit and push when there are intentional local changes that need to be sent to the PR branch. Use the repo's commit style. If no changes are needed, skip commit/push and report the current PR state.

### 6. Re-check PR State

After pushing, re-run:

```bash
gh pr checks <PR>
gh pr view <PR> --json mergeStateStatus,reviewDecision,statusCheckRollup
```

Fetch the three comment sources from step 2 again. Comments posted while you were working are handled the same way as the first set.

If checks are still pending, report that the PR is waiting on CI. If checks fail, continue investigating unless blocked by permissions, missing secrets, flaky external services, or user policy.

If `reviewDecision` remains `CHANGES_REQUESTED` or required threads remain unresolved after fixes, do not call the PR mergeable. Report that reviewer action is still required. If appropriate for the repo workflow, leave a concise PR comment explaining rejected review suggestions with technical reasons.

## Output

When finished, report:

- PR URL.
- Fixes made.
- Verification run and results.
- Remaining blockers, if any.
- Review suggestions intentionally rejected, with reasons.

## Common Mistakes

- Do not edit before presenting the review-comment table unless `--auto` was passed.
- Do not assume a review suggestion is correct.
- Do not read only `gh pr view`: it misses inline code comments. Always fetch inline comments, conversation comments, and review summaries.
- Do not drop a comment because it was posted on the Conversation tab instead of as a review.
- Do not force-push, rebase, or rewrite PR history unless the user explicitly approves it or the repo's instructions require it.
- Do not claim mergeable until `gh pr view` and `gh pr checks` confirm it, or clearly state what is still pending.

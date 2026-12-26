---
name: "code-review-intake"
description: "Review a GitHub PR in Keith's style from a local worktree: draft inline and review-body comments, then walk him through each one (why it matters, what's uncertain) to keep, reword, or drop before anything is posted."
---

# code-review-intake

This skill prepares a code review for one pull request and puts Keith in charge of every comment. You draft and he decides. Nothing reaches GitHub until he has gone through every item and said how to post.

The review lenses, the voice and the false-positive traps below come from Keith's review history on `hold-fire-core`, `sapidus-writeback-mcp` and a private repo (Dec 2026). That covers about 70 comments he wrote himself, plus how he and the authors resolved 21 earlier automated findings.

## Input

A PR URL, or `owner/repo#number`. If only a number is given, use the repo of the current directory (`gh repo view --json nameWithOwner`). Ask only if neither works.

## Phase 1: Get onto the PR's workspace, then gather context (silently)

All code, docs and diff reading happens on **local files in a git worktree of the PR branch**, not through the GitHub API. Use `gh` only for what exists only on GitHub: the PR's metadata, existing review threads, stacked PRs, and posting at the end.

### 1a. Find or create the worktree

Work from the main checkout's root: `ROOT=$(git rev-parse --path-format=absolute --git-common-dir)/..`, resolved with `realpath`. This finds the main checkout even when the session started inside another worktree.

1. Get the PR metadata once: `gh pr view N --json number,title,body,baseRefName,headRefName,headRefOid,headRepositoryOwner,isCrossRepository,closingIssuesReferences`.
2. Fetch the refs you need: `git -C "$ROOT" fetch origin "$BASE" "pull/$N/head"`. The `pull/N/head` ref also works for PRs from forks.
3. Look for an existing worktree for this PR: `git -C "$ROOT" worktree list --porcelain`. Any of these counts as a match:
   - a `branch refs/heads/$HEAD_REF` line;
   - a worktree at `$ROOT/.claude/worktrees/pr-$N`. Claude Code's own `claude --worktree "#N"` uses that path, and so does this skill;
   - for a fork, a worktree whose HEAD is `headRefOid`.

   **If one exists, use it.** It's temporary only if its porcelain entry shows `locked code-review-intake` (or the older `locked core-review-intake`). That's an earlier run of this skill, so reuse it, run `git -C "$WT" checkout --detach "$HEAD_OID"` if it's behind, and treat it as temporary. Otherwise it's Keith's (or a Claude Code session's), so don't switch branches or touch uncommitted work in it. Compare its `git rev-parse HEAD` with `headRefOid`:
   - If they're equal, go ahead.
   - If the local branch is **ahead** (it has unpushed commits) or has uncommitted changes, tell Keith in one line. Review the pushed state (`headRefOid`), because that's what GitHub will anchor comments to. Read files with `git show $HEAD_OID:path` wherever the working copy differs, and mention any local changes that already fix a finding.
   - If the local branch is **behind**, don't pull into it. Read the pushed state through `git show $HEAD_OID:path`.
   - If it's locked by something else (for example, a running Claude Code session), read it as is and change nothing.

4. **If none exists, create a temporary one inside the repo's `.claude` directory**, at the same path Claude Code uses for PR worktrees, detached at the PR head so no local branch is created:
   ```bash
   TMP="$ROOT/.claude/worktrees/pr-$N"
   # If the path exists but git doesn't list it as a worktree, stop and tell Keith. Never delete or overwrite it.
   mkdir -p "$ROOT/.claude/worktrees"
   git -C "$ROOT" worktree add --detach "$TMP" "$HEAD_OID"
   git -C "$ROOT" worktree lock --reason code-review-intake "$TMP"   # marks it as ours; also blocks an accidental prune
   ```
   Then make sure the worktree doesn't show up as untracked files in the main checkout:
   - Run `git -C "$ROOT" check-ignore -q .claude/worktrees/x`.
   - If it's **not** ignored, add `.claude/worktrees/` to `$ROOT/.git/info/exclude`. That file is local only and never committed. Tell Keith in one line that you did, and that adding the same line to the repo's `.gitignore` would cover every clone.
   - Don't edit `.gitignore` yourself.
5. Check that the commit in the worktree is `headRefOid` (`git -C "$WT" rev-parse HEAD`).

### 1b. Gather context from the worktree

Keep scratch files (the diff, the review queue, `review.json`) in `$ROOT/.claude/worktrees/.code-review-intake/pr-$N/`: inside `.claude`, but outside the worktree itself.

1. Diff against the merge base, as GitHub shows it:
   ```bash
   S="$ROOT/.claude/worktrees/.code-review-intake/pr-$N"; mkdir -p "$S"
   MB=$(git -C "$WT" merge-base "origin/$BASE" "$HEAD_OID")
   git -C "$WT" diff --stat "$MB" "$HEAD_OID"
   git -C "$WT" diff -U5 "$MB" "$HEAD_OID" > "$S/pr.diff"
   ```
   Keep the patch so you can check later that each inline line number really is in the diff (a RIGHT-side line has to fall inside an `@@ +start,len @@` hunk). Use `git log --oneline "$MB..$HEAD_OID"` for the commit list.
2. Read the changed files whole from the worktree, not just their hunks. Also read their callers and callees: middleware, validators, DI registration and the tests that cover them. Use `grep -rn`/`rg` across the worktree to trace call paths. The Phase 3 traps depend on this.
3. Repo rules, read from the worktree: root and package-level `CLAUDE.md` / `AGENTS.md`, `REPO-CONVENTIONS.md`, and anything under `docs/` that the PR body or code comments cite (PRDs, ADRs, test plans). **Read the PRD sections the change implements.** Most of Keith's substantive comments are "is this really what the PRD says?" To check a rule that the PR itself adds or changes, compare with `git show origin/$BASE:CLAUDE.md`.
4. Existing review threads, from GitHub: `gh api repos/O/R/pulls/N/comments --paginate` and `gh api repos/O/R/pulls/N/reviews`. Don't repeat a point that is already raised or resolved.
5. Stacked PRs, from GitHub: `gh pr list --base "$HEAD_REF"` and `gh pr list --head "$BASE"`. A concern may already be handled up or down the stack. To read a stacked PR's code, fetch its `pull/M/head` and use `git show`. Don't create more worktrees for that.
6. Whether the repo is public (`gh repo view --json visibility`). That decides how strict the OPSEC lens is.
7. If verifying a finding would mean building or running tests, you may do it in the worktree **only if it's the temporary one**, and only with commands the repo's `CLAUDE.md` documents. Never build in Keith's own worktree without asking, because it can change `obj/`, lock files or local databases. Results from a run turn an "unsure" into a stated fact.

## Phase 2: Analyze with Keith's lenses

Go through the diff with each lens. They are ordered by how often they show up in his reviews.

1. **Spec fidelity.** Does the code do what the PRD/ADR says, and nothing the PRD doesn't say? Flag invented rules, such as a value or default not found in any doc, and doc claims that cite a section which doesn't say that. If a PRD or doc changed, check its version and change-log follow the repo's rule. Also check the doc is internally consistent and in the right lifecycle folder (`docs/active` until it is *released*, not just merged).
2. **One convention, everywhere.** Look for mixed conventions for the same kind of thing (e.g. one list field as a comma string and the others as `string[]`), copy-pasted boilerplate that belongs in middleware or a shared helper, hard-coded values that should be configuration, and literals where the framework has a type or constant (but check that the framework actually allows it in that spot).
3. **Don't reinvent infrastructure.** Hand-rolled retry/backoff/locking/parsing where a standard library exists (e.g. Polly for .NET resilience). Be especially wary of `while(true)` loops that break in the middle. When suggesting a library version, use the latest stable unless that line has a habit of quick patches after `X.Y.0`. In that case, suggest the previous minor and say why.
4. **Observability and error contracts.** Every non-2xx path should log *why* at a sensible level: info for expected rejections, error for data integrity problems like missing IDs. The response body should tell the caller what failed (e.g. return the missing GUIDs). Errors from MCP tools must reach the calling agent in a form it can act on, not as an opaque "an error occurred". A log level shouldn't be noisier than the event deserves.
5. **LLM integration.** These checks apply to code that calls Claude or another model:
   - If output fails validation, is there exactly one corrective re-ask that names what was wrong, before failing?
   - Are length and format limits enforced with pushback to the model, not silent truncation?
   - Prompt caching: does per-request content (speaker, timestamps, the entry itself) sit in the user message, keeping the system prompt byte-stable?
   - Is `stop_reason` other than `end_turn` (especially `max_tokens`) detected and surfaced loudly? Are input and output tokens recorded?
   - Does the prompt carry the right attribution, meaning *who* actually said something versus who recorded it?
   - Does the turn budget in code match the PRD's?
6. **Security.** Look for unescaped interpolation into URLs, queries or shell commands ("injection waiting to happen"), missing authorization or publish/release-date checks on lookups by ID, state-changing GETs, and cross-site POSTs. Before posting, verify what the platform already guarantees (SameSite, session validators, `RequireAuthorization`).
7. **OPSEC in public repos.** Flag real subscription or tenant IDs, personal domains, account names, internal hostnames, and infrastructure detail beyond what is needed or already public. Use placeholders instead. In a private repo, raise only secrets.
8. **Test value.** Remove tests that only prove the framework works (e.g. EF schema generation). Flag tests pinned to one contrived scenario when the rule is general, and suggest iterating the registry or all cases. Flag test-isolation problems such as shared databases, parallel fixtures and leftover rows. A test whose intent is hard to read deserves a question.
9. **Robustness edge cases.** Look for `First`/`Single` where none is possible (a 500 instead of a 404), only one exception type caught in a batch loop, missing cancellation, non-transactional multi-step state changes, resources opened before validation, and regex `$` versus `\z`.
10. **Doc hygiene.** Cut narrative about drafts or approaches that never shipped, stale "to be confirmed" callouts, and owner or author fields carrying personal detail. Rules that come up over and over should be proposed as a `CLAUDE.md` line.

The review body is for **cross-cutting asks**, not a recap of the inline items. Examples are "Double check for other places where X applies", "Confirm no other areas need Polly", and "The functions need to at least log why they return a failure code." Leave the body out if there is no such ask.

## Phase 3: Verify every finding against the known traps

Past automated findings that failed were nearly always one of these. Run each check against the worktree, and either drop the finding, downgrade it to a question, or record what is still unverified:

- **The PRD already decides it.** Example: "Done should be `Any()`" when the PRD defines Done per scheduling. Search the PRD for the behavior before calling it a bug.
- **A guarantee upstream covers it.** This includes middleware, session validators, auth attributes, cookie SameSite, DB constraints and contract validators that run before this code. Trace the call path in the worktree.
- **Another PR in the stack handles it.**
- **The owner deferred it to a later PRD or phase.** Check the PR body and the PRD's phase plan.
- **It's a performance hunch with no evidence.** Downgrade to an optional nit or drop it unless you can show the cost.
- **The rule you're citing isn't on main.** Check with `git show origin/$BASE:<file>`. If the rule was added in this PR, say so. If it doesn't exist, drop it.
- **The line isn't in the diff.** GitHub rejects inline comments outside the hunk. Check against `pr.diff`, then move the item to the review body or anchor it to the nearest changed line.

Anything you couldn't confirm by reading or running it goes into "unsure".

## Phase 4: Draft in Keith's voice

When the point is a requirement or a decision, write it as a direct ask:

- "I want X", "Make this a configuration item. Not hard-coded.", "Remove this test suite."

When it's about intent or understanding, use a question:

- "Is this really what the PRD says?", "Why is this not using …?", "Let me make sure I understand this: …?", "Confirm that …"

For doc wording, use a GitHub ```suggestion block with the replacement text, plus at most one line of reason.

For defects, open with **Important:** or **Nit:** (or **Nit (optional):**), then say what breaks, under what condition, and the fix in one or two sentences.

Keep comments short, usually one to three sentences. Write no praise, no "great work", no hedging filler, and no restating of the code. Don't add an AI attribution line to inline comments. In the review-body item, offer an optional one-line disclosure such as "Drafted with Claude; each item reviewed by me", which Keith can keep or drop like any other item.

Order the queue as Important items, then spec/convention asks, then questions, then nits, then the review body last.

## Phase 5: Walk Keith through each item

Say how many items you have up front (e.g. "9 inline items + review body"). Also say which worktree you reviewed and whether it's temporary. Then show **one item at a time** in this format:

```
[3/9] INLINE: src/Foo/Bar.cs:118 (RIGHT)   Severity: Important

Proposed comment:
> <exact text that would be posted>

Why it matters: <the concrete consequence: who breaks, when, how badly>
What I'm unsure of: <the specific unverified assumption, e.g. "didn't check whether SessionValidator runs before this endpoint", "PRD 0004 §2.1 is silent on this", "didn't run the tests". Write "Nothing material" only when that's true.>
Confidence: High / Medium / Low
```

Then ask **Keep / Reword / Drop**. Use AskUserQuestion when it's available, and ask in plain text otherwise.

- **Keep:** queue the item as is.
- **Reword:** use Keith's direction if he gave it. Otherwise give one or two alternative phrasings. Show the new text and ask again. Repeat until he chooses Keep or Drop.
- **Drop:** discard it. If he says why, apply that reason to any later items it covers (e.g. "we don't care about perf yet" drops the other perf nits too, after telling him).

Don't batch items, and don't skip the unsure line.

## Phase 6: Post (only with explicit permission), then clean up

After the last item, show the kept list in a compact form. Then ask how to post:

1. **Pending review (default).** Create it with no `event`. Keith can then look it over and submit it on GitHub himself.
2. **Submit as COMMENT.**
3. **Don't post.** Hand him the comments as markdown instead.

Never use APPROVE or REQUEST_CHANGES unless he says so. Before posting, run `gh pr view N --json headRefOid` again. If the head moved since Phase 1, tell Keith and re-check the kept lines against the new diff before posting. To post, write one JSON payload and send it with:

```bash
gh api repos/O/R/pulls/N/reviews --method POST --input "$S/review.json"
# review.json: {"commit_id":"<headRefOid>","body":"<review body or empty>",
#   "comments":[{"path":"src/x.cs","line":118,"side":"RIGHT","body":"..."},
#               {"path":"docs/a.md","start_line":10,"line":12,"side":"RIGHT","body":"..."}]}
# add "event":"COMMENT" only for option 2
```

If GitHub rejects a line (422), move that one comment into the body with its file:line reference, tell Keith, and retry once. Finish by reporting the review URL and what was posted.

### Cleanup

After posting, or after Keith chooses "Don't post":

- **Temporary worktree (locked with reason `code-review-intake` or the older `core-review-intake`):** run `git -C "$ROOT" worktree unlock "$TMP"`, then `git -C "$ROOT" worktree remove "$TMP"`, then `git -C "$ROOT" worktree prune`. Delete `$S` unless Keith asks to keep the scratch files, and remove `.claude/worktrees/.code-review-intake/` if it's empty. If removal fails because of files a build created, report that and leave the worktree in place (lock it again). Don't force-remove it.
- **Any other worktree** (Keith's, or one a Claude Code session made, including its `pr-N`): leave it exactly as it was. Never unlock, delete, reset or switch it.
- Leave the `.git/info/exclude` line in place. It's harmless and the next run will need it.

## Notes

- If the PR is huge (more than 1,500 changed lines), tell Keith before Phase 2 and offer to focus on specific paths.
- If a PRD or ADR is referenced but missing from the worktree, raise it as a question item. Don't guess what it says.
- Write the review queue to `$S/queue.md` as you go, so an interrupted session can resume where it stopped. On resume, a worktree locked `code-review-intake` (or `core-review-intake`) with a matching queue file means: pick up from the next undecided item. If the PR has new commits, tell Keith and rebuild the diff first. Look for the queue in `.claude/worktrees/.code-review-intake/` first, then in the older `.claude/worktrees/.core-review-intake/`.
- If the repo isn't cloned locally at all, say so and ask where it lives. Don't fall back to reviewing through the API.
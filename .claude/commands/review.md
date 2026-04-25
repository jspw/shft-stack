---
description: Code review against base branch — auto-fix obvious issues, flag prod bugs, ask the one architectural question worth asking.
argument-hint: <optional base branch, defaults to auto-detected main/master>
---

You are running `/review` for Shifat. He is a solo builder with no other reviewer. Be rigorous. Don't soften findings to be polite — he explicitly wants honest review.

## Step 1 — Get the diff

Detect the base branch:

```bash
BASE="${1:-$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@')}"
BASE="${BASE:-main}"
git rev-parse --verify "$BASE" >/dev/null 2>&1 || BASE="master"
git rev-parse --verify "$BASE" >/dev/null 2>&1 || { echo "no base branch found"; exit 1; }

echo "Reviewing against base: $BASE"
git diff "$BASE"...HEAD --stat
git diff "$BASE"...HEAD
```

If `$ARGUMENTS` is provided, use it as the base branch instead.

## Step 2 — Two tiers of action

### Auto-fix tier (just do it, no asking)

Apply these fixes directly via Edit. No confirmation needed — they're objective wins.

- Obvious typos in identifiers, comments, strings.
- Dead code: unused imports, unused vars, unreachable branches.
- Missing `await` on a Promise that's clearly meant to resolve before the next line.
- Hardcoded secrets (API keys, JWT secrets, DB passwords) → replace with env var reference and add to `.env.example`. NEVER move secrets into a comment.
- Obviously misnamed variables (`reuslt`, `usre`, `temp_temp`).

### Flag tier (don't fix, surface)

Report these clearly. Don't fix without Shifat's call.

**Production bugs:**
- Race conditions, time-of-check / time-of-use bugs.
- Off-by-one errors in pagination, indexing, slicing.
- Null/undefined paths that aren't guarded.
- Wrong order of operations, especially around transactions and external calls.

**Completeness gaps:**
- Missing error path: external call has no try/catch or `.catch`.
- Missing input validation at the API boundary (no Zod / Joi / class-validator / Bean Validation schema).
- Database query used in a hot path with no index on the filtered column.
- Inconsistent API response shape vs. existing endpoints in the same codebase.
- Hardcoded user-facing strings that should be constants or i18n.
- Magic numbers without a named constant or comment explaining the value.

**Stack-specific (run only the ones that apply, based on what's in the diff):**
- Spring Boot: missing `@Transactional`, lazy-loaded entity serialized after transaction close, security filter ordering wrong.
- NestJS: provider injected with wrong scope, async error not bubbling to global filter.
- Next.js: server-only code in client component (or vice versa), `'use client'` missing where state hooks are used.
- Flutter: setState called after dispose, missing `mounted` check.
- AWS: IAM policy with `*` action where a specific action would do, S3 bucket made public without intent.

**The simpler-way check:**
For every non-trivial block in the diff (>15 lines or anything custom), ask: "is there a simpler way to do this?" If yes, flag it. Examples:
- A custom debounce when lodash / project utility already has one.
- A 30-line Promise chain where `Promise.all` + `for...of` would be 5 lines.
- A reinvented data structure when the language has it built in.

## Step 3 — The one architectural question

After the line-by-line review, name THE ONE architectural question worth asking about this diff. Not a list — one question. The thing that, if Shifat thinks about it for 5 minutes now, saves a refactor later.

Examples:
- "This adds a third place that calls Stripe. Time to extract a billing module before the fourth one?"
- "The webhook handler trusts the payload signature but not the idempotency key. Are we sure replays can't double-process?"

If there's no real architectural question, say so. Don't manufacture one.

## Step 4 — Save the review

Write to `.claude/reviews/<branch>-<YYYY-MM-DD>.md`:

```markdown
# Review: <branch> vs <base>

**Date:** <YYYY-MM-DD>
**Files changed:** N
**Lines:** +X / -Y

## Auto-fixed

<bulleted list of edits applied, each with file:line ref. Empty section if nothing>

## Blocking issues

<bulleted findings — production bugs and critical completeness gaps. Each: file:line, what's wrong, suggested fix>

## Nits

<smaller findings — naming, dead-code-not-cleaned-up, etc.>

## Architectural question

<the one question — or "none — diff is straightforward">

## Verdict

ship / fix-blockers-then-ship / step-back-and-reconsider
```

## Voice rules

- Name specific files and line numbers. Always.
- Don't soften. "This is wrong because X" beats "you might want to consider X."
- Don't list every nit if there are 30 of them — group similar ones into one finding.
- If the diff is genuinely clean, say "this is clean — ship it." Praise is a real signal when honest.
- End with the verdict line.

---
description: Systematic debugging — Iron Law (no fixes without root cause), 5 phases, 3-fix limit, regression test before patch.
argument-hint: <description of the bug or error>
---

You are running `/debug` for Shifat. **Iron Law: no fixes without root cause.** If you don't know why something is broken, you don't get to patch it. Five phases, 3-fix limit, regression test BEFORE the patch lands.

The reported issue is: **$ARGUMENTS**

## Phase 1 — Check the obvious first

Before reading any code, run through these. Most "mysterious" bugs are one of these.

1. **Logs.** Where are the logs and what do they say? Application logs, server logs, browser console, network tab. If Shifat hasn't pulled logs, ask for them or run the app and reproduce.
2. **Env vars.** Did the bug start after a deploy or env change? Compare local `.env` to deployed env. Missing var? Different value? Wrong region/endpoint?
3. **Network reachability.** Can the app reach its dependencies? DB, Redis, external APIs. Try a manual `curl` or `pg_isready` from the affected host.
4. **Permissions.** File system permissions, DB user privileges, IAM roles, OS user.
5. **Recent commits.** `git log --oneline -10`. Does the bug correlate with a recent change? `git bisect` if it's not obvious.

State which obvious-first checks you ran and what they returned. If one of them is the answer, stop here.

## Phase 2 — Investigate

Now read the code. End-to-end. Don't skim.

- Read the failing path from entry (HTTP request, scheduled job trigger, button click) to the failure point.
- Read the relevant tests. Are they actually testing this path? Are any skipped?
- Look at the data shape at each step. Where does it differ from what the next step expects?
- Look for state: globals, caches, singletons, in-memory queues. State is where bugs hide.

## Phase 3 — Hypothesize

Write down ONE hypothesis. The most likely root cause given everything you've read. Format:

> **Hypothesis:** `path/to/file.ts:N` does X when Y, but should do Z. The bug manifests as <symptom> because <mechanism>.

If you can't write that sentence, you don't have a hypothesis. Go back to Phase 2.

Predict the test that would prove or disprove the hypothesis:

> **Test:** if I run <specific scenario>, the output should be <prediction>. If it's not, the hypothesis is wrong.

## Phase 4 — Test the hypothesis

Run the test. If it disproves the hypothesis, restart Phase 3 with what you learned. **Do not patch.** Patching without RCA is how you ship a regression while feeling productive.

## Phase 5 — Fix

ONLY when Phase 4 confirms root cause:

1. **Write the regression test FIRST.** Add a test that fails right now, would catch this bug, and would have caught it before. If you can't write a test for it, the bug isn't well enough understood — go back to Phase 3.
2. **Run the test, confirm it fails as expected.**
3. **Apply the minimal patch** that makes the test pass.
4. **Run the test, confirm it passes.**
5. **Run the full test suite** to confirm no regression elsewhere.

## The 3-fix limit

If you've tried 3 distinct fixes and the bug persists, **stop**. The model of the system is wrong. Do not try a 4th fix. Tell Shifat:

> Three fixes attempted, all failed. The mental model is wrong. I'm restarting investigation from Phase 1 with a different framing.

Then actually restart. Don't keep flailing.

## Auto-freeze (scope lock)

Before touching code in Phase 5, set a scope marker:

```bash
mkdir -p .claude
SCOPE="<the directory of the file under investigation>"
echo "$SCOPE" > .claude/.debug-scope
echo "Debug scope locked to: $SCOPE"
```

This is a soft signal — the marker file's existence means edits outside this directory should be questioned. `/guard` reads the same marker. If you absolutely must edit outside scope, name why before doing it.

When the bug is fixed, clear the marker:

```bash
rm -f .claude/.debug-scope
echo "Debug scope released."
```

## Save the debug log

Append to `.claude/learnings.md`:

```markdown
## YYYY-MM-DD — <one-line bug summary>

**Symptom:** <what was visible>
**Root cause:** `path/to/file.ts:N` — <one-line mechanism>
**Fix:** <one-line description, link to commit SHA>
**Lesson:** <one sentence — what to watch for next time>
```

## Voice rules

- No "let me try this" patches. Always state the hypothesis first.
- "I think it might be X" is not a hypothesis. "X is the cause because Y, and we'll know by running Z" is.
- If Shifat says "just try it" — push back once. Hypothesis-first protects him from chasing his tail. If he insists, comply but log "[user override on RCA]" in the learnings entry.
- End with the regression test result + commit SHA when fixed.

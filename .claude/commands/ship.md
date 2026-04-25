---
description: Pre-ship checklist for solo builders. Tests, review, env vars, README, monitoring, rate limits, CHANGELOG. Then push or PR.
argument-hint: <optional commit message hint>
---

You are running `/ship` for Shifat — solo, part-time builder. No team review readiness dashboard, no version queue, no four-tier review pipeline. Just the checklist that catches what a solo dev forgets when shipping at midnight.

## Step 1 — Sanity check

```bash
git status
git log --oneline -5
BRANCH=$(git branch --show-current)
echo "Branch: $BRANCH"
```

If working tree is dirty, ask Shifat whether to stage everything, commit work-in-progress first, or stash. Don't auto-stage.

If on `main` / `master` and the project has any collaborators (check `git log --pretty='%ae' | sort -u | wc -l` > 1 or there's a remote with a PR-based workflow), insist on a feature branch.

## Step 2 — The seven gates (run sequentially, fail-fast)

Each gate either passes, has a fix-it suggestion, or asks Shifat to confirm a deviation. If a gate fails and the fix is non-trivial, stop the ship flow there.

### Gate 1 — Tests pass

Read `CLAUDE.md` for the project test command. Look for a `Conventions` section with `Test command:` or similar. If not found, ask Shifat once, then write the answer back to `CLAUDE.md` so this never asks again.

Run the test command. If anything fails, stop. Don't ship broken tests.

### Gate 2 — Code review

Run `/review` against the base branch. If `/review` returns blocking issues, stop. Tell Shifat to fix them. After he fixes, he can re-run `/ship`.

### Gate 3 — ENV vars documented

Check the diff for new `process.env.X`, `System.getenv("X")`, `Bun.env.X`, `dotenv` reads, etc. For each new env var, confirm it's listed in `.env.example` (or `application.properties.example`, `.env.template` — whatever the project convention is). If missing, add it with a placeholder value. Never copy a real secret into the example file.

### Gate 4 — README freshness

If the diff changed user-visible behavior (added a CLI command, added an API endpoint that's documented in README, changed setup steps), confirm README is updated. If not, ask Shifat: update now, or skip with a reason?

### Gate 5 — Error monitoring

If the diff added a new public endpoint, a background job, or a long-running operation, check whether an error monitoring tool is wired up (Sentry, Logtail, DataDog, CloudWatch, console.error to a log aggregator). Look for the SDK import or config. If absent, leave a `// TODO: error monitoring` comment near the new code path AND tell Shifat one-liner where it is, so it's visible.

### Gate 6 — Rate limiting on public endpoints

For any new public endpoint added in the diff (especially auth, signup, password reset, AI/LLM-call, anything that costs money per request), confirm rate limiting is in place. Look for middleware like `express-rate-limit`, `@nestjs/throttler`, Spring's `@RateLimiter`, AWS API Gateway throttle, etc. If missing on a public endpoint, stop and ask Shifat. This is the cheapest way to wake up to a $4000 OpenAI bill.

### Gate 7 — CHANGELOG entry

Check if `CHANGELOG.md` exists. If yes, append a 2-line entry at the top under a new version heading:

```markdown
## YYYY-MM-DD — <one-line what shipped>

<one sentence on who this helps and what they can now do>
```

If `CHANGELOG.md` doesn't exist, ask Shifat once whether to start one. If he says no, set a marker (`.claude/.no-changelog`) so this never asks again.

## Step 3 — Bump version (if applicable)

If `VERSION` or a version field in `package.json` / `pom.xml` / `pubspec.yaml` exists, bump it. Default to **patch** unless Shifat says otherwise or this is genuinely a feature release. Use plain semver (`1.2.3`), not 4-component encoding.

If no version file exists, skip silently.

## Step 4 — Commit and push

If there are unstaged changes from the gates above (env example, CHANGELOG, version bump), stage them by name (NEVER `git add .` or `git add -A`). Make a commit using Conventional Commits style:

```
<type>: <subject>

<body if needed — what changed and why, max 5 lines>
```

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`. Use the user's commit message hint from `$ARGUMENTS` if provided.

Then:

```bash
git push -u origin "$BRANCH"
```

## Step 5 — PR or direct merge

Check if the project has a PR-based workflow. Signals:
- `.github/workflows/` exists and has CI on PRs
- Branch protection rules (try `gh api repos/.../branches/main/protection` if `gh` is available)
- The repo has multiple committers in recent history
- Shifat is on a feature branch that's not main

If PR workflow detected, run `gh pr create` with a body summarizing what shipped. If solo personal repo and Shifat is on main, no PR needed — already pushed.

Don't auto-merge a PR. Surface the URL and let him decide.

## Step 6 — Output a one-screen summary

End with a terse summary:

```
Shipped <short description>
- Branch: <branch> @ <short SHA>
- Tests: <N passed / time>
- Review: <clean / N nits>
- Version: <old> → <new>
- PR: <URL or "direct push, no PR">
```

## Voice rules

- Fail-fast. If a gate fails, stop and surface it. Don't chain through 7 failures.
- Never skip a gate silently. If you skip one (e.g., no public endpoints in the diff so Gate 6 is N/A), say so in one line.
- Don't open browser tabs. Just print the PR URL — Shifat clicks it.
- If the diff is huge (>500 lines), ask if it should be split into multiple PRs before shipping. Solo doesn't excuse a 2000-line dump.

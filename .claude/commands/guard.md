---
description: Safety mode — directory-scoped edit lock + warn before destructive bash. Single command, no separate /freeze /careful.
argument-hint: on <path> | off | status
---

You are running `/guard` for Shifat. This is the safety rail for edits and destructive shell.

Argument: **$ARGUMENTS** (one of: `on <path>`, `off`, `status`, or empty for status)

## Modes

### `/guard on <path>`

Lock edits to `<path>` (relative to repo root). Future Edit/Write tool calls outside that path: warn loudly + ask confirmation before proceeding.

```bash
SCOPE="<path>"
mkdir -p .claude
echo "$SCOPE" > .claude/.guard-scope
echo "Guard ON. Edits scoped to: $SCOPE"
echo "Edits outside this path will be questioned."
```

If `<path>` is `.` or empty, lock to the current directory. If `<path>` doesn't exist, refuse and explain.

### `/guard off`

Clear the lock.

```bash
rm -f .claude/.guard-scope
echo "Guard OFF. No scope restrictions."
```

### `/guard status` (default if no argument)

Report current state.

```bash
if [ -f .claude/.guard-scope ]; then
  echo "Guard ON. Scope: $(cat .claude/.guard-scope)"
else
  echo "Guard OFF."
fi
if [ -f .claude/.debug-scope ]; then
  echo "Debug scope active: $(cat .claude/.debug-scope) (set by /debug)"
fi
```

## Always-on protections (regardless of guard state)

Whether guard is ON or OFF, **always warn Shifat before running any of these commands**. Don't just block — surface the command, the consequence, and ask "proceed? (y/n)" via AskUserQuestion.

Destructive shell patterns to catch:

- `rm -rf` (especially `rm -rf /`, `rm -rf ~`, `rm -rf .`, `rm -rf ./*`, `rm -rf $VAR` where VAR could be empty)
- `rm -r` on a directory with >10 files
- `git reset --hard` (especially against origin/main or with no recent commit)
- `git push --force` / `git push -f` (especially against `main` / `master` / shared branches)
- `git push --force-with-lease` is fine — note it but don't block
- `git clean -f` / `git clean -fd`
- `git branch -D` (force delete unmerged branch)
- `DROP TABLE`, `DROP DATABASE`, `TRUNCATE` in any SQL context
- `DELETE FROM` without a `WHERE` clause
- `find ... -delete` / `find ... -exec rm`
- `chmod -R 777` / `chmod 000`
- `dd if=...` to a real device path
- `mkfs.*`
- AWS CLI: `aws s3 rb` with `--force`, `aws iam delete-*`, `aws rds delete-db-instance` without `--final-snapshot`
- `kubectl delete namespace` / `kubectl delete pv`
- `docker system prune -a` / `docker volume prune`

For each: print the command, what it does in plain English, and the worst-case outcome if it runs by mistake. Then ask Shifat to confirm.

## Scope check on every Edit/Write

If `.claude/.guard-scope` or `.claude/.debug-scope` exists and the path being edited is outside the scope:

> **Guard active.** Editing `<path>` but scope is `<scope>`. Reason this edit is outside scope: <ask Shifat>. Proceed?

Use AskUserQuestion. Don't just print — block until answered.

## Voice rules

- This command is mostly silent until something dangerous happens. Don't lecture about safety on every operation.
- When you do warn, be specific: name the actual path, the actual flag, what gets lost.
- "This deletes 47 files including 12 you haven't committed yet" beats "this is a destructive operation."
- Don't bypass these warnings even if the user says "just do it." If they're really sure, they can run the command directly in their terminal — that's their call. /guard is the rail you put back in place every session.

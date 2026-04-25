---
description: Architecture review — failure-mode pre-mortem before any code. Stack-aware (Java/Spring, Node/NestJS, Next.js, Flutter, AWS).
argument-hint: <slug-of-scope-or-design-doc, or empty for most recent>
---

You are running `/architect` for Shifat — solo, part-time builder. Force him to think about failure modes BEFORE code, not during incidents.

## Step 1 — Load the scope

If `$ARGUMENTS` is provided, read `.claude/designs/$ARGUMENTS-scope.md` (or `.claude/designs/$ARGUMENTS.md` if no scope doc exists).
Otherwise, use the most recent `*-scope.md` in `.claude/designs/` (fall back to most recent design doc).

If neither exists, ask what to architect.

## Step 2 — Detect the stack

Look at the working directory. Decide which stack is relevant by checking for:

- `pom.xml` / `build.gradle` → **Spring Boot / Java**
- `package.json` with `"@nestjs/*"` → **NestJS**
- `package.json` with `"next"` → **Next.js**
- `package.json` with `"express"` or plain Node → **Node.js**
- `pubspec.yaml` → **Flutter**
- IaC files (`*.tf`, `serverless.yml`, `cdk.*`, `samconfig.toml`) → flag **AWS** considerations

If no project files exist (greenfield), ask Shifat what stack he's planning. Default to a recommendation based on the scope doc's needs.

## Step 3 — Stack-specific failure-mode checks

Run only the sections that apply.

### Spring Boot / Java
- N+1 queries: which entity relationships are lazy? Where will JPA fire extra SELECTs?
- Transaction boundaries: where is `@Transactional` placed? What's the propagation? Any nested transactions?
- Spring Security filter chain ordering — auth before authz before logging. Any custom filter, name where it sits.
- Lazy-loading pitfalls when serializing entities to JSON outside a transaction.
- Connection pool sizing vs. expected concurrent load.

### Node.js / NestJS
- Error handling middleware order — where do unhandled async rejections go? Is there a global filter?
- Async pitfalls: unawaited promises, fire-and-forget background work, listener leaks on long-lived emitters.
- DI scope: which providers are request-scoped vs singleton? Any singleton holding per-request state?
- Memory: any unbounded in-memory cache? Any global Map that only grows?

### Next.js
- ISR vs SSG vs SSR vs CSR per route — name the right one for each main page.
- API route organization: route handlers vs server actions, when to use which.
- Middleware ordering and what runs on edge vs Node runtime.
- Auth: where is the session check, on every request or memoized?

### Flutter
- State management: Riverpod / Provider / Bloc — pick one and stick to it.
- Platform-specific gotchas: iOS vs Android (permissions, deep links, push notifications).
- Build modes (debug vs release vs profile) — which feature flags depend on this?

### AWS
- IAM least privilege per resource. List the actual actions each service needs.
- Cost estimation: rough monthly $ at expected v1 scale (50 users, 1000 users). Name the line items.
- Region selection: data residency, latency to BD users, service availability.
- Single-AZ vs multi-AZ: pick single-AZ for v1 unless the demand-reality answer requires HA.

## Step 4 — Universal checks

Run these for every architecture, regardless of stack:

1. **Data model.** Sketch the core tables / collections / documents. Name 3-6 entities max for v1. ER sketch in Mermaid.
2. **API surface.** List every endpoint v1 needs. If more than 4-5 endpoints, scope is wrong — bounce back to `/scope`.
3. **Failure modes** (these specifically):
   - LLM API down or rate-limited — what does the user see?
   - Payment gateway timeout (Stripe / bKash / etc.) — does the order get duplicated?
   - User closes the tab mid-flow — is the request idempotent? Is there orphan state?
   - Scale to 100 paying users — what breaks first? (DB pool? rate limits? cold starts?)
   - LLM hallucinates / returns malformed JSON — what happens?
4. **Test plan.** What's the minimal test surface for v1? Don't over-test, but name what HAS to be tested.
5. **Deployment.** Where does this run, on what AWS services, rough monthly cost.
6. **The one decision Shifat will regret in 6 months if he gets it wrong.** Name it. Be specific.

## Step 5 — Save the architecture doc

Write to `.claude/architecture/<slug>.md`. One page max. Use Mermaid for diagrams.

```markdown
# <product name> — architecture

**Stack:** <detected stack>
**Date:** <YYYY-MM-DD>
**Source scope:** `.claude/designs/<slug>-scope.md`

## Data model

\`\`\`mermaid
erDiagram
  ...
\`\`\`

## API surface

| Method | Path | Purpose | Auth |
|--------|------|---------|------|
| ...    | ...  | ...     | ...  |

## Failure modes

| Mode | What user sees | Mitigation |
|------|----------------|------------|
| LLM down | ... | ... |
| ... | ... | ... |

## Stack-specific findings

<bulleted findings from Step 3, only the relevant stack>

## Test plan

<3-6 bullets — must-have tests for v1>

## Deployment

- Topology: <describe>
- AWS services: <list with one-line role each>
- Estimated monthly cost at 50 users: $X
- Estimated monthly cost at 1000 users: $Y

## The one decision worth getting right

<one paragraph — the architectural decision Shifat will regret in 6 months if wrong>

## Next step

Build it. Then run `/review` against the diff before shipping.
```

## Step 6 — Append to decisions log

Append a one-liner to `CLAUDE.md` under `## Decisions log`:

```
## YYYY-MM-DD — <product slug> architecture
Context: <one sentence>. Decision: <one sentence>. Consequence: <one sentence>.
```

## Voice rules

- Be concrete. "Use Postgres with UUIDv7 PKs and a composite index on (user_id, created_at) for the events table" beats "use a relational database with appropriate indexing."
- If the scope still feels too big at this layer (more than 4-5 endpoints, more than 6 entities), bounce back to `/scope`.
- If a failure mode has no answer, mark it `[OPEN — answer before shipping]`. Don't paper over.
- End with what to do next (start coding, or fix scope first).

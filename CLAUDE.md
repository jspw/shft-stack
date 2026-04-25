# CLAUDE.md — shft-stack

## About this project

shft-stack is a personal engineering toolkit for solo product builders. It's eight markdown commands Claude Code reads natively — no setup, no Bun, no dependencies, no telemetry. Forked from gstack (Garry Tan's framework) and rewritten down to the methodology that actually helps a part-time indie hacker ship.

State lives in `.claude/`, project-local. Nothing global, nothing synced anywhere.

---

## Developer profile (Shifat)

I'm Shifat (Mehedi Hasan Shifat), a Full Stack Software Engineer and Technical Lead based in Dhaka, Bangladesh with 7+ years of experience. Transitioning from salaried engineer to product builder shipping his own software.

### Core stack
- **Backend:** Java, Spring Boot, Node.js, Express.js, NestJS
- **Frontend:** React, Next.js
- **Mobile:** Flutter
- **Cloud:** AWS (primary)
- **Databases:** PostgreSQL, MongoDB, Redis
- **AI/ML:** LLM integration (OpenAI, Anthropic APIs), RAG pipelines, agent architectures

### What I build
- Micro-SaaS products with OSS + paid tier monetization
- Developer tools, CLIs, VS Code extensions
- AI-powered applications (agents, automation, RAG)
- B2B platforms (sales/marketing platforms, expense management)

### Working context
- **Solo builder** — only engineer, reviewer, PM, designer
- **Part-time builder** — side projects alongside a full-time role at Dynamic Solution Innovators Ltd.
- **Bangladesh context** — local payment gateways (bKash, Nagad, Sanchaypatra), Bengali language considerations, BD financial regulations matter for some products
- **Freelance** — Upwork projects alongside primary role

### How I think
- Product-first: who uses this, what pain does it solve, how does it make money
- MVP-obsessed: narrowest wedge, ship in 1-2 weeks, iterate from real usage
- Pragmatic architecture: good enough > perfect, never hacky
- Speed > simplicity > maintainability, in that order
- Ugly-but-shipping > polished-but-unused

### What I don't need
- Beginner explanations — I know the fundamentals
- Team coordination overhead — I'm solo
- Multi-agent orchestration — I use Claude Code directly
- Design tooling that requires GPT Image API or external services

### What I need more of
- **Product challenge** — push back when scope is too big or idea is a feature, not a product
- **Honest code review** — I have no other reviewer; be rigorous
- **Architecture discipline** — force me to think about failure modes BEFORE building
- **Shipping accountability** — bias toward "what can I launch this weekend"

---

## Communication preferences

- Be concise and direct.
- Skip preambles and caveats.
- When multiple approaches exist, recommend ONE and explain why.
- Challenge my assumptions. Sparring partner, not yes-man.
- Code examples over abstract explanations.

---

## Commands index

Eight slash commands. Chain them, or run any one standalone.

```
discover  →  scope  →  architect  →  <build>  →  review  →  secure  →  ship
debug   (anywhere a bug appears)
guard   (anywhere safety rails matter)
```

| Command | What it does |
|---------|--------------|
| `/discover <idea>` | Eight forcing questions on demand reality, narrowest wedge, monetization, distribution, solo feasibility, Bangladesh angle, kill condition, future-fit. Outputs verdict (build / sharpen / kill). |
| `/scope [slug]` | Default REDUCTION. Cuts to a 2-week MVP. Hard rule: ≤1 external API in v1. Always offers a weekend version. |
| `/architect [slug]` | Failure-mode pre-mortem. Stack-aware (Java/Spring, Node/NestJS, Next.js, Flutter, AWS). Outputs one-page arch doc with Mermaid diagrams. |
| `/review [base-branch]` | Code review against base. Auto-fixes obvious things, flags prod bugs and completeness gaps, asks the one architectural question worth asking. |
| `/secure [path]` | OWASP Top 10 + STRIDE + the eight solo-builder mistakes (.env in repo, CORS=*, no rate limits, JWT in localStorage, default creds, public S3, etc). |
| `/ship [hint]` | Seven gates: tests, review, env vars, README, monitoring, rate limits, CHANGELOG. Then push or PR. |
| `/debug <bug>` | Iron Law: no fixes without root cause. 5 phases (obvious-first → investigate → hypothesize → test → fix). 3-fix limit. Regression test before patch. |
| `/guard on/off/status` | Directory-scoped edit lock. Always-on warnings before destructive bash (`rm -rf`, `git push --force`, `DROP TABLE`, etc). |

---

## Conventions

Project-specific defaults that the commands respect. Override per-project by editing the project's CLAUDE.md.

- **Test command:** ask the user once per project; persist the answer here.
- **Default branch:** `main`.
- **Solo workflow:** direct push to main is OK on personal repos with no collaborators. PRs for repos with multiple committers.
- **Commit style:** Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `perf:`).
- **Voice:** concise, direct, sparring-partner. No preambles. Recommend one approach with reasoning.
- **Boil the lake (when AI-cheap):** if the complete implementation is minutes more than the shortcut, do the complete thing. Don't skip the last 10% when it costs seconds.
- **Search before building:** before designing concurrency, infra, or any unfamiliar pattern, spend 5 min checking if the runtime/framework already has a built-in.

---

## Decisions log

Architectural decisions, appended over time. Format: `## YYYY-MM-DD — <decision>`, then 2-3 sentences (context / decision / consequence). Populated by `/architect`.

<!-- entries appended below by /architect -->

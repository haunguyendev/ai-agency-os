# AI Agency OS

A professional starter project for running AI agents like a managed delivery organization instead of a noisy chat swarm.

## What it is
AI Agency OS is an opinionated operating model for AI-assisted product delivery.

It helps founders, solo builders, and small teams run AI agents with:
- role clarity
- workstream ownership
- planning discipline
- independent review
- release hygiene

This project is intentionally lightweight. It is not an agent platform. It is the management layer you can adopt before building one.

## Core ideas
- **One agent, one main responsibility**
- **Planning, execution, review, and release stay separate**
- **Every feature passes explicit control gates**
- **Operators manage the system; executors do the work**
- **Evidence matters more than confidence**

## Included in this repo
### Landing page
- `index.html`
- `styles.css`

### Core operating docs
- `docs/ORG-CHART.md`
- `docs/OPERATING-MANUAL.md`
- `docs/PROMPT-PACK.md`
- `docs/FEATURE-BRIEF-TEMPLATE.md`
- `docs/RUNBOOKS.md`
- `docs/EXECUTION-TEMPLATES.md`
- `docs/PROJECT-VISION.md`
- `docs/ROADMAP.md`

## Suggested operating flow
1. Owner submits a brief
2. Operator clarifies scope and selects the right runbook
3. PM / Tech Lead turn intent into a work plan
4. Specialists execute within ownership boundaries
5. QA / Review validates output independently
6. Release Manager prepares a clean handoff

## Who this is for
- founders managing AI coding workflows
- solo builders acting as operator + product lead
- teams using Claude Code or similar tools to ship features faster
- operators who want a repeatable internal AI delivery playbook

## Open locally
This is a plain HTML/CSS project.

Open `index.html` directly in a browser, or run:

```bash
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.

## Why this project exists
Most AI agent workflows fail for boring reasons:
- unclear ownership
- weak planning
- no independent review
- no professional handoff
- no real definition of done

AI Agency OS exists to fix those boring problems first.

## Roadmap
See `docs/ROADMAP.md`.

## License
MIT

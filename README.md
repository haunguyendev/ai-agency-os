# AI Agency OS

A professional starter project for running AI agents like a managed delivery team instead of a loose chat swarm.

## What this project contains
- A polished landing page (`index.html`, `styles.css`)
- Core agency operating docs in `docs/`
- A reusable operating model for feature delivery, bugfixing, refactors, and sensitive changes

## Core ideas
- One agent, one main responsibility
- Planning, execution, review, and release are separated
- Every feature passes explicit control gates
- Operators manage the system; executors do the work
- Evidence matters more than confidence

## Docs
- `docs/ORG-CHART.md`
- `docs/OPERATING-MANUAL.md`
- `docs/PROMPT-PACK.md`
- `docs/FEATURE-BRIEF-TEMPLATE.md`
- `docs/RUNBOOKS.md`

## Open locally
Because this project is plain HTML/CSS, you can open `index.html` directly in a browser.

If you want a local server:

```bash
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.

## Recommended next step
Use the docs in this repo as your baseline operating system, then adapt prompts, runbooks, and quality gates to your own product stack.

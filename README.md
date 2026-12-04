# Learning Agentic Code

**Learn to program by directing AI agents — starting with [Hermes](https://github.com/NousResearch/hermes-agent).**

A hands-on curriculum for graduate students and researchers (written with ecology &amp; evolution
students in mind, but general to anyone), teaching the skills that matter **now that code is cheap
to generate**: how to *specify*, *design*, *build in pieces*, and *review* — with an AI agent doing
most of the typing and a human owning the outcome.

You learn by doing: **we push principles and exercises, you pull them, do the work with your agent,
push your result, and we review it.** Each exercise produces a small but real deliverable.

---

## Who this is for

- PhD / MSc students in ecology, evolution, and quantitative biology who need to write software
  (analyses, pipelines, models, small tools) but were never taught to *engineer* it.
- Anyone who can already script a bit and wants to level up to directing an agent safely.
- You do **not** need a GPU, a cluster, or money: a laptop and a free/cheap model are enough.

## What you will learn

By the end you will be able to:

- Write a **specification** before generating code, instead of "generate first, clarify later".
- **Design** a small system (architecture, data model, decisions) with explicit trade-offs.
- **Direct an agent** in small, well-contexted steps instead of one giant prompt.
- **Review everything** you integrate — including using a *second, clean* agent session to review the
  first (the DiDAL pattern), with the human deciding.
- Manage **context and cost**: keep the prompt cache stable, keep the knowledgebase out of the prompt,
  measure before and after.
- **Ship** something small and honest, with a reproducible check that proves it works.

## How the course works

1. **Fork or clone** this repo.
2. Read `docs/` — the principles and the full software lifecycle.
3. Do the exercises under `exercises/` **in order**, using Hermes as your pair.
4. Each exercise asks for a **deliverable** (a spec, an ADR, some code, a review report, a metric).
5. Open a **pull request** with your deliverable. We review it against the **review rubric**
   (`templates/REVIEW_CHECKLIST.md`) — the same way the work would be reviewed in a real project.
6. Iterate. The point is the loop: **spec → build → review → fix → commit**.

> The single most important habit in this repo: **never merge anything you cannot explain to another
> person, and never trust a claim you have not reproduced yourself.**

## Prerequisites

- A terminal (Linux, macOS, or WSL2 on Windows).
- Python 3.11+.
- Hermes installed and pointed at any provider (see `docs/03-working-with-hermes.md` for setup).

## Quick start

```bash
# 1. Install Hermes (see docs/03 for details and provider options)
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc

# 2. Clone this repo
git clone https://github.com/alrobles/learning-agentic-code
cd learning-agentic-code

# 3. Start with the first exercise
cat exercises/00-setup/README.md
```

## Repository map

```
docs/            The principles, the full development lifecycle, and how to work with Hermes
exercises/       Numbered, hands-on tasks that build on each other (start at 00)
templates/       SPEC, ADR, project-pack and review-checklist templates you will reuse
AGENTS.md        Instructions for the agent working inside this repo
CONTRIBUTING.md  How to submit your work and how it is reviewed
```

## Ground rules

- **Specify before you generate.** Nothing gets built without a spec.
- **Design before you build.** Structure first, code second.
- **Build in pieces.** Small, context-rich steps — never one monolithic prompt.
- **Review everything.** If you can't explain it, don't integrate it. Design for failure.
- **The human decides.** The agent proposes; you own the result.
- **Measure.** Cost, correctness, and reproducibility are checked, not assumed.

## License

Documentation is released under **CC BY 4.0**. Code is released under the **MIT License**.
See `LICENSE`.

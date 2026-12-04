# 3. Working with Hermes

Hermes is a terminal-based AI agent that runs a full agent loop: it calls tools (shell, file edits,
web, code execution) to get real work done. This guide is the minimum you need to use it as your pair
programmer for the exercises.

Full docs: <https://hermes-agent.nousresearch.com/docs>. This file is a fast, practical subset.

---

## Install

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc
hermes            # interactive chat
```

On Windows, run Hermes inside **WSL2** (it behaves like Linux there). See the docs' WSL guide for the
`systemd` and filesystem notes.

## Pick a provider and model

Cheapest sane default: a low-cost, capable model. Configure with the wizard:

```bash
hermes model         # interactive picker
hermes config        # show current config
hermes doctor        # check nothing is broken
```

You can start a session with a specific model or provider:

```bash
hermes chat -q "Explain what a data model is in one sentence" --provider <name> -m <model>
```

Keep model cost proportional to the task. Do not use a large model to do `grep`.

## The interface you will actually use

- **Interactive session:** `hermes` — type a request, it works, it responds.
- **One-shot:** `hermes chat -q "<request>"` — for a single, non-interactive task.
- **In-session slash commands:** `/new` (fresh session), `/model` (switch), `/reasoning` (thinking
  effort), `/usage` (token usage), `/help`.

## Prompt patterns that work

**Spec-first prompt (use this constantly):**

> I want to write a script that &lt;goal&gt;. Before writing any code, write a short specification:
> goal, inputs, outputs, constraints, non-goals, definition of done, and failure modes. Then stop and
> wait for my approval.

**Design-first prompt:**

> Given this spec (paste it), propose two ways to structure this code — modules and boundaries — with
> the pros and cons of each. Don't write code yet. I'll choose.

**Small-step build prompt:**

> Implement step 1 only: &lt;one unit&gt;. Keep it to the smallest reviewable change and tell me
> exactly how to test it.

**Independent-review prompt (the DiDAL move) — start a NEW session for this:**

> Here is a spec and a diff (paste both). You did not write this code. Find what is wrong: bugs,
> unmet requirements, silent failures, unexplained logic. List findings; do not rewrite yet.

## The agent's tools (what it can do on your machine)

Hermes can run shell commands, read/edit files, search the codebase, fetch web pages, and run sandboxed
Python. That power is the point — and the risk. Two habits:

- **Confirm scope before side effects.** If the agent is about to write files, delete something, or
  push, make sure you asked for exactly that.
- **Never put secrets in a prompt or the repo.** Keys belong in your Hermes `.env`
  (`hermes config env-path`), never in a file you commit.

## Roles, clearly

- **You** own the goal, the design decisions, and the final accept/reject.
- **Hermes** proposes, implements, and reviews — fast, tireless, and confidently wrong sometimes.
- **A second, clean session** reviews the first. Then **you** decide.

This is the whole method. Everything else is detail.

Next: [4. Context and Cost](04-context-and-cost.md) →

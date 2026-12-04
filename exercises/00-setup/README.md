# Exercise 00 — Setup &amp; first contact

**Objective:** get Hermes running and prove it can do real work on your machine.

**Why:** before any design or code, you must have a working agent loop you can trust to run commands
and produce files. This exercise removes that variable.

## Task

1. Install Hermes and start a session (see [`docs/03-working-with-hermes.md`](../../docs/03-working-with-hermes.md)).
2. Configure a provider and model (`hermes model`, `hermes doctor`).
3. Run a **one-shot** query that produces a real artifact:
   ```bash
   hermes chat -q "Create a file hello.py that prints 'hello, agentic coder' and run it." 
   ```
4. From **inside a session**, ask Hermes to create an `exercises/00-setup/notes/` folder and write a
   file describing what it did.
5. Practice the DiDAL move: open a **second** session and ask it to list anything suspicious about what
   the first session produced.

## Deliverable

`exercises/00-setup/notes/setup.md` containing:

- The exact commands you ran and the Hermes version (`hermes --version`).
- Which provider/model you chose and **why** (one line).
- The output of `hermes doctor`.
- One thing the second session flagged about the first.

## How it is reviewed

- Does the repo contain the files the agent claims it created?
- Is the setup reproducible from your notes on a different machine?

## Stretch

- Turn on cost display (`hermes config set display.show_cost true`) and note the cost of these turns.

# 5. Glossary

Short, plain-language definitions of the terms used across this repo.

- **Agent** — a program that runs a loop: it calls a language model, runs tools (shell, file edit,
  search, code), and repeats until the task is done. Hermes is an agent.
- **Agentic coding** — writing software by *directing* an agent rather than typing every line yourself.
- **Spec (specification)** — a written contract for a piece of work: goal, inputs, outputs,
  constraints, non-goals, definition of done, failure modes. Written **before** code.
- **Spec-driven development** — a workflow where the spec comes first and the code is judged against it.
- **ADR (Architecture Decision Record)** — a short document recording one significant decision:
  Context, Decision, Consequences. Keeps the *why* for later.
- **Architecture** — how a system is divided into parts and how those parts talk to each other.
- **Data model** — the shape of the data: fields, types, units, keys, missing-value rules, invariants.
- **Invariant** — a property that must always hold (e.g. "no duplicate ids").
- **Fail closed** — on an error or an ambiguous state, deny/stop instead of proceeding. The safe default.
- **Design for failure** — deciding up front what happens when things go wrong (bad input, missing
  file, network down), instead of assuming success.
- **Definition of done** — the observable check that proves a piece of work is complete.
- **Prompt** — the text you give the model. In agentic coding, a *step-sized* instruction, not a monolith.
- **Context window** — the total text a model can see at once (input + output). Bigger context = more
  expensive, per turn.
- **Prompt cache / cache hit** — a provider feature that charges much less for an unchanged, repeated
  prefix of the prompt. Keep the prefix stable to benefit.
- **Token** — the unit models read and bill by (roughly a word-piece). Input, output, and "reasoning"
  tokens can cost different amounts.
- **Reasoning effort** — a dial on "thinking" models controlling how much internal reasoning they spend
  (costs output tokens).
- **Tool** — an action the agent can take (run a command, edit a file, search). Tools are exposed to the
  model as schemas, often on every call.
- **Toolset** — a named bundle of tools; disabling unused ones shrinks every request.
- **DiDAL** — a two-pass review pattern: one agent implements, a **second, clean** agent reviews, and
  the human decides. Independent review, by design.
- **Session** — one conversation with the agent. A fresh session has a fresh context (and a fresh cache).
- **Commit** — a saved unit of work in git, ideally one logical change with a message saying what and why.
- **Pull request (PR)** — a proposed set of changes to a repository, reviewed before merging.
- **Reproducibility** — the ability to re-obtain a result: exact commands, inputs, and versions recorded.
- **Provenance** — where data or an artifact came from, when, and under what terms.

Previous: [4. Context and Cost](04-context-and-cost.md) · Back to [README](../README.md)

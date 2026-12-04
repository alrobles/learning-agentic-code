# 4. Context and Cost

An agent re-sends its **entire context** to the model on every turn. So the cost of a session is
roughly:

```
cost ≈ (number of turns) × (size of the live context)
```

Two consequences drive everything below: a big context is expensive, and *how* the provider bills that
context matters. Learn to manage both, and you can use agents heavily without a big bill.

---

## 1. The prompt cache is the biggest lever

Most providers charge far less for input tokens that repeat an **unchanged prefix** (a "cache hit").
On one provider, a cache hit cost **50× less** than a cache miss. That means:

- **Keep the prefix stable.** Do not change the model, the tools, or the system prompt *mid-session* —
  each change rebuilds the prompt and turns the next turn into a full-price miss.
- **Prefer long, continuous sessions** over many short ones: the prefix gets cached and reused cheaply.
- **Do not create or edit skills/memory files in the middle of a long session** — it invalidates the
  cached prefix.

Practical: run `hermes config set display.show_cost true` to see cost in the status bar, and watch
cache-read vs. cache-miss. Lots of misses means you are breaking the cache.

## 2. Keep the knowledgebase OUT of the prompt

A repository of docs is **free at rest** — it costs nothing until you load it. What costs is dumping
raw content into the conversation:

- When you inventory a directory or search a big tree, **write the result to a file** and report a
  short summary + path. A full listing of a large filesystem can be tens of thousands of tokens.
- Load documents **selectively**, on demand. Do not paste whole large files; ask for the relevant
  section.
- Keep an index (a one-line summary per doc) and fetch the body only when you need it.

## 3. Fewer tools = smaller fixed cost

On many agents, **every tool's schema is sent on every call**. Disabling toolsets you are not using
shrinks every single request. In Hermes:

```bash
hermes tools list
hermes tools          # toggle toolsets
```

(Takes effect in a new session — `/new`.)

## 4. Cap the runaway

- Set a **turn ceiling** so a loop cannot run away: `hermes config set agent.max_turns 40`.
- Limit expensive tools per turn where the agent supports it (searches, subagents).
- Prefer `grep`/`find` over loading huge files; prefer one precise query over many broad ones.

## 5. Reasoning effort is a cost dial

"Thinking" models spend **output tokens** on reasoning, billed at the output rate — the most expensive
token class. Use the middle setting for most work, the top setting only when the task truly needs it
(hard multi-step reasoning), and the low setting for cheap/simple tasks. Don't jump straight to maximum.

## 6. Measure, then decide

Do not guess the savings — measure them:

- `hermes insights` (usage analytics), `/usage` (per-session tokens), `display.show_cost` (live).
- Track: cache-read vs. cache-miss, average input size per turn, cost per session.
- Change **one** thing, measure, and keep only the changes that help.

> The rule: **do not confuse a cheap cache-hit for a cheap context.** A cached prefix still grows, and
> every turn re-sends the whole thing. Keep the *live* context small, and keep the *prefix* stable.

Previous: [3. Working with Hermes](03-working-with-hermes.md) · Next: [5. Glossary](05-glossary.md) →

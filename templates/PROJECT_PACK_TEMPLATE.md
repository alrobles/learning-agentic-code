# &lt;project&gt;

> Minimal, verified project context. Keep it under ~1.5 KB. One per project.

estado: &lt;one line, with the date you verified it&gt;
dónde: &lt;local path (branch @ head, N dirty) · remote path if any&gt;
repos: &lt;exact repo names: prod | devel&gt;
datos: &lt;where the data lives and its size; mark if purgeable/cache&gt;
docs: &lt;the relevant doc ids, or the in-repo doc that is authoritative&gt;
siguiente: &lt;the next concrete action&gt;
riesgos: &lt;what breaks if someone touches this&gt;

## Rules

- If a fact is not verified today, write it as `(unverified, <date>)` — never as true.
- One fact, one source. If this pack and a doc disagree, the verified pack wins.
- Distinguish durable storage from purgeable scratch; a pack that hides the difference is a trap.

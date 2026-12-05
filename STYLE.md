# Chapter style guide

Internal rules for every page under `book/`. Chapter 1 is the reference implementation of
the style; read it before writing a new chapter.

## Structure

1. `# <Chapter title>`
2. A one-line header block: chapter number, link to the runnable crate (upstream), and the
   upstream page.
3. **What this chapter adds** — one paragraph, ending state included.
4. **Before you start** — 3–6 bullets: what earlier code this builds on.
5. **Theory** — subsections numbered `N.1`, `N.2`, …; prose and ASCII diagrams only. No
   code in this part.
6. **The code, in order** — numbered subsections, each a snippet then bullets. Snippets are
   ≤ 20 lines. Never introduce a symbol before its snippet without one sentence of what it
   is.
7. **Putting it together** — a short runtime flow (ASCII) and where the new code sits.
8. **Run it** — what the result looks like, how to verify, common errors.
9. **Web notes** — 2–5 bullets, only if the wasm build differs.
10. **Exercises** — 2–4, answerable from the chapter.
11. **What's next** — one paragraph.

Footer links: `[← Previous](0X-....md) · [Next: ... →](0Y-....md)`.

## Voice

- Direct, second person, present tense. "You create the instance" not "we will now be
  creating".
- Explain *why* before *how* at each step. A line of code without a stated purpose is a
  bug in the page.
- No marketing, no "simply", no "obviously", no exclamation marks.
- American spelling (`color`, `behavior`, `initialize`, `serialize`).
- Assume C++ knowledge; do not assume Rust knowledge.

## Code rules

- Copy code from `.upstream/code/<...>/src/lib.rs` (and shader files). Do not invent API
  calls or "improve" signatures.
- You may drop `#[cfg(target_arch = "wasm32")]` blocks and `webgl`-only branches from the
  walkthrough; list the deltas under **Web notes**.
- Never present more than ~20 lines before explaining them.
- Bullets after a snippet are keyed on the symbol: `` `config.format` — … ``.
- If a snippet is an excerpt, say so: "`// ...` marks unchanged code".
- Do not claim anything was compiled or run. The pages describe behavior, not test results.

## Formatting

- Snippets fenced as `rust`, `wgsl`, `toml`, `text`.
- Diagrams in `text` fences, ASCII only, no Mermaid or images.
- Rust-for-C++ asides are block quotes starting with a bold heading:
  `> **Rust for C++ — \`Arc<T>\`**` followed by `> ` lines.
- Tables are fine for API surfaces and comparisons; keep them narrow.
- Cross-links use relative paths (`../beginner/04-buffer.md`).
- Word count: 1,500–3,000 per chapter. Depth comes from explaining each line, not from padding.

## Cutting

- One bullet per line, one clause where possible: `` `&mut self` — mutable borrow; a non-`const` method. ``
- No previews, no recaps. Do not say what the next section will say, and do not summarize a
  snippet before the bullets.
- No motivation paragraphs, metaphors, or "it is worth noting". State the fact.
- Say it once. If the theory section defined it, the code section refers to it in a clause.
- Keep the Rust-for-C++ asides, but shorten them to the difference that bites.

---
name: explain
description: Explain uncommitted changes with a brief, concrete explanation per file, adding detail when needed or requested.
---

# Explain

Inspect the current uncommitted changes, including relevant new files, and enough surrounding code to understand them. Explain only; do not modify code or commit.

Lead with one concrete sentence that answers the user's question. Say what the code actually reads, changes, calls, or returns. Use simple English and actual code names. Add detail only when needed to understand it. Do not fill a template or repeat the same point.

For a walkthrough of all changes:

- Cover the changed files in one response, ordered by runtime flow or the simplest logical order.
- Give each file its own clickable link and one or two concrete sentences. Keep HTML, styles, and TypeScript or JavaScript separate, even within one component.
- Explain what changed and how it works. Expand only where the logic needs it; do not list every method, input, output, or binding by default.
- Skip test files for this walkthrough. This does not mean skipping tests during implementation.
- Do not pause between files or require the user to say "next."

When the user selects a file, method, or block, answer about that part directly. Explain individual methods when asked. Do not restart the full walkthrough or automatically explain every method in the file. Add a small example or code excerpt only when it makes the answer clearer.

Be specific: instead of "manages task state," say "sends the edited title to the API, then updates the task in the store." Do not invent reasons for changes or mix uncertain review concerns into the explanation.

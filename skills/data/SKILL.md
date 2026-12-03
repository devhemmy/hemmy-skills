---
name: data
description: Explain a feature's overall data structure first, then expand a representative entry with realistic values and add ownership or flow details when needed.
---

# Data

Help the user understand the data behind a feature before planning changes. Inspect the relevant code first. Explain only; do not change code.

- Start with the overall returned or stored value, including its outer container, keys, and nested collections. Name the actual model or function it belongs to. Do not start with an isolated nested model unless the user specifically asks for it.
- Show a realistic example value rather than only an interface or list of types. Expand one representative entry with concrete values. Omit repeated entries to stay concise, but preserve the enclosing structure and explain how many items each level contains, including whether the count varies.
- Base the example's shape and values on the relevant code. Label illustrative examples clearly; do not present them as captured runtime data. Mark omitted fields when showing a partial object.
- Briefly explain what the example represents and how its important values relate. Include only fields relevant to the question. Show interfaces or type definitions only when needed or asked.
- Clearly label existing models and proposed models. Do not present invented fields or types as existing code.
- Explain where data is saved, where it is cached, and what state belongs only to the UI.
- Trace one concrete user action: who reads the data, who changes it, what calls the backend, and how the result reaches the UI.
- Link to the actual models and files. Distinguish database entities, API responses, and frontend state when their shapes differ.
- Keep current behavior separate from proposed changes. Say when something is uncertain.
- Add a diagram only when it makes the explanation clearer.
- Keep the first answer short without cropping out the overall structure. Show the outer shape and an expanded example entry together, then wait before explaining storage and flow unless the user asks for both. Zoom into a single part only when asked. Do not treat the other topics as a checklist for every answer.
- Answer follow-up questions directly without repeating the whole explanation.

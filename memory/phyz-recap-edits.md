---
name: phyz-recap-edits
description: "How to edit recap pages (recap-qft.md etc.) — terse, keep the page's existing tone, brief derivation boxes only"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0c4f995a-9064-4438-af14-0f087b30da16
  modified: 2026-12-01T03:57:26.917Z
---

When editing recap pages such as `docs/recap-qft.md`:

- Match the length and tone of the surrounding text. Don't add new framing, extra justification or a different voice. A rewrite of step 19 that ran to five sentences got "you are too verbose for a recap", and the user then said "preserve the tone of this text".
- Not everything needs explaining. The chapters do that, and the recap links to them.
- Derivations can go in `<details>` boxes but must stay brief (a few lines).
- Check notation against the chapters the recap summarizes, and check correctness.
- Don't raise rigor caveats on a recap (hidden axioms, Stone–von Neumann, positive-definiteness, what diffraction measures for E=ħω). The user called these review points irrelevant and "really bad". Flag only real errors, contradictions with the chapters, and notation clashes.

**Why:** a recap restates the route in short steps. Longer explanation duplicates the chapters and breaks the voice.

**How to apply:** before an edit, reread the neighbouring steps and write at their length and register. Prefer cutting to adding. See [[phyz-prose-style]].

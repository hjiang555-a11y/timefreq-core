# timefreq-core

Time-frequency metrology expert harness core.

Sparse fundamental principles + structured corollaries (textbook-level, with applicability conditions). Designed so that a mandatory judgment/alignment step can steer subsequent generation in an agent (OpenCode or similar).

## Current Status

Task framework and library skeleton initialized. Content to be filled gradually.

## Design Principles

- Extremely few true principles; most knowledge is corollaries with clear applicability conditions and derivation links.
- Judgment (alignment) is a forced pre-step whose result changes the generation path (strong / partial / exploratory).
- Library is separate from the workflow; materials can come from sci-core-kb, physics-foundations, sci-logic-kb, but form can be lighter.
- Strict lifecycle later: establishment, addition, deprecation/failure marking.

## Structure

- `principles/` — Few fundamental principles
- `inferences/` — Textbook-level corollaries
- `semi/` — Semi-deterministic / directional content
- `schema/` — Entry format examples
- `opencode/` — Judgment skill and integration notes
- `TASKS.md` — Gradual construction checklist

## Next Steps (see TASKS.md)

1. Define entry schema.
2. Curate first batch of principles and inferences.
3. Refine judgment logic documentation.
4. Later: actual OpenCode skill/tool if needed.

---

*Harness behaves more like an expert by forcing alignment to core knowledge before generating.*

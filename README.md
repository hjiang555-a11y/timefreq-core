# timefreq-core

Time-frequency metrology expert harness core.

Sparse fundamental principles + structured corollaries (textbook-level, with applicability conditions). Designed to be queried by a mandatory judgment/alignment step in OpenCode (or similar agents) that steers subsequent generation.

## Design

- **Principles**: Extremely few irreducible starting points for time-frequency metrology.
- **Inferences**: Most content. Textbook-level corollaries with clear `derived_from`, applicability conditions, and status.
- **Semi-deterministic**: Directional papers and domain consensus (can be linked from sci-logic-kb style).
- **Judgment insertion**: Agent must first align the query to this core; alignment result changes the generation path (strong anchoring / partial / exploratory).

## Structure

- `principles/` — Fundamental principles (very few)
- `inferences/` — Structured corollaries
- `semi/` — Semi-deterministic / directional content
- `schema/` — Entry format
- `tools/` — Alignment query tools for agent integration
- `opencode/` — Example Skills / agents for judgment insertion

## Relation to other repos

- Can reference general principles from `sci-core-kb`.
- Domain-specific content lives here.
- `sci-logic-kb` remains the broader literature-fact + reasoning layer.

---

*A harness built on this behaves more like a time-frequency expert: it first judges alignment to core principles/corollaries, then generates accordingly.*

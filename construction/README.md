# Library Construction Module

Time-frequency metrology is currently in a rapid development phase. This module supports ongoing scanning of the latest results to expand the discrimination capability of the second layer (semi-deterministic / directional content), assist daily work, and incorporate the user's own writing.

## Purpose

- Regularly scan recent papers, preprints, conference results, and technical reports.
- Extract candidate entries for the semi-deterministic layer (or refine inferences).
- Improve the judgment/alignment step's ability to recognize emerging consensus or limitations.
- Allow direct inclusion of the user's own analyses, notes, or manuscripts.

## Suggested Workflow

1. **Scan**: Identify relevant new works (arXiv, journals, conferences, personal notes).
2. **Extract**: Draft a lightweight entry (statement, applicability/conditions, status=candidate, evidence=DOI or note).
3. **Classify**: Principle (rare) / Inference / Semi-deterministic.
4. **Review**: Check against existing core; mark potential conflicts or refinements.
5. **Integrate**: Add to `semi/` or `inferences/` after light review; update status later.

## Directory Suggestion

- `construction/inbox/` — Raw notes or draft entries from scanning.
- `construction/user-writing/` — User's own content to be incorporated.
- `semi/` — Main home for directional / latest-result derived entries.

## Notes

- Keep the core principles extremely stable; most new material belongs in the second layer.
- Scanning is not automatic yet; this module provides the process and place for it.
- Future: can link to tools or agents for assisted scanning if desired.

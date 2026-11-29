# 中文小说核验、拆解与原创蓝图

Standalone Agent Skill for auditing Chinese novel text integrity, analyzing story structure, and producing an evidence-grounded, genuinely original writing blueprint.

## What it does

This repository now contains the merged successor to `large-chinese-text-integrity` and `novel-story-deconstruction`: `chinese-novel-analysis-blueprint`.

- **Text integrity checks:** For long or suspicious TXT sources, inspect encoding and chapter structure; report missing chapter labels, numbering regressions, repeated chapter numbers, same-number variants, empty chapters, and the actual text endpoint. Distinguish indexing anomalies from proven duplicate content or missing story material.
- **Bounded reading and evidence:** Preserve source-line locations, use bounded sampling and chunking, and clearly separate indexing, sampling, full reading, and close analysis. Keep source files unchanged.
- **Two-stage story analysis:** Build a quick structural map first, then revisit high-impact chapters to validate character arcs, causal chains, conflicts, clues, timeline, narrative choices, and unresolved questions.
- **Original writing blueprint:** Abstract transferable story mechanisms and develop a new premise with different character motives and causal conditions rather than a renamed retelling.
- **Scope and uncertainty controls:** Distinguish text facts, interpretation, and unknowns; report coverage honestly; avoid inventing missing endings or treating fictional details as real-world advice.

## When to use

Use for Chinese novel TXT/Markdown, chapters, or reliable synopses when the goal is text integrity review, story deconstruction, or an original-writing blueprint. For short or clearly bounded material, the integrity audit can be simplified. Large TXT files and suspected numbering/repetition/empty-chapter issues should receive the fuller audit before analysis.

## Files

- `SKILL.md` — complete workflow, integrity-audit procedure, analysis stages, originality safeguards, optional conversion guidance, and verification checklist.
- `LICENSE` — repository license.

## Optional long-TXT conversion

If the host supports the `long-txt-to-markdown` Skill, it can be used to create a navigable Markdown index and chapter parts for large TXT inputs. It is optional: when unavailable or unsuitable, this Skill falls back to bounded reading and chunking. Do not scan both the original TXT and all converted parts redundantly unless conversion validation or an explicit integrity audit requires it.

## Skill identity

- Skill name: `chinese-novel-analysis-blueprint`
- Repository name remains `novel-story-deconstruction` to preserve its existing GitHub URL.

# Claude Code Project Instructions

This repository maintains the Business Concept Analysis System.

## Source of truth

- The canonical workflow is `SKILL.md` at the repository root.
- The Claude Code skill package is `.claude/skills/business-concept-analysis/`.
- Keep the packaged skill's `SKILL.md` and `references/` synchronized with the root canonical files whenever the root files change.
- `AGENTS.md` contains the cross-agent execution protocol.
- `USAGE.md` contains reusable invocation prompts.

## Working rules

- When a user asks for business-concept analysis, invoke the `business-concept-analysis` skill.
- Read the skill's referenced material when relevant; do not assume reference files are already loaded.
- Do not fabricate market research, customer evidence, competitor facts, pricing, traction, or financial results.
- Label claims as Verified, Estimated, Assumption, or Unknown.
- Cite current external research when market conditions, competitor details, prices, or regulations may have changed.
- Ask only essential clarification questions; reuse context already provided.
- Do not modify the canonical skill or packaged copy unless the user requests a change or a clear maintenance task requires it.
- When changing the canonical skill, update the packaged copy in the same commit so Claude Code and Claude.ai exports stay aligned.

## Validation

Before committing skill changes:
1. Check that the YAML frontmatter in `SKILL.md` is valid and includes `name` and `description`.
2. Check that all linked reference paths exist.
3. Check that the root and packaged skill copies match.
4. Review the final diff for accidental unrelated changes.

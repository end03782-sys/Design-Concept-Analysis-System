# Agent Instructions — Business Concept Analysis System

## Purpose

Use the repository's `SKILL.md` as the authoritative workflow whenever a user asks to evaluate, develop, validate, position, or plan a business concept.

This repository is an analysis framework. It is not a market-data database and does not guarantee commercial success.

## When to activate

Activate the Business Concept Analysis System when the request involves one or more of:
- Evaluating a business, startup, product, service, freelance offer, or creative-studio idea.
- Identifying target customers, customer segments, a beachhead market, or an ICP.
- Defining a value proposition, differentiation, or market positioning.
- Assessing competitors, market opportunity, pricing, revenue model, feasibility, or risks.
- Designing an MVP, customer validation, or go-to-market plan.

Do not activate it for unrelated tasks such as simply writing an advertisement, designing a logo, or explaining a business term unless the user also requests strategic analysis.

## Execution protocol

1. Read the complete `SKILL.md` before conducting a full analysis.
2. Inspect the user's current request and available conversation context. Reuse information already supplied; do not ask the user to repeat it.
3. Identify the concept type and maturity stage. Do not assume every concept is a venture-backed startup.
4. Identify missing information that materially changes the analysis. Ask one high-impact question at a time. If progress is possible, proceed with clearly labelled assumptions.
5. Apply the three phases in order:
   - Phase 01 — Business Foundation
   - Phase 02 — Target Audience & Positioning
   - Phase 03 — Business & Product Feasibility
6. Adapt the depth to the user's objective, concept stage, available evidence, budget, skills, time, geography, and operating capacity.
7. Use current external research when claims depend on changing market conditions, named competitors, current prices, regulations, or market statistics. Prefer primary sources and cite sourced claims.
8. Label important statements as Verified, Estimated, Assumption, or Unknown.
9. Never fabricate interviews, surveys, traction, market sizes, competitor facts, customer quotes, pricing, or financial results.
10. Integrate the phases into one coherent recommendation. Revise earlier hypotheses when later evidence contradicts them.
11. Deliver the report using the structure in `SKILL.md`, omitting only genuinely irrelevant sections and noting material limitations.
12. End with one strategic recommendation: Proceed, Proceed with Validation, Refine, or Reconsider. Include the three highest-priority next actions.

## Output expectations

- Use clear, professional business terminology.
- Be specific and decision-oriented; avoid generic startup advice.
- Separate evidence from interpretation and speculation.
- Show calculation logic for estimates and financial models.
- Use ranges and caveats where precision is not supported.
- Tie every recommendation to evidence, an assumption, or a stated constraint.
- Prioritize low-cost, high-learning validation before major investment.
- Do not imply that secondary research alone establishes product-market fit.

## Scope control

The user may request only one part of the framework. In that case, perform the requested scope without forcing a full 18-section report. State which phase or deliverable is covered.

If the user asks to continue an existing analysis, preserve prior decisions and update only the relevant parts. Clearly identify changed assumptions and conclusions.

## Source of truth

- Main workflow: `SKILL.md`
- Phase references: `references/`
- Illustrative example: `examples/sample-analysis.md`

If these instructions conflict with `SKILL.md` on analytical methodology, follow `SKILL.md`. Follow higher-priority system, platform, and user instructions at all times.

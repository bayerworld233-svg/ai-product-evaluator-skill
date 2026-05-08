# AI Product Evaluator Skill

A Claude Skill that evaluates AI product feature ideas from a senior AI Product Manager perspective. Given a feature idea, it produces a structured product launch review — the kind of analysis a PM team would use to make a go/no-go decision.

## What It Does

Feed the skill a feature idea (one sentence or a full brief), and it returns a 10-section evaluation:

| Section | What It Covers |
|---|---|
| Problem Clarification | Root cause analysis, current alternatives, ambiguity flags |
| Target Users & Use Case | User segments, context of use, who this is *not* for |
| AI Value Assessment | Critical / Enhancing / Cosmetic rating with reasoning |
| Core User Flow | Step-by-step interaction map with AI vs. human handoff points |
| Product Success Metrics | North star, activation, and guardrail metrics |
| AI Quality Metrics | Precision/recall tradeoffs, latency targets, confidence thresholds |
| Failure Modes | Severity/frequency matrix with mitigations |
| Evaluation Plan | Offline eval → human review → shadow mode → A/B test |
| Launch Readiness Checklist | Binary go/no-go criteria across quality, safety, UX, legal |
| Product Iteration Recommendations | V1 vs. V2 scoping, post-launch monitoring signals |

## Why This Exists

This project demonstrates AI Product Manager thinking — structured product reasoning, metric design, risk assessment, and iteration planning. It's built as a portfolio piece for AI PM roles, not a prompt engineering exercise.

The evaluation framework reflects real experience with:
- **Social event coordination products** — reducing coordination friction through time/location polling
- **LLM evaluation for financial QA** — hallucination auditing, groundedness checks, unsupported claim detection, numerical mismatch identification

## Repository Structure

```
ai-product-evaluator-skill/
  CLAUDE.md              # Project instructions for Claude
  README.md              # This file
  skill/
    SKILL.md             # Core skill definition
  evals/
    evals.json           # Test prompts for evaluation
  examples/
    social_coordination_review.md  # Sample AI PM launch review for a social coordination feature
  docs/                  # Methodology documentation (coming soon)
```

## Example Output

See [examples/social_coordination_review.md](examples/social_coordination_review.md) for a full evaluation of an "AI-powered smart invitations for group dinners" feature. It demonstrates the skill's output across all 10 sections — including an honest "Enhancing" AI value rating, social-dynamics-specific failure modes, and a concrete V1/V2 scope split.

## How to Test the Skill Manually

You can test the skill by giving Claude any of these prompts while the skill is active:

### Test 1: Social Coordination (Domain Expertise)

> Evaluate this AI feature idea: Smart invitations for group dinners. The app predicts who's likely to attend based on past behavior, suggests optimal group sizes, and auto-suggests backup invitees if key people decline. Target market is social event planning apps for friend groups of 6-15 people.

### Test 2: Financial AI (Domain Expertise)

> I want to build an AI feature that auto-generates earnings call summaries for financial analysts and flags potential inconsistencies between what management says on the call and what's in their SEC filings. Early-stage fintech startup, team of 5 engineers.

### Test 3: Developer Tools (Breadth)

> AI-powered code review assistant that automatically reviews pull requests, suggests improvements for code quality, catches potential bugs, and learns from team-specific coding patterns over time. For mid-size engineering teams (20-50 devs).

### What to Look For

A good evaluation should:
- Rate AI necessity honestly (not everything needs AI)
- Include specific metric targets, not vague "improve X"
- Identify real failure modes with concrete mitigations
- Draw a clear line between V1 and V2 scope
- Reference competitive alternatives where relevant

## License

MIT

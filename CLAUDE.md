# AI Product Evaluator Skill

## Project Goal

This is a Claude Skill that evaluates AI product feature ideas from an AI Product Manager perspective. Given a feature idea (brief or detailed), it produces a structured product launch review covering problem clarity, user targeting, AI value-add, user flows, success metrics, failure modes, and launch readiness.

This repository serves as a portfolio project demonstrating AI PM thinking — structured product reasoning, metric design, risk assessment, and iteration planning — not just prompt engineering.

## Target Audience

- Hiring managers and interviewers for AI Product Manager roles
- Other PMs or engineers reviewing the portfolio
- Anyone evaluating the author's product thinking and AI fluency

The author has domain experience in:
- Social event coordination products (reducing coordination friction via time/location polling)
- LLM evaluation for financial QA (hallucination auditing, groundedness checks, unsupported claim detection, numerical mismatch identification, sample-level review)

Reference these domains when constructing examples or demonstrating the skill.

## Writing Style

All skill output and documentation should follow these principles:

- **Structured and scannable**: Use clear headings, bullet points, and tables. Reviewers should grasp the key points in 30 seconds.
- **Opinionated but grounded**: Take clear positions on launch readiness, risk levels, and metric targets. Back them up with reasoning, not hedging.
- **PM-native language**: Use terms like "user segments," "success criteria," "guardrail metrics," "north star metric," "activation," "retention," — not generic AI/ML jargon.
- **Concise over verbose**: Every sentence should earn its place. Cut filler.
- **Actionable**: Recommendations should be specific enough that an engineer or designer could act on them.

## Repository Structure

```
ai-product-evaluator-skill/
  CLAUDE.md              # This file — project instructions for Claude
  README.md              # Public-facing project overview and usage
  skill/
    prompt.md            # The core skill prompt template
    schema.md            # Output schema definition (sections, fields)
  examples/
    *.md                 # Example evaluations demonstrating skill output
  docs/
    methodology.md       # Explanation of the evaluation framework
```

## Quality Standards

### Evaluation Output Must Include

Every skill evaluation should produce these sections:

1. **Problem Clarification** — Restate the problem being solved. Identify ambiguities. Distinguish symptoms from root causes.
2. **Target Users & Use Case** — Define primary user segment, context of use, and current alternatives.
3. **AI Value Assessment** — Why does this need AI? What does AI enable that a rules-based or manual approach cannot? Rate AI necessity (critical / enhancing / cosmetic).
4. **Core User Flow** — Step-by-step user interaction, including where AI acts and where the user retains control.
5. **Product Success Metrics** — North star metric, activation metric, guardrail metrics. Include measurement approach.
6. **AI Quality Metrics** — Precision/recall tradeoffs, hallucination rate, latency targets, confidence thresholds. Tie to user experience impact.
7. **Failure Modes** — What happens when the AI is wrong? Categorize by severity and frequency. Include mitigation strategies.
8. **Evaluation Plan** — How to validate before launch: offline eval, human review, A/B test design, shadow mode.
9. **Launch Readiness Checklist** — Binary go/no-go criteria across quality, safety, legal, and UX dimensions.
10. **Product Iteration Recommendations** — V1 vs V2 scoping. What to cut, what to defer, what to monitor post-launch.

### Each Section Should

- Be 3-8 bullet points or a short paragraph (not walls of text)
- Include specific numbers or thresholds where appropriate (e.g., "target <5% hallucination rate" not "minimize hallucinations")
- Reference real-world analogues or precedents when relevant

## Good Output Example (Abbreviated)

For a feature idea like "AI-suggested meeting times for group events":

- **Problem Clarification**: Coordinating schedules across 5+ people for social events leads to long back-and-forth polling. The core friction is not finding *a* time but finding the *best* time that maximizes attendance.
- **AI Value Assessment**: AI necessity = **Enhancing**. A polling-based approach works but requires manual optimization. AI can weigh preferences, predict attendance likelihood, and suggest times that maximize group satisfaction — something a simple "most votes" tally cannot do.
- **Product Success Metrics**: North star = % of events where 80%+ invitees attend. Activation = user accepts AI-suggested time (vs. manually picking). Guardrail = time-to-event-confirmed does not increase vs. manual flow.
- **Failure Modes**: AI suggests a time that key attendees (e.g., the host) cannot make. Mitigation: hard constraints (host availability) override soft optimization.

## What to Avoid

- **Vague recommendations**: "Improve the model" or "collect more data" without specifics
- **Missing tradeoffs**: Every recommendation has a cost. Name it.
- **Ignoring non-AI alternatives**: If a rule-based approach solves 80% of cases, say so
- **Overengineering V1**: The evaluation should clearly distinguish MVP scope from future iterations
- **Generic frameworks**: Don't produce output that could apply to any product. Be specific to the feature idea.
- **Prompt engineering showcase framing**: This is a PM portfolio piece. The skill demonstrates product thinking, not prompt tricks.
- **Hallucinated metrics**: Don't invent benchmark numbers. Use targets framed as recommendations (e.g., "aim for X") rather than claims about current performance.

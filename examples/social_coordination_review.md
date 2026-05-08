# AI Product Evaluation: Smart Invitations for Group Dinners

> **Feature idea**: An app that predicts who's likely to attend group dinners based on past behavior, suggests optimal group sizes, and auto-suggests backup invitees if key people decline. Target market: social event planning apps for friend groups of 6-15 people.

---

## 1. Problem Clarification

The surface-level problem is "it's hard to organize group dinners." But the root cause is more specific: **the organizer bears disproportionate coordination cost and social risk.**

- Organizers send invitations, wait days for responses, chase non-responders, then discover the group is too small or too large for the venue they picked. This cycle repeats for every event.
- The real pain is not "who do I invite?" but "how do I get to the right group size without over-inviting (awkward) or under-inviting (empty table)?"
- Current alternatives: group chats (WhatsApp, iMessage), polling tools (When2meet, Doodle), or just texting people individually. These work but put all the cognitive load on the organizer.
- **Frequency**: High for active social organizers — typically 2-4 group events per month. Severity is moderate: a badly coordinated dinner isn't a crisis, but repeated friction burns out organizers, and groups stop meeting.
- **Unstated assumption**: The feature assumes users have enough event history in the app to train predictions. Cold-start is a real concern — the app is only smart after 5-10 events.

## 2. Target Users & Use Case

- **Primary segment**: The "social organizer" within a friend group — typically one person who initiates 60-70% of the group's plans. Age 25-40, urban, manages a social circle of 10-20 people. They use the app on their phone, usually on Sunday/Monday evenings when planning the coming week.
- **Context of use**: The organizer opens the app, picks a date and restaurant, and needs to figure out the invite list. They want enough people to fill a table but not so many that it's chaotic or the reservation is too large.
- **Secondary segment**: The invitees themselves, who benefit from fewer "are you coming?" follow-up messages and better-matched group events.
- **Who this is NOT for**: Professional event planners (different scale and tooling), couples planning date nights (no group dynamics), or groups larger than ~15 (shifts to event management, not dinner coordination).

## 3. AI Value Assessment

**AI Necessity: Enhancing**

A simple polling approach (send invites, count RSVPs) solves the core problem. People have been organizing dinners without AI for centuries. But AI adds meaningful value in two specific places:

1. **Attendance prediction**: Predicting who will actually show up (vs. who says "maybe") based on response patterns, day-of-week preferences, and historical no-show rates. A rules-based approach (e.g., "if they said maybe to the last 3 events, they probably won't come") gets you 60% of the way there. ML-based prediction can push to 75-85% accuracy by incorporating more signals.

2. **Group composition optimization**: Suggesting which combination of people makes for a good dinner — not just who's available, but who tends to enjoy events with whom. This is harder to do with rules alone because the feature space is combinatorial.

**AI capability leveraged**: Behavioral prediction (classification) and optimization. No NLP or generative AI needed — this is a structured prediction problem.

**Honest caveat**: If the app has fewer than ~50 events in a friend group's history, the AI predictions won't outperform a simple "invite everyone and see who responds" approach. The AI value is real but data-dependent.

## 4. Core User Flow

1. `[Human]` Organizer creates a new dinner event — picks date, time, and restaurant (or leaves restaurant open)
2. `[AI]` App displays suggested invite list with predicted attendance probability per person (e.g., "Sarah — 85% likely, Mike — 40% likely")
3. `[Human]` Organizer reviews and adjusts the list — adds or removes people, overrides AI suggestions
4. `[AI]` App calculates expected group size range (e.g., "likely 6-8 attendees") and flags if this mismatches the venue capacity
5. `[Human]` Organizer sends invitations
6. `[Human]` Invitees respond (yes / no / maybe)
7. `[AI]` As declines come in, app auto-suggests backup invitees ranked by attendance likelihood and group compatibility — shown as a notification: "2 people declined. Suggest inviting Alex (82%) or Jordan (71%)?"
8. `[Human]` Organizer approves or dismisses backup suggestions
9. `[AI]` Post-event: app logs actual attendance to improve future predictions (passive, no user action required)

**Key handoff principle**: AI suggests, human decides. The organizer never loses control of the invite list — predictions are advisory, not automated.

## 5. Product Success Metrics

- **North Star Metric**: **% of events where actual attendance falls within the organizer's target group size (±1 person)**. Measures whether the AI is helping organizers hit their desired turnout. Target: 70% of events within range (vs. estimated ~45% baseline without AI). Measured by comparing target group size set at event creation with actual check-ins or post-event confirmations.

- **Activation Metric**: **Organizer accepts at least one AI-suggested invitee (either initial list or backup) within their first 3 events**. This proves the user trusts the prediction enough to act on it. Measured via tap/click instrumentation on suggestion acceptance.

- **Guardrail Metrics**:
  - Event creation completion rate does not drop (AI suggestions shouldn't add friction to the flow)
  - Invitee response rate does not decline (people shouldn't feel "algorithmically chosen" — invitations should feel personal)
  - Organizer retention at 30 days does not decrease vs. non-AI cohort

## 6. AI Quality Metrics

- **Precision vs. recall tradeoff**: **Precision matters more.** If the AI predicts someone will attend and they don't, the organizer planned for a group size that doesn't materialize — that's the core problem we're trying to solve. A false negative (predicting someone won't come, but they would have) is less costly — the organizer can always add them manually. Target: **>80% precision on "likely to attend" predictions** at a recall of at least 65%.

- **Latency**: Suggestions should appear within **500ms** of event creation. This is a planning flow, not real-time, so sub-second is fine — but anything over 2 seconds feels broken in a mobile app.

- **Confidence threshold**: Show attendance probability to organizers only when model confidence is >60%. Below that, show "not enough data" rather than a misleading number. This is important for trust — a prediction of "52% likely" feels like noise and undermines credibility.

- **Prediction accuracy target**: Aim for **<15% mean absolute error** on attendance probability (e.g., if you predict 80% chance, actual attendance across similar predictions should be 65-95%). For the backup invitee suggestions, target **>70% acceptance rate** when organizers are shown suggestions — if they're dismissing most suggestions, the recommendations aren't useful.

## 7. Failure Modes

| Failure Mode | Severity | Frequency | Mitigation |
|---|---|---|---|
| AI suggests excluding a close friend based on low attendance history (they were traveling, not disinterested) | **High** — social damage, organizer loses trust in app | Occasional | Never frame as "don't invite X." Show probabilities, let organizer decide. Add "recently unavailable" vs. "low interest" distinction. |
| Cold start — new user has no event history, predictions are random | **Medium** — poor first impression, but recoverable | Common (every new user) | Fall back to simple mode (no predictions) for first 5 events. Show "building your group's profile" messaging. |
| AI suggests backup invitee who has social tension with existing attendees | **High** — awkward dinner, organizer embarrassment | Rare | V1: don't model inter-person compatibility (too complex, too little data). Let organizer maintain a simple "don't pair" list. V2: learn from co-attendance patterns. |
| Prediction model reinforces existing bias — people who were invited less get predicted as "unlikely," creating a feedback loop | **Medium** — systematically excludes peripheral group members | Common if unaddressed | Add exploration factor: occasionally boost prediction scores for under-invited members. Monitor invite distribution across group. |
| App suggests too many backup invitees, organizer feels spammed | **Low** — annoyance, not harm | Occasional | Cap backup suggestions at 2 per decline event. Allow organizer to disable backup suggestions entirely. |

## 8. Evaluation Plan

1. **Offline evaluation**: Collect anonymized event history from beta users (target: 200+ events across 30+ groups). Backtest prediction accuracy — for each historical event, predict attendance using only data available before that event, compare to actual attendance. Success threshold: >75% precision, <15% MAE.

2. **Human review / dogfooding**: Internal team uses the app for their own dinners for 4 weeks (aim for 15-20 events). Qualitative feedback on: Do predictions feel accurate? Are suggestions socially appropriate? Any cringe moments? Acceptance criteria: no "high severity" social issues reported.

3. **Shadow mode**: For the first 2 weeks of public beta, show predictions to organizers but clearly label them as "experimental." Track whether organizers adjust their invite lists after seeing predictions (behavioral signal of trust). Measure prediction accuracy silently.

4. **A/B test design**: Treatment = AI predictions shown; Control = standard invite flow (no predictions). Primary metric: % events within target group size. Run for 6 weeks, minimum 500 events per arm. Secondary metric: organizer retention at 30 days. Watch guardrail: invitee response rate should not differ between arms.

## 9. Launch Readiness Checklist

- [ ] **Prediction accuracy**: Precision >75% on "likely to attend" across backtest dataset
- [ ] **Cold start handling**: Graceful fallback for users with <5 event history — no predictions shown, clear onboarding messaging
- [ ] **Social safety review**: QA team reviews 50 edge case scenarios (friend exclusion, sensitive group dynamics) and confirms no harmful framings
- [ ] **Latency**: p95 prediction response time <800ms on mobile
- [ ] **Override UX**: Organizer can add/remove anyone regardless of AI suggestion, with zero friction
- [ ] **Feedback loop**: "This prediction was wrong" button exists and feeds back into model
- [ ] **Privacy**: Attendance data handling disclosed in privacy policy; users can delete their history; no prediction data shared across friend groups
- [ ] **Fallback**: If prediction service is down, app works normally without AI features (degrade to manual invite flow)
- [ ] **Monitoring**: Dashboard tracking prediction accuracy, suggestion acceptance rate, and cold-start funnel progression — alerting if precision drops below 70%

## 10. Product Iteration Recommendations

### V1 (Launch)

- **Scope**: Attendance prediction per invitee + backup invitee suggestions on decline. That's it.
- **Intentionally cut**: Group compatibility modeling (too complex, insufficient data), restaurant recommendation (different problem), automatic invitations without organizer approval (trust not yet established)
- **Constraints to accept**: Predictions will be mediocre for the first 5-10 events per group. Accept this — over-promising early accuracy will kill trust. Communicate clearly: "Predictions improve as your group uses the app."
- **Cold start strategy**: Import existing contacts and let organizers tag "core group" members manually. Use day-of-week and response-time heuristics as lightweight signals until real attendance data accumulates.

### V2 (Post-Launch)

- **Group chemistry modeling**: Once you have 100+ events per active group, explore co-attendance patterns — do certain pairs always attend together? Do some people avoid events with specific others? This is the hard, differentiated feature but requires significant data.
- **Smart scheduling**: Combine attendance prediction with calendar availability (if users grant access) to suggest optimal dates, not just optimal invite lists.
- **Organizer insights dashboard**: "Your group meets most on Thursdays," "Response time is fastest when you invite 3+ days ahead," "These 3 people are your most reliable attendees."

### Post-Launch Monitoring

- **Working signals**: Suggestion acceptance rate >50%, organizer creates repeat events (retention), prediction precision trending upward over time
- **Pull-back signals**: Organizers consistently override suggestions (>80% dismissal), invitee complaints about feeling "left out" or "algorithmically managed," prediction accuracy plateauing below 70%
- **Revisit V1 tradeoffs**: If organizers frequently ask "why wasn't X suggested?" — that's a signal to invest in explainability (show reasoning behind predictions, not just probabilities)

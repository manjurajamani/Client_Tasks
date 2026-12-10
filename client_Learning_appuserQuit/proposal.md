# Proposal: A/B Test of New Onboarding

Practice case — not a real client.

## What I will deliver

1. Event tracking checklist.
   So we can see where users get stuck.
2. QA testing of both onboarding versions (old and new).
   I also check the 50/50 split.
3. A/B test plan: hypothesis, sample size, metric, duration.
4. Final report: Group A vs Group B.
   With a clear answer: ship it, or do not ship it.

## Time

About 4 weeks. It fits your weekly shipping.

- Week 1: Add event tracking. QA both versions.
- Weeks 2–3: Run the test. 14 days of new users.
- Week 4: Wait for day 7 for the last users. Then report.

## Rough cost

Practice estimate: about 26 hours of intern work.

- Tracking checklist and QA: 16 hours
- Watching the test: 4 hours
- Final report: 6 hours

Rough cost = 26 hours × agreed hourly rate.
The case gives no rate. So I do not invent a final price.

## Risks

- No event tracking today.
  Tracking must be added and tested first.
  Without it, we cannot trust the result.
- Users switching groups breaks the test.
  Each user must stay in one group.
- Stopping early can give a wrong answer.
  We wait the full 14 days + 7 days.
- Push notifications can annoy users.
  We watch opt-outs.
- Small team.
  We test only one change at a time.
  Then we know what caused the result.

## How we measure success

Main metric: Day-7 retention.
From 18% today to a target of 30%.

At 5,000 installs per month:
- Today: 900 users active on day 7.
- Goal: 1,500 users active on day 7.
- That is 600 more active users every month.

Success also means:
- Paid buyers do not drop below today's 4%.
- Push opt-outs do not go up.

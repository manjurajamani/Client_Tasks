# Client Ed-Tech Drop-Off — A/B Test Plan

Practice case:
A coding practice app gets 5,000 installs a month.
But 70% of users quit by day 3.
Only 4% buy the paid plan.
My job: plan an A/B test of new onboarding.

## Files in this folder

- `problem.md` — the problem in my own words.
  Who is affected. What it costs every month.
- `ab-test-plan.md` — my solution.
  Hypothesis, sample size, metric, duration.
  Event tracking and my QA checks.
- `proposal.md` — one page for the client.
  What I deliver, time, rough cost, risks, success measure.

## How to read my solution

Read `problem.md` first. Then read `ab-test-plan.md`.

Main result:

- Sample size: 200 users per group. 400 total minimum.
- Duration: add users for 14 days. Wait 7 more days. Decide on day 21.
- Metric: Day-7 retention. Target 18% → 30%.

## Data source

All numbers come from the practice case given to me.
I did not use outside data.
Sample size uses the standard calculation for comparing two percentages
(95% confidence, 80% power).

## AI tools used

I used an AI assistant to explain A/B testing in simple words,
and to help with the sample size calculation and writing.

What I checked myself: [write here after checking — for example,
"I checked 70% of 5,000 is 3,500, 18% of 5,000 is 900,
and 30% of 5,000 is 1,500, and I read every file before submitting."]

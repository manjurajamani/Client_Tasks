# My Solution: A/B Test Plan for New Onboarding

All numbers come from the practice case:
5,000 installs per month. 70% quit by day 3. 4% buy the paid plan.
Day-7 retention today is 18%. The target is 30%.
I did not use outside data.

## Hypothesis (my guess)

If the first lesson is easy, and users get a short daily goal and a streak,
then more users will still learn on day 7.
Why? Beginners feel success early. They do not feel stuck.

## The two groups

- Group A (old): current onboarding. Current first lesson.
- Group B (new): new onboarding.
  Easy first lesson. Short daily goal. Streak.
  Fewer push notifications, and more useful ones.
- New users are split randomly. 50% in A, 50% in B.
- One user stays in one group. No switching.

## Metric (the number we watch)

Main metric: Day-7 retention.

Day-7 retention = % of new users who are active on day 7.

"Active" must be fixed before the test starts.
My definition: the user opens the app on day 7
and finishes at least one lesson activity.

- Today: 18%
- Target: 30%

Other numbers must not get worse:

- Paid plan buyers (today 4%)
- First lesson finished
- Push notification opt-outs
- App crashes and bugs

## Sample size (how many users we need)

I used the standard calculation for comparing two percentages.

- Group A: 18%
- Group B: 30%
- Difference: 12 points
- Confidence: 95%
- Power: 80%

Result: 198 users per group. I rounded up.

**200 users in Group A + 200 users in Group B = 400 users minimum.**

In simple words: 18% to 30% is a big jump.
So we do not need a huge number of users to see it.

## How long the test runs

The app gets 5,000 new users per month.
That is about 167 new users per day.
400 users can join in about 3 days.

But we must not stop after 3 days. Why?

1. Weekday users and weekend users act differently.
2. New things can look good only because they are new.

My plan:

1. Add new users for 14 days (2 full weeks).
   That is about 2,300 users. More than the 400 minimum.
2. Wait 7 more days.
   Then the last users also reach day 7.
3. Decide on day 21.

Do not stop early because one group looks better on one day.

## Event tracking to add first

No tracking = nobody knows who won.
Track these events for both groups:

- app_opened
- onboarding_started
- onboarding_completed
- lesson_started
- lesson_completed
- push_sent
- push_opened
- push_opted_out
- paywall_viewed
- subscription_started

## My QA checks

As a Selenium Automation Testing intern, I check:

1. Both onboarding versions work. No bugs.
2. Users are split 50/50.
3. A user always sees the same version.
4. Every event is saved once, with the correct group (A or B).
5. Day-7 activity is saved correctly.
6. Push notifications are not sent too many times.

## Decision rule

- If Group B is close to 30%, clearly better than Group A,
  and other numbers are not worse:
  give the new onboarding to everyone.
- If Group B is not better:
  keep Group A.
  Check the tracking data to see where users stopped.
  Test one smaller change next time.

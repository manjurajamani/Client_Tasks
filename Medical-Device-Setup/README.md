# Client Device Validation — Pulse Oximeter Test Plan

Practice case:
A start-up makes a low-cost pulse oximeter for rural health centres in India.
The prototype reads wrong on dark skin, cold hands, and when the patient moves.
Investors want a validation plan before they fund the next batch of 500 units.

My job: write test cases for the device firmware and the app,
with a traceability table from requirement to test.

## Files in this folder

- `problem.md` — the problem in my own words.
  Who is affected. What it costs every month.
- `test-cases.md` — my solution.
  Normal, edge and failure test cases, plus the traceability table.
- `proposal.md` — one page for the client. (Next step.)
  What I deliver, time, rough cost, risks, success measure.

## How to read my solution

Read `problem.md` first. Then read `test-cases.md`.

Main result:

- Pass rule: SpO2 within ±2% of the reference device.
- 16 test cases: 4 normal, 7 edge, 5 failure.
- Every requirement (R1 to R8) has at least one test.
- Most important tests: dark skin (TC-07), cold hands (TC-08), small movement (TC-09).

## Data source

All numbers come from the practice case given to me.
The ±2% SpO2 rule and the 500 blocked units come from the case.
Sample readings in `test-cases.md` are made-up examples.
They show how to compare the two devices. They are not real patient data.

## AI tools used

I used an AI assistant to explain medical device testing in simple words,
and to help write the test cases.

What I checked myself: [write here after checking — for example,
"I read the case again, I checked every test links to a requirement in the table,
and I checked the ±2% rule is the one from the case."]
# Proposal: test plan for your pulse oximeter

## What I will deliver

1. A written test plan for the device and the app.
2. 16 test cases: normal, edge and failure cases.
   - Normal: healthy adult, steady reading, app shows the same number.
   - Edge: light, medium and dark skin; cold hands; small movement; small and large fingers.
   - Failure: finger taken off, finger placed wrong, low battery, Bluetooth off.
3. A traceability table. Every requirement (R1 to R8) links to its tests.
4. A results sheet. For every test: reference reading, your device reading, difference, pass or fail.
5. A short final report. It says clearly: pass, or fail, and why.

## How I will test

- I compare your device with a borrowed reference device, at the same time, on the same person.
- At least 5 people in each skin-tone group: light, medium, dark.
- 3 readings per person. That is 15 people and 45 readings for the skin-tone tests.
- Cold hands and small movement: I test the same people again in those conditions.
- I do not test low oxygen on a sick patient. For low levels I use a simulator, if you have one.

## Time

About 2 weeks, part-time. Roughly 20 to 25 hours of work.

- Week 1: final test plan, book the borrowed reference device, find the 15 people.
- Week 2: run the tests, write the results sheet and the final report.

## Rough cost

The case gives no price, so I do not invent one.
Cost = my hours (20 to 25) x the rate we agree.
No new device to buy. The reference device is borrowed, as your budget needs.

## Risks

- **Reference device not free when I need it.** Then testing waits. Fix: book it early, for fixed days.
- **Not enough people in one skin-tone group.** Then that group is not proven. Fix: ask the clinic to help find people.
- **The device fails the dark-skin, cold-hands or movement tests.** This is possible. It is the main problem today. Fix: I report the fails clearly, your team fixes the firmware, and I re-test only the failed cases.
- **No simulator for low oxygen levels.** Then low levels are not tested. I will write that clearly in the report, not hide it.

## How success is measured

1. **Accuracy:** every SpO2 reading is within ±2% of the reference device.
   Example: reference says 98%, your device must say 96% to 100%.
2. **All requirements tested:** R1 to R8 each have at least one test, and every test has a pass or fail result.
3. **A plan others accept:** the final report is written so an investor can trust it before funding the next 500 units, and a regulator can see the testing was planned, not done by luck. It follows the idea of ISO 13485 and India's Medical Device Rules: test by a written plan, keep records, report fails honestly.

If the device passes, you have proof for the investors.
If it fails, you know exactly which cases fail, before 500 units are made.
# Client Problem: Hardware Shop's Stock Never Matches

This is a practice case. It is not a real client.

## What is the problem?

A hardware and electrical shop has ₹60 lakh of stock.
The stock in the books does not match the stock on the shelves.
The difference is about 8%.
Big customers now need GST e-invoices.
The accountant fixes invoice mistakes every month.

## Who is affected?

- The shop owner — he does not know his real stock.
- The accountant — extra fixing work every month.
- Big customers — they get wrong or late e-invoices.
- Counter staff — they cannot trust the stock numbers.

## Why does this happen?

- Billing and stock are separate. They do not talk to each other.
- Returns are not recorded.
- E-invoices have errors, so the government website rejects them.

## How much money is stuck?

- Total stock: ₹60,00,000
- Difference: 8%
- Stock that does not match: ₹60,00,000 × 8 ÷ 100 = ₹4,80,000

So ₹4.8 lakh of stock is missing or wrong in the books.
The task does not give a monthly loss amount.
Monthly cost = accountant fixing time + delayed payments from rejected e-invoices.

## What are the limits?

- The shop has two billing counters.
- The owner wants to keep using Tally for accounts.

## Why fix it now?

GST e-invoicing is required for more and more customers.
Small shops are moving to cloud billing with Tally integration.
If this shop waits, more e-invoices will be rejected.

## What is my job?

Write test cases for the GST invoice:
- Tax rates
- Same-state and inter-state sales
- Returns
- Rounding

## Success target

- Stock difference below 1%.
- Zero e-invoice rejections.
# Test Cases: GST Invoice

Practice case. Not a real client.
All prices below are sample prices made by me.

## What must be correct?

- Tax money must be correct.
- Same state: CGST + SGST.
- Other state: IGST only.
- Sale: stock goes down.
- Return: stock goes up.
- E-invoice: no rejection.

## Test cases

### Tax

1. Fan ₹1,000. GST 18%. Tax ₹180. Total ₹1,180.
2. Item ₹500. GST 12%. Tax ₹60. Total ₹560.
3. Item ₹200. GST 5%. Tax ₹10. Total ₹210.
4. Two items, two tax rates, one bill. Each item gets its own tax.

### Same state / other state

5. Same state. ₹1,000 at 18%. CGST ₹90 + SGST ₹90.
6. Other state. ₹1,000 at 18%. IGST ₹180 only.
7. Customer state changed. Tax type must change also.

### Returns

8. Customer returns 1 fan. Credit note for ₹1,180.
9. After return, stock goes up by 1.
10. Return with no bill number. System must ask for bill number.
11. Return more than sold. System must stop it.

### Rounding

12. Tax ₹90.50. Total rounds up.
13. Tax ₹90.49. Total rounds down.
14. Bill total and e-invoice total must match.

### E-invoice mistakes

15. Wrong GST number. System must warn.
16. Same bill number two times. Second time must stop.
17. No GST number for big customer. E-invoice must not go.
18. Correct bill. E-invoice number and QR code come.

### Stock

19. Sell 2 fans. Stock goes down by 2.
20. Two counters sell the last 1 item together. Only one sale wins. Stock never below zero.

## My check

Fan ₹1,000. GST 18%.
Tax = 1,000 × 18 ÷ 100 = ₹180.
Same state: 90 + 90 = 180. Correct.
Other state: IGST 180. Correct.
Total = ₹1,180. Correct.
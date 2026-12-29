# Example output: Sample 02 (voicemail, hauling job)

*Input: sample-requests/02-voicemail-garage-cleanout.md. Run by following SKILL.md step by step.*

---

## 1. Draft quote
Quote for: Hank Delacroix, Nampa
Request received: 2026-12-15 (voicemail)

| # | Item | Qty | Unit price | Line total |
|---|------|-----|------------|------------|
| 1 | Hauling, truck + 1 person (2-hour minimum) | 2 hours | $125.00 | $250.00 |
| 2 | Disposal fee, medium load (about half a trailer) | 1 | $95.00 | $95.00 |

Subtotal: $345.00
Travel fee (Zone B, Nampa): $25.00
Total estimate: $370.00

Assumptions:
- Hank described the load as "maybe half a trailer", so it is priced as a medium load.
- Loading takes about 2 hours with one person. If the couch or shelving needs a second person, the extra helper is $45/hour.
- The disposal fee is an estimate and will be adjusted to the dump receipt.
- No hazardous items (paint, chemicals) are in the load.

Valid for 30 days.

## 2. Reply to the customer (draft, owner reviews before sending)
Subject: Your garage cleanout estimate

Hi Hank,

Thanks for the voicemail about clearing out your garage. Based on what you described (a couch, a mattress, boxes, and some broken shelving, about half a trailer load), here's an estimate:

- Hauling, 2 hours: $250.00
- Disposal fee, medium load: $95.00
- Travel (Nampa): $25.00

Total estimate: $370.00

The disposal fee is an estimate and will match the dump receipt. If that sounds good, reply with a day this week or early next that works for you.

Thanks,
Dale Whitcomb
Porchlight Marmot Handyman & Haul

## 3. Follow-up email (draft, send on 2026-12-18 if no reply)
Subject: Following up on your garage cleanout

Hi Hank,

I wanted to follow up on the garage cleanout estimate ($370.00). Are you still hoping to get it done soon? If so, send me a day that works and I'll get you on the schedule. If you've already taken care of it, no worries.

Thanks,
Dale Whitcomb
Porchlight Marmot Handyman & Haul

## 4. Tracker row
```
date,customer,town,job,quote_total,status,follow_up_date,notes
2026-12-15,Hank Delacroix,Nampa,Garage cleanout haul (about half a trailer),370.00,Draft ready,2026-12-18,Came in by voicemail; disposal fee adjusted to receipt
```

## Owner check
- The voicemail doesn't include an email address. If we only have Hank's phone number, send the reply as a text or read it back on a call.

**Draft only. Please review before sending.**

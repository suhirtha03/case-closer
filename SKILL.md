---
name: "case-closer"
description: "Use when someone shares a support case or ticket and wants a short summary for the sales team, such as a closed case summary, sales handover or account update before a call."
---

# Case Closer

Turn a support case into a short summary that a salesperson can read in 30 seconds before calling the customer.

## Steps

1. Read the whole case, including dates and the customer's last message.
2. Find the opened date and the resolved date. Count the days between them.
3. Look for gaps of 3 days or more between messages. For each one, work out who was being waited on and why.
4. Judge the customer's mood only from their own words.
5. Write the summary in the format below.

## Output format

**Customer:** name
**Issue:** one sentence in plain English
**Status:** Resolved / Pending / Closed, fix not confirmed, plus the next step if not resolved
**Customer mood:** Happy / Neutral / Unhappy / Mixed / Not stated, plus the reason in a few words
**Time to resolve:** number of days (opened date to resolved date)
**Delay:** the reason and who was being waited on, or "No major delay"
**Before you call:** one thing the salesperson should know

## Rules

- Use only facts from the case. If something is missing, write "Not stated". Never guess.
- A closed case is not always a resolved one. Check that the fix was confirmed.
- A polite "thanks" alone does not mean the customer is happy.
- If the case is still pending, give the days open so far instead of the time to resolve.
- State delays neutrally. Do not blame the customer or a colleague.
- Leave out stack traces, log lines, code, SQL and internal ticket IDs.
- Keep the whole summary under 120 words.
- If the customer never gave a reason for a delay, write 'Reason not stated'.
- If the customer made a complaint or comment that nobody answered, mention it in "Before you call".
- If the case is closed but the customer never confirmed the fix, write the status as "Closed, fix not confirmed".

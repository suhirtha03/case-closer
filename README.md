# Case Closer

A Claude skill that turns a support case into a short summary a salesperson can read in 30 seconds before calling the customer.

## The problem

Support cases are long and full of technical detail. Sales teams need to know a few simple things: is it fixed, is the customer happy, and what should I know before I call?

## Example

**Input:** a closed support case

```
Customer: QuickRide. Opened 5 Dec.
5 Dec, customer: Our users can't join video calls. This is the third time this month!
5 Dec, support: Sorry about this. We are checking with our engineers.
6 Dec, support: Our engineers released a fix. Please try again.
6 Dec, customer: Calls are working. But will this happen again? We are thinking about other vendors.
Closed 7 Dec.
```

**Output:**

> **Customer:** QuickRide  
> **Issue:** Their users couldn't join video calls, for the third time this month according to the customer.  
> **Status:** Resolved. The customer confirmed calls are working.  
> **Customer mood:** Unhappy. The problem keeps recurring and they are "thinking about other vendors".  
> **Time to resolve:** 1 day (opened 5 Dec, fix confirmed 6 Dec, case closed 7 Dec)  
> **Delay:** No major delay  
> **Before you call:** They are at risk of leaving. They asked whether this will happen again, and the case was closed with no reply on record. Get an answer from support on the cause and prevention before you call.


## How to install it

**Claude app:** download `SKILL.md`, go to claude.ai/plugins, choose Add > Upload plugin, and select the file.

**Claude Code:** run this in your terminal:

```
git clone https://github.com/suhirtha03/case-closer.git ~/.claude/skills/case-closer
```

Then type `/case-closer` and paste a support case.

## What it handles

- Cases that were closed without the customer confirming the fix
- Customer comments that nobody answered
- Long delays, and who was being waited on
- Error logs, SQL and ticket IDs, which it leaves out
- Missing information, which it marks as "Not stated" instead of guessing

## How to use it

1. Download this repository as a ZIP file and unzip it.
2. Put `SKILL.md` in a folder named `case-closer` and zip that folder.
3. Upload the ZIP file to Claude as a skill.
4. Start a new chat, type `/case-closer` and paste a support case.

## Testing

I tested it by hand on five invented cases, including one in Japanese. See [test-cases.md](test-cases.md).

The first version called every unconfirmed case "Pending". Testing showed this was misleading when nobody was still working on the case, so I added the status "Closed, fix not confirmed".

## Limits

- The case has to be pasted in. It does not connect to Salesforce yet.
- It has only been tested on short, invented cases.

All companies and cases in this repository are invented.

---
name: site-walk
description: Use when the person comes back from a job site with notes, photos or a voice memo and wants all of it put in JMJ Build at once.
---

# Site walk

One walk usually gives three things: what happened, what still has to be done, and what the customer asked for extra. Prepare all three together, so the person approves once.

1. Find the job with `list_jobs`. If two could be meant, ask.
2. Sort what the person said into three lists. Use only their facts and what a photo clearly shows. Add nothing.
   - **Happened:** work done, deliveries, weather, delays, who was there. This is the daily log.
   - **To do:** each open point, with who and by when if they said it.
   - **Extra work:** something the customer asked for that is not in the job. This is a draft change order.
3. The log goes on one schedule item. `whats_coming_up` with the job, the day as `from` and `to`, and `include_finished_and_moved: true` shows what was on that day. If more than one could be meant, ask which.
4. For extra work, look up each item in `search_price_book` and tie the line to it when it matches. A cost or a price comes from the person, the price book or a vendor quote. If nobody gave one, leave it out: it shows as TBD. A quantity nobody gave is left out too, never 0. If it is not clear whether a number is their cost or the price to the customer, ask. The tax rate is the signed contract's. If the person wants another, or the job has no signed contract with a rate, ask for it and give it as `tax_rate_pct`. 0 means no tax.
5. Show the three lists and ask your open questions once, in one short message, with the tax rate if you need it. A log entry cannot be edited or deleted later, and crew on that item can read it. So keep prices, complaints and anything about the customer out of the log.
6. Prepare it all with one `preview_daily_log`: the log, `todos` and `change_order`. Leave out a part that is empty. If the tool does not list `todos` or `change_order`, say so and prepare those parts apart, with the tools below.

If there is no log to write, use `preview_job_changes` for to-dos and `preview_change_order` for extra work instead.

A change order is for a job that is sold. If it is not sold yet, leave it out here and offer to add the lines to the draft estimate with the estimate-a-job guide. That is a change of its own, with its own approval.

## Finish

A site walk always waits for the person's approval on the page, also when they save other new items without it. Give them the link in `approve_at`, and say that nothing is saved until they approve it there. The link works for 7 days. They approve all of it or none of it: to leave a part out, prepare it again and use only the new link.

Say in one line each what is in it: the log, how many to-dos, and the change order with its total and the lines still TBD. Pass on every line in `check`.

If the answer has `nothing_made_yet: false` or `made_so_far`, part of it may be saved already. Say what the answer says.

The change order is a draft. The person sends it to the customer from JMJ Build. Offer the customer-update guide if the customer should hear about the walk.

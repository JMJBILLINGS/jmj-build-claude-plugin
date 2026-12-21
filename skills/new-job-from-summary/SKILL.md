---
name: new-job-from-summary
description: Use when the person describes new work and wants the job set up in JMJ Build, from a call summary, an email or their own words.
---

# New job from a summary

1. List what the person gave you: customer, address, scope, sizes, dates, costs, prices.
2. Look before you add. Use `find_people` with `kind: "customer"` and `list_jobs`. One exact match is the customer: use its id. If two have that name, or a name is only close, ask. If the job may be there already, ask whether this is a new one.
3. Ask for everything you need in one short message: the customer and the scope if they are missing, which match it is, and the sales tax rate if there is an estimate (0 is fine). Ask for the address, but it can stay open.
4. If they want an estimate with it, follow the estimate-a-job guide for quantities and prices. Tie each line to a price book or starter item when one matches, and put the person's cost or price on top. Type a line, with its cost type, only when nothing matches. A quantity nobody gave is left out, never 0. A price nobody gave stays out and shows as TBD. If they give prices in the chat, build the lines yourself rather than use a template: a template line cannot take a price from the chat.
5. Add schedule items only with dates or lengths the person gave. Without a date an item is kept as not scheduled. They go in the draft, and crew see them after the person publishes the schedule.
6. Add a to-do for each thing they said has to happen, with a due day if they gave one.
7. Prepare it with `preview_new_job`. If it asks whether it is one of some similar customers, pass the question on. Use `is_new: true` only after the person says it is someone else.

In JMJ Build for trades, prepare the job without `estimate`. The person makes a quick quote in JMJ Build.

## Finish

Look at the answer and tell the person which of these it is:

- `saved: false`: say what the answer says is known, and follow it. Do not try again on your own.
- `approve_at`: nothing is saved yet. Give the person that link, every time, and say they approve there. It works for 24 hours. If the answer has `waiting_because`, say why it waits.
- `saved: true`: it is saved already, because they turned on saving new items without approval. Say so, give `open_in_jmj`, and ask them to check it.

Pass on every line in `check`, and `also` if it is there.

Then give a short list of what is still open. After they say they approved it, `plan_status` gives the result and the ids.

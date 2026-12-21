---
name: customer-update
description: Use when the person wants to write to a customer about how their job is going.
---

# Customer update

1. Find the job with `list_jobs`, then call `customer_update_facts`. It covers the last 7 days unless you give `since`. It holds schedule facts and what is waiting on the customer. It has no costs, vendor names or notes.
2. Write a short message in plain words: what was finished, what is next, and what the customer has to decide. The customer's name is in `list_jobs`.
3. Use only dates that are in the facts. Say "planned for", not "will be done on".
4. If something is in `past_planned_dates`, or is in `in_progress` with an `end` before today, tell the person first and ask how they want to put it.
5. Leave out costs, margins, vendor names and anything else you know from other tools, unless the person asks for it.
6. If the job has `words_to_use`, use those words.

Show the message to the person. JMJ Build's tools do not send it. The person does.

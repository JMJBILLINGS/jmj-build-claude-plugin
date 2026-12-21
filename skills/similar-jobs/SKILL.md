---
name: similar-jobs
description: Use when the person wants to check a job or an estimate against the company's own finished jobs.
---

# Similar jobs

1. Call `job_history`. It gives finished jobs with their contract, budget, spent, margin and cost codes. `text` searches only job and customer names, so also read the list without it and pick the jobs that fit.
2. Say how many you used and why they are alike. If there are only one or two, say that is thin. JMJ Build does not record a job's size, or which template it started from, so ask the person when size matters.
3. To check an estimate, find its id with `get_job` and `sections: ["estimates"]`, call `get_estimate` and compare its cost codes with those of the similar jobs. Put what is missing as a question: "The last three decks had a permit line. Is it needed here?"
4. To check a price, open the past job's estimate: `get_job` with `sections: ["estimates"]`, then `get_estimate`. Give the range, the jobs it comes from and when they finished. A past price is a guide. The person chooses the number.
5. If a figure or a job's profit reads "can't tell here", part of it comes from QuickBooks and is not shown, and what was spent can read too low. Leave that job out of the comparison and say so.

JMJ Build for trades does not compare budgets, and `job_history` says so. Use `list_jobs` with `stage: "complete"` and `include_archived: true` there, and compare contract and spent only.

If the person wants a line added to a draft estimate, prepare it with `preview_job_changes` and `add_lines`. Tie the line to a price book or starter item from `search_price_book` when one matches, with the cost or price they chose on top; type it, with its cost type, only when nothing matches. Leave out a quantity nobody gave, never 0. The answer has a link in `approve_at`, and nothing is saved until they approve there, or it has `saved: true` and is saved already. Say which. If it has `saved: false`, say what the answer says and do not try again on your own. In JMJ Build for trades the person changes the quick quote in JMJ Build.

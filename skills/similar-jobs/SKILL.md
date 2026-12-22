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

If the person wants a line added to a draft estimate, prepare it with `preview_job_changes` and `add_lines`. Tie the line to a price book or starter item from `search_price_book` when one matches, with the cost or price they chose on top; type it, with its cost type, only when nothing matches. Leave out a quantity nobody gave, never 0. In JMJ Build for trades the person changes the quick quote in JMJ Build.

The person may be asked in the chat whether to save the line, with the choices "Save it in JMJ Build" and "Do not save". Never tell them which to choose, and never say it is saved until an answer says `saved: true`. Tell the person which of these the answer is:

- `saved: true` with `approved_in_chat: true`: they chose "Save it in JMJ Build" in the chat, and it is saved. Say so and give `open_in_jmj`.
- `saved: true` without `approved_in_chat`: it is saved already, because they turned on saving new items without approval. Say so, give `open_in_jmj`, and ask them to check it.
- `turned_down: true` (it has no `approve_at`): they chose "Do not save", and nothing was made. Say so. Prepare it again only if they ask.
- `already_decided`: it was answered before. Pass on what it says, as written, and give `approve_at` if the answer has it. Do not prepare it again on your own.
- `approve_at`: it is waiting for approval on the page. This is also the answer when they closed the question or did not answer in time. Give the person that link, every time, and say they approve there. It works for 24 hours. If the answer has `waiting_because` or `not_saved`, say what it says. Nothing is saved yet, unless the answer has `nothing_made_yet: false` or `made_so_far`: then say that part of it may be saved already, and what `not_saved` says.
- any other `saved: false`: say what the answer says is known, and follow it. Do not try again on your own.

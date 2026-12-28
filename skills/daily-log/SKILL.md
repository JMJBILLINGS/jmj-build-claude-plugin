---
name: daily-log
description: Use when the person tells you what happened on a job site and wants it written in the daily log.
---

# Daily log

1. Find the job with `list_jobs`. An entry goes on one schedule item. `whats_coming_up` with the job, the day as `from` and `to`, and `include_finished_and_moved: true` shows what was on that day and what finished. If more than one item could be meant, ask which.
2. Write the entry from what the person said: work done, deliveries, weather, delays. Put who was there in `on_site`. Use their facts and plain words, and add nothing.
3. The day is today unless they say another. It cannot be a day to come.
4. Read the entry back if any part is unclear. An entry cannot be edited or deleted later, and crew on that item can read it.
5. Prepare it with `preview_daily_log` and give the person the link in `approve_at`. A daily log entry always waits for their approval on the page, also when they save other new items without it. It is never asked in the chat. Say that it is not saved until they approve.

If the person has to-dos or extra work next to the log, follow the site-walk guide before you prepare the entry: one approval then covers all of it.

If the entry is prepared already and something they said is work for later, such as "we still need the inspector", offer to add it as a to-do with `preview_job_changes`. That is a separate change with its own answer, and the person may be asked about it in the chat: it has a link in `approve_at`, `saved: true` if it is saved already (in the chat when `approved_in_chat: true`), or `turned_down: true` if they chose "Do not save". Say which, and pass on what `check` says. If it has `saved: false`, say what the answer says and do not try again on your own.

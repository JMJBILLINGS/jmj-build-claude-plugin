---
name: draft-a-po
description: Use when the person wants to write a purchase order or a work order to a vendor for a job.
---

# Draft a purchase order

1. Find the job with `list_jobs` and the vendor with `find_people` and `kind: "vendor"`. The job has to be sold: an order is made after the customer accepts the estimate, or in JMJ Build for trades the quote. If it is not sold, do not prepare the order. Say so, and offer to put the vendor's cost on the job's draft estimate instead, with the estimate-a-job guide, so the cost is in the budget when the job sells. The order can buy that line then.
2. See what is planned and what is ordered already: `get_job` with `sections: ["budget", "estimates"]`, then `list_purchase_orders` with the job and `status: "all"`, leaving out void orders. Tell the person if something looks ordered already. JMJ Build for trades shows no budget, so use the orders alone there.
3. When the order buys a line of the job's accepted estimate, get that line's id from `get_estimate` and use it as `estimate_line_id`. The cost then counts against the line that is there. A line without an id adds a new one. JMJ Build for trades gives no line ids here, so every line adds a new cost to the job. If the accepted quote has that cost already, say it would count twice, and that the person can make the order in JMJ Build instead.
4. Tie every line to an estimate line with `estimate_line_id`, or else to a price book item with `price_book_item_id`. Type a `name` only when neither matches. A quantity nobody gave is left out of the line, never 0: the tool turns down 0. A cost comes from the estimate, the price book, the person or a vendor quote. For a quote, read the cost from it and put its file name in `from_quote`. Leave a cost out if nobody gave one: it shows as TBD.
5. Prepare it with `preview_purchase_order`. Use `type: "work_order"` for a subcontractor's labor. JMJ Build for trades has purchase orders only. If it asks whether it is one of some similar vendors, pass the question on.

If other vendors gave a price for the same work, put those bids in `internal_note`, one line each. Only the office sees that note. If the tool does not list this field, leave it out and say so. Never put another vendor's price in a line name: the vendor reads those.

On a draft order, `internal_note` replaces the note that is there, and you cannot read the old one. Put the earlier bids in again. If this chat does not have them, ask the person first.

To change a draft order, give its `purchase_order_id` and `edit_lines`. A line cannot be added to an order that is saved: prepare another order. Changes to an order always need approval on the page.

## Finish

The person may be asked in the chat whether to save it, with the choices "Save it in JMJ Build" and "Do not save". A change to an order and approving an order are never asked in the chat: they are approved on the page. Never tell them which to choose, and never say it is saved until an answer says `saved: true`.

Look at the answer and tell the person which of these it is:

- `saved: true` with `approved_in_chat: true`: they chose "Save it in JMJ Build" in the chat, and it is saved. Say so and give `open_in_jmj`.
- `saved: true` without `approved_in_chat`: it is saved already, because they turned on saving new items without approval. Say so, give `open_in_jmj`, and ask them to check it.
- `turned_down: true` (it has no `approve_at`): they chose "Do not save", and nothing was made. Say so. Prepare it again only if they ask.
- `already_decided`: it was answered before. Pass on what it says, as written, and give `approve_at` if the answer has it. Do not prepare it again on your own.
- `approve_at`: it is waiting for approval on the page. This is also the answer when they closed the question or did not answer in time. Give the person that link, every time, and say they approve there. It works for 7 days. If the answer has `waiting_because` or `not_saved`, say what it says. Nothing is saved yet, unless the answer has `nothing_made_yet: false` or `made_so_far`: then say that part of it may be saved already, and what `not_saved` says.
- any other `saved: false`: say what the answer says is known, and follow it. Do not try again on your own.

Pass on every line in `check`, and `also` if it is there.

Give the total and name the lines it adds to the job's costs.

If they want the order approved too, use `preview_approve_purchase_order` once the draft is there. It works only if the owner allows it, up to the owner's limit, and with the vendor's insurance certificate on file. If the tool says no, give its reason and its link. When it works, it always needs the person's approval on the page, through the link. The vendor is not told. The person sends the order from JMJ Build.

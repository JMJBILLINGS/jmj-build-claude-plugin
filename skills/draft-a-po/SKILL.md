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

To change a draft order, give its `purchase_order_id` and `edit_lines`. A line cannot be added to an order that is saved: prepare another order. Changes to an order always need approval.

## Finish

Look at the answer and tell the person which of these it is:

- `saved: false`: say what the answer says is known, and follow it. Do not try again on your own.
- `approve_at`: nothing is saved yet. Give the person that link, every time, and say they approve there. It works for 24 hours. If the answer has `waiting_because`, say why it waits.
- `saved: true`: it is saved already, because they turned on saving new items without approval. Say so, give `open_in_jmj`, and ask them to check it.

Pass on every line in `check`, and `also` if it is there.

Give the total and name the lines it adds to the job's costs.

If they want the order approved too, use `preview_approve_purchase_order` once the draft is there. It works only if the owner allows it, up to the owner's limit, and with the vendor's insurance certificate on file. If the tool says no, give its reason and its link. When it works, it always needs the person's approval on the link. The vendor is not told. The person sends the order from JMJ Build.

# JMJ Build

Thirteen guides that show Claude how to do office work for a contractor or a trade company, using the company's own jobs, prices and schedule in JMJ Build. Ask in plain words. Claude looks things up, prepares the work, and tells you what to check.

## What you need

- A JMJ Build account with an office login. Crew logins cannot connect.
- The [JMJ Build connector](https://claude.ai/directory/jmj-build), connected with your own login. The account owner connects first.

The plugin adds no tools and no access of its own. It names the same server as the connector, so with both you see one set of tools.

## Add it

In Claude, open the plugins page, select JMJ Build and select Add.

## The guides

| Guide | What it does |
|---|---|
| estimate-a-job | Takes quantities off plans or your notes, shows where each one came from, prices them from your numbers and sets up a draft estimate |
| new-job-from-summary | Sets up a job from a call summary or an email |
| move-into-jmj-build | Brings in your price list, vendors, customers, estimate template and open jobs from the files you have |
| morning-brief | What needs you today, across your jobs |
| draft-a-po | Drafts a purchase order for a job |
| get-bids | Finds who to ask by trade, writes the same request to each, and keeps track of what comes in. You send, and you pick |
| compare-bids | Puts vendor quotes side by side and shows what each one leaves out |
| payables-review | What you owe vendors and what is due soon |
| site-walk | Turns your notes from a walk into a log entry, to-dos and a draft change order, with one approval |
| daily-log | Writes up what happened on site |
| customer-update | Writes an update for you to send to a customer |
| where-does-it-stand | For companies that also have JMJ Billings: how late an invoice is, what was sent, any reply and what is next |
| similar-jobs | Checks a job or an estimate against your finished jobs |

## Try it

- "Here are the plans for a garage addition. Work out the quantities and set up a draft estimate."
- "Here are my notes from the walkthrough. Set up the job with a draft estimate."
- "What needs me today?"
- "Bring my price list into JMJ Build."
- "Get me three bids for the tile, due Friday."
- "Compare these two quotes for the framing."
- "I just walked the Ellis job. Here are my notes."
- "Where does the Henderson invoice stand?"
- "Write a purchase order for the lumber on my deck job, with the costs from this quote." The job has to be sold. If it is not, Claude offers to put the costs on its draft estimate instead.

## Estimating from plans or notes

- Claude uses sizes printed on the plans. It does not measure the picture.
- A cost or a price comes from you, a vendor quote or your price book. Claude is told never to make one up. A line without a price shows as TBD and is not in the total.
- Each line is tied to an item of your price book or a JMJ starter item when one matches, so your budget after the sale has the right cost codes.
- A template prices only the lines your price book has. If you give prices in the chat, Claude builds the lines itself instead.
- JMJ Build works out the totals.
- You get a list of what to check. Quantities read from plans are estimates, so check them before you send anything.

## What changes, and when

- By default nothing in JMJ Build changes until you approve it.
- When a change needs your approval, Claude can ask you in the chat. You see a summary of what will be saved and what to check, and choose "Save it in JMJ Build" or "Do not save". Claude never chooses for you.
- Otherwise Claude gives you a link to a page in JMJ Build, where you approve it or turn it down. If you do not answer the question in the chat in time, nothing is saved, and the change can still be approved on its page until the link runs out, 7 days after Claude prepared it. If something it relies on changed since then, it is not saved and Claude has to prepare it again.
- Always on the page, never in the chat: publishing a schedule, any schedule or crew change (including a new job with schedule items), daily log entries and site walks, imports, and changing or approving a purchase order. Long changes go to the page too. Some places Claude runs do not show the question, and there you use the link.
- If the account owner allows it and you turn it on for yourself, new items such as jobs, drafts and to-dos are saved without that step. Changes to what is already there, crew on a schedule item, daily log entries, site walks, imports, publishing a schedule and approving a purchase order always need your approval.
- Claude cannot send an estimate or an order, pay anything or delete anything in JMJ Build. You do that there.
- Claude cannot hand a file to JMJ Build or open one stored there. To bring in a list, it gives you a link to the import page, or puts in the rows you pasted. Attach plans and quotes to the chat.
- With JMJ Billings, Claude can look at where your open invoices stand, if you allow it when you connect. It sees no amounts there and cannot change anything. If you connected before this was added, connect again to allow it.
- Messages to vendors go from your own email, after you approve them. JMJ Build does not read your inbox.
- Amounts from QuickBooks are not shown.
- JMJ Build for trades has no full estimates or budgets here. The guides say what works instead, such as a takeoff table you can use for a quick quote.

## What data it uses

The plugin is text files and one server address. It runs no code. It connects to one server, which is JMJ Build itself. What Claude looks up or prepares goes through that server with your login. The plugin itself stores nothing. What you attach to a chat is handled by Anthropic under its terms.

[Privacy policy](https://portal.jmjbillings.com/privacy-policy)

## Claude Code

The guides work in Claude Code too, but you cannot sign in to JMJ Build from there. Connect JMJ Build in your Claude account first, on the web, desktop or mobile. Then use Claude Code signed in with that same account.

If Claude Code lists a jmj-build server from this plugin and asks you to sign in to it, turn that server off there. It has the same address as the connector, and only one of them is shown.

## Something is not working

- **Claude has no JMJ Build tools.** Open Connectors in Claude, add JMJ Build and press Connect.
- **It says the account owner has to connect first.** Ask the owner to connect once. Then connect your own login.
- **The approval link has expired.** Links work for 7 days, also after a question in the chat that you did not answer. Ask Claude to prepare it again and use only the new link.
- **A tool says it is not part of JMJ Build for trades.** That is expected. Do that part in JMJ Build.

Help: [Use JMJ Build from Claude](https://www.jmjbillings.com/build/claude), or write to info@jmjbillings.com.

## License

MIT. See the LICENSE file.

Claude is a trademark of Anthropic, PBC.

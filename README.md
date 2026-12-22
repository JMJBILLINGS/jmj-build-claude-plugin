# JMJ Build

Nine guides that show Claude how to do office work for a contractor or a trade company, using the company's own jobs, prices and schedule in JMJ Build. Ask in plain words. Claude looks things up, prepares the work, and tells you what to check.

## What you need

- A JMJ Build account with an office login. Crew logins cannot connect.
- The [JMJ Build connector](https://claude.ai/directory/jmj-build), connected with your own login. The account owner connects first.

The plugin adds no tools and no access of its own. It names the same server as the connector, so with both you see one set of tools.

## Install

In Claude, open the plugins page, select JMJ Build and select Add. In Claude Code, once the plugin is listed in Anthropic's directory:

```
/plugin install jmj-build@claude-plugins-official
```

## The guides

| Guide | What it does |
|---|---|
| estimate-a-job | Takes quantities off plans or your notes, shows where each one came from, prices them from your numbers and sets up a draft estimate |
| new-job-from-summary | Sets up a job from a call summary or an email |
| morning-brief | What needs you today, across your jobs |
| draft-a-po | Drafts a purchase order for a job |
| compare-bids | Puts vendor quotes side by side and shows what each one leaves out |
| payables-review | What you owe vendors and what is due soon |
| daily-log | Writes up what happened on site |
| customer-update | Writes an update for you to send to a customer |
| similar-jobs | Checks a job or an estimate against your finished jobs |

## Try it

- "Here are the plans for a garage addition. Work out the quantities and set up a draft estimate."
- "Here are my notes from the walkthrough. Set up the job with a draft estimate."
- "What needs me today?"
- "Compare these two quotes for the framing."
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
- Otherwise Claude gives you a link to a page in JMJ Build, where you approve it or turn it down. If you do not answer the question in the chat in time, nothing is saved, and the change can still be approved on its page until the link runs out, 24 hours after Claude prepared it.
- Always on the page, never in the chat: publishing a schedule, any schedule or crew change (including a new job with schedule items), daily log entries, and changing or approving a purchase order. Long changes go to the page too. Some places Claude runs do not show the question, and there you use the link.
- If the account owner allows it and you turn it on for yourself, new items such as jobs, drafts and to-dos are saved without that step. Changes to what is already there, crew on a schedule item, daily log entries, publishing a schedule and approving a purchase order always need your approval.
- Claude cannot send an estimate or an order, pay anything or delete anything in JMJ Build. You do that there.
- Claude cannot put a file into JMJ Build or open one stored there. Attach plans and quotes to the chat.
- Amounts from QuickBooks are not shown.
- JMJ Build for trades has no full estimates or budgets here. The guides say what works instead, such as a takeoff table you can use for a quick quote.

## What data it uses

The plugin is text files and one server address. It runs no code and has no hooks. It connects to one server, `https://build.jmjbillings.com/mcp`, which is JMJ Build itself. What Claude looks up or prepares goes through that server with your login. The plugin itself stores nothing. What you attach to a chat is handled by Anthropic under its terms.

[Privacy policy](https://portal.jmjbillings.com/privacy-policy)

## Claude Code

The guides load in Claude Code. Signing in to JMJ Build from Claude Code is not available: the connector's sign-in works in Claude on the web, desktop and mobile. This is what to do instead:

1. Add the JMJ Build connector to your Claude account and connect it there.
2. Use Claude Code signed in with that same account. It can use the connectors of your account.
3. If `/mcp` shows this plugin's jmj-build server asking you to sign in, turn that server off there. Until you do, Claude Code may show only this server and not the connector, because both have the same address.

This does not work when Claude Code runs on an API key or through another cloud provider.

## Something is not working

- **Claude has no JMJ Build tools.** Open Connectors in Claude, add JMJ Build and press Connect.
- **It says the account owner has to connect first.** Ask the owner to connect once. Then connect your own login.
- **The approval link has expired.** Links work for 24 hours, also after a question in the chat that you did not answer. Ask Claude to prepare it again and use only the new link.
- **A tool says it is not part of JMJ Build for trades.** That is expected. Do that part in JMJ Build.

Help: [Use JMJ Build from Claude](https://www.jmjbillings.com/build/claude), or write to info@jmjbillings.com.

## License

MIT. See the LICENSE file.

Claude is a trademark of Anthropic, PBC.

# featuresvote pricing: what the free plan really includes, what the extra $20 a month buys on Pro, and when the $239 Lifetime plan pays off (full plan comparison + the limits buried in the docs)

Featurevote has four plans: **Free at $0**, **Growth at $9 a month billed yearly ($108) or $12 billed monthly**, **Pro at $29 a month billed yearly ($348) or $35 billed monthly**, and **Lifetime at a single $239 payment**. Nothing about the price scales with voters or requests: every plan takes unlimited requests, unlimited votes and unlimited voters.

The short verdict: start on Free, move to Growth when you want the badge gone or Slack and private Research, and only pay for Pro if you need the board on your own domain. Lifetime is cheaper than three years of Growth, but it drops the one feature Pro exists for.

> **Quick pick:** most teams land on **Growth at $9/month billed yearly ($108)**. It removes the badge, unlocks Hidden and Private boards, Slack, webhooks, surveys, email from your own domain and private Research, and raises the per-email ceiling from 50 people to 500.
> 👉 [Compare all four plans and current prices](https://features.vote?via=productvotes)

## All four Featurevote plans side by side

| Plan | Price and billing | Email limit (one send) | Key extras | Best for | Link |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0, no card | 50 | Public board, roadmap, changelogs, Feedback Inbox, unlimited votes; no badge hiding, no Slack, no private Research | Validating demand before you spend anything | [View plan](https://features.vote?via=productvotes) |
| **Growth** | $9/mo billed yearly ($108) or $12 monthly | 500 | Badge off, own-domain email sending, private Research, Hidden and Private boards, Slack, webhooks, surveys | Most SaaS teams collecting real feedback | [View plan](https://features.vote?via=productvotes) |
| **Pro** | $29/mo billed yearly ($348) or $35 monthly | 1,000 | Everything in Growth plus a **custom domain, set up with you** | Teams that need the board on their own domain | [View plan](https://features.vote?via=productvotes) |
| **Lifetime** | $239, paid once | 1,000 | Growth features with the Pro-level email ceiling, but **no custom domain** | Long-term use where a custom domain doesn't matter | [View plan](https://features.vote?via=productvotes) |

Every plan, including Free, includes the public board, voting without an account, the roadmap, changelogs, the Feedback Inbox, and the integrations with Patreon, Discord and AI clients over MCP. Prices are in US dollars and payments run through Stripe.

## What the free plan actually gives you

More than the $0 usually buys. Users post ideas, vote and comment without logging in, your team can manage an unlimited number of requests, and you get the roadmap, changelogs and Feedback Inbox on day one. If you link to the board from inside your own app, you can pass a name and email in the URL so Featurevote knows who is talking, with no SSO setup and no extra cost.

Free is a real plan rather than a trial. There is no credit card, no expiry date and no automatic downgrade after two weeks.

The one hard ceiling is email: **a single email can go to 50 people**. That counts changelog emails, the "your request shipped" emails to voters, and notification emails to your team. Small boards never hit it. A board with a few hundred voters will, and the workaround isn't graceful, because Featurevote doesn't send a partial batch.

## Growth vs Pro: what the extra $20 a month buys

A custom domain, and a higher email ceiling. That's the list.

Growth already covers the features people usually switch plans for: hiding the Featurevote badge, Hidden and Private boards, Slack, webhooks, surveys, sending email from your own domain, and private Research. Pro adds **a custom domain, "set up with you"**, meaning it's a hands-on setup rather than a self-serve toggle, and doubles the per-email ceiling from 500 to 1,000.

Watch one distinction that catches people out. "Emails from your own domain" (the sender address on your notifications) is available from Growth up. "Custom domain" (the board living at your own URL) is Pro only. They read similarly in a pricing table and they are not the same thing.

On price: yearly billing puts the gap at **$240 a year** ($348 versus $108). Monthly billing puts it at $23 a month ($35 versus $12). If nobody on your team has asked for the board on your own domain, that money buys you nothing else.

👉 [See exactly what Pro adds on top of Growth](https://features.vote?via=productvotes)

## Lifetime at $239: the arithmetic

Lifetime costs about **2.2 years of Growth billed yearly** ($239 ÷ $108) or **8.2 months of Pro billed yearly** ($239 ÷ $348). Past roughly two years and two months, it beats Growth on total spend. Three years of Growth yearly comes to $324; three years of Pro yearly comes to $1,044.

It also gives you the Pro-level email ceiling of 1,000 people per send, so you're not buying the small-plan limit forever.

The catch is written plainly in the plan table: **Custom domain is "No" on Lifetime.** If your board has to live on your own domain, Lifetime isn't a discount on Pro, it's a different product. Teams that need the custom domain either pay $348 a year for Pro or go without the feature.

For everyone else, Lifetime is straightforward: pay once, keep badge hiding, Hidden and Private boards, Slack, webhooks, surveys, own-domain email and private Research at a 1,000-recipient ceiling.

👉 [Check the Lifetime price before you commit to another year of Growth](https://features.vote?via=productvotes)

## The real yearly cost, including the monthly-billing penalty

Paying monthly costs more on both paid plans, and the gap is bigger than it looks at $9 versus $12:

- **Growth:** $108 a year versus $144 ($12 × 12). Yearly saves **$36, about 25%**.
- **Pro:** $348 a year versus $420 ($35 × 12). Yearly saves **$72, about 17%**.

If you're unsure whether you'll keep the board, monthly billing is a fair insurance premium at $3 or $6 a month extra. If you already know you're keeping it, yearly is the cheaper path on both plans.

Nothing in the published pricing scales with usage: no per-voter charge, no per-request charge, no per-seat line for your own team. The email ceiling is the only number that varies by plan.

## Limits that only show up in the docs

These are the details that decide whether a plan works for you, and they aren't visible on a pricing card.

**The email limit is per send, and it fails closed.** If your list is larger than your plan allows, no email goes out at all. For changelogs, the publish screen warns you before you publish, which is the one place you get a second chance to notice.

**Downgrading doesn't delete what you built.** If a paid plan ends, the badge comes back on your board and in your emails. A Hidden or Private board stays exactly as it is, and Slack, webhooks and surveys you already configured keep working. Setting up new ones requires a paid plan again. That's a softer landing than most tools offer.

**Research needs a paid plan.** Private Research sources and insights are included in Growth, Pro and Lifetime. The same paid-plan requirement applies to the app and to the MCP connection, alongside workspace permissions and an explicit Research consent step.

## Cancelling, changing plans and what the docs don't say

You can change or cancel from your account's billing settings at any time. The plan keeps working until the end of the period you already paid for, and invoices live in the Stripe billing portal.

What the published material doesn't include is a refund window. Cancellation stops the renewal, not the current period. If a refund matters to you, ask before paying: support is answered by a founder, usually the same day, so you'll get a straight answer rather than a template.

## FAQ

**Is the Free plan a trial?**
No. It's a permanent plan with unlimited requests, votes and voters, no credit card and no expiry.

**Do voters need an account?**
No. Anyone can submit, vote and comment on the public board without logging in. Passing a name and email through the URL from your own app is optional.

**Can I hide the board from the public?**
Yes, from Growth up. A Hidden board opens only for people arriving through the button or embed on your site; a stranger with the link sees nothing and the board stays out of Google. Setup is one access key pasted into the snippet you already have.

**Which languages does the public board support?**
English, Swedish, Spanish and French. Each board has a language setting: pin one, or match the visitor's browser automatically.

**What happens if my email list is bigger than the plan allows?**
The email isn't sent. No partial delivery, no automatic splitting. Changelog publish screens tell you before you publish.

**Can I keep my board if I stop paying?**
Yes. The board stays, a Hidden or Private board stays hidden or private, and existing Slack, webhook and survey connections keep running. New ones need a paid plan.

## Which plan to buy

Match the plan to the constraint you actually have:

- **Just want a public board with unlimited voting** → Free. 50 recipients per email is the only thing to watch.
- **Need the badge gone, Hidden boards, Slack or private Research** → Growth at $9/month yearly. This is where most teams should be.
- **Need the board on your own domain** → Pro. There is no cheaper route to that feature, including Lifetime.
- **Staying more than two years and don't need a custom domain** → Lifetime at $239, which also lifts the email ceiling to 1,000.

Two things to confirm before you pay. First, your typical email list size, since the ceiling is per send and an over-limit email simply doesn't go out. Second, whether "custom domain" is on your requirement list, because it decides between Growth, Pro and Lifetime more than any other line in the table.

👉 [Start on the free plan and upgrade only when you hit a limit](https://features.vote?via=productvotes)

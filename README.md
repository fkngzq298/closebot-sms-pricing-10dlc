# Instant SMS Lead Response AI: What CloseBot Costs, Which Plan You Need, and Why 10DLC Sets Your Real Go-Live Date

CloseBot is an AI agent that answers inbound leads by text, qualifies them, follows up and books the call, sold in three published tiers (Free, Business, Agency) plus a custom tier for HIPAA work. The Free plan covers 100 AI replies a month at no cost. The paid entry point lands somewhere between $81 and $97 a month depending on which CloseBot page you read and whether you pay yearly, and CloseBot's own pages have quoted different numbers, so treat any figure as something to confirm at checkout rather than a settled price.

Below is the full plan table, the per-message billing model that decides what you actually pay, the 10DLC registration calendar that decides when you can legally send anything at all, and the cases where this tool is the wrong purchase.

> **Quick verdict:** start on Free (100 AI replies a month, $0) to build and test an agent. Move to Business when you pass that ceiling and want up to 100,000 replies with no per-message fee and unlimited seats. Agencies reselling AI setters to clients need Agency for the white-label portal and re-billing. 👉 [See the current CloseBot plan lineup](https://closebot.com/plans?fpr=li87)

## What CloseBot's plans actually include

| Plan | What you get | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | 100 AI replies/month included, unlimited AI agents, 1 seat; $0.08 per reply if you enable pay-as-you-go past the cap | $0 | Monthly, no commitment | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| Business | Up to 100,000 AI replies/month, unlimited team seats, unlimited training uploads, 15+ templates, no per-message fee | $97/mo month-to-month, or $970/year (about $81/mo) | Monthly or annual | [Check Business pricing](https://closebot.com/plans?fpr=li87) |
| Agency | White-label client portal, re-billing at your own markup, 50+ extra templates, 24/7 human support, plus per-message cost | $397/mo plus per-message | Monthly | [See the Agency plan](https://closebot.com/plans?fpr=li87) |
| Growth (custom) | HIPAA, quarterly audits, priority uptime and support | Custom quote | Contract | [Ask about the custom tier](https://closebot.com/plans?fpr=li87) |

**Read the price column with care.** The Free tier's 100-reply cap and the $0.08 overage rate come from CloseBot's own help documentation. The Business and Agency figures are what a November 2026 third-party audit recorded from CloseBot's pages, and that audit flagged the problem directly: CloseBot's plans page and its own earlier posts disagree on the entry price. There is also no refund policy, and paid plans carry a 7-day trial. Confirm the number in the checkout screen before you enter card details, because the marketing page is not reliable on this point.

## The per-message meter decides your bill, not the seat count

Seats are not the constraint here. Messages are.

On Free, you get 100 replies a month and then $0.08 each if you turn on pay-as-you-go. On Business, message costs are folded into the subscription up to 100,000 replies, so a high-volume inbound operation pays a flat amount regardless of seat count. That is an unusual structure for this category, where most vendors price per seat or per sub-account.

Agency changes the shape again. Agencies are billed per message and re-bill clients at whatever markup they set. The client tops up a wallet that pays into the agency's Stripe account; the agency tops up a separate wallet that pays CloseBot. Two official sources quote different per-message rates for this tier, $0.012 on the plans page and $0.006 in the help docs, so ask which applies to a new account before you build a client pricing model on top of it. The Agency base plan includes one user, with additional users at $5 each, markable up like everything else.

One cost trap is worth knowing before you design agents. A standard message counts as one segment. If you use the Agent Node with many tools attached and unlimited instruction size unlocked, those messages are billed as token costs instead, which means a single reply can consume more than one "segment" of your allowance. Tool-heavy agents cost more per conversation than simple qualifiers, and that difference shows up on the invoice rather than the feature list.

There is also a documentation conflict on AI provider costs. Older help docs state that CloseBot V2 requires your own Anthropic or OpenAI API key and that token costs are yours to pay. The current plans page says the opposite, that bring-your-own-key is not allowed for security reasons. Ask support which model applies to the account you are opening. 👉 [Compare the Free and Business reply limits](https://closebot.com/plans?fpr=li87)

## "Instant" is a range: why the speed numbers in this category don't compare

Every vendor in this space leads with a number in seconds, and none of the numbers measure the same thing.

Plura's product page advertises under 3 seconds response time for AI SMS. Its long-form article describes first contact in under 5 seconds across voice, SMS and RCS. Verse advertises 15 seconds, and its scope is SMS, RCS, email and ringless voicemail. So one figure is an SMS product-page stat, one covers three channels including voice, and one covers four channels where email and voicemail are part of the mix. A 15-second claim that includes voicemail drops is not slower than a 3-second claim that only counts a text, and neither is independently measured. Both are marketing claims from the companies selling the software.

The same caution applies to the most repeated statistic in this category. Plura displays a 98% open rate on its product page, and its own article admits the number is an upper-bound estimate rather than a measured result, because SMS has no open-tracking mechanism. Nobody can observe an SMS open. Quote it as a vendor estimate or don't quote it.

CloseBot's public pages reviewed for this article don't publish a response-time figure at all. Its positioning is agent capability, booking outcomes and agency white-labeling, with a claim of over 1 million booked appointments across industries. If a sub-five-second first touch is a hard requirement for you, get the number in writing and run a live form fill through the agent before you commit to annual billing. That test costs an afternoon and settles the question better than any comparison table.

## 10DLC registration is your real go-live date

Here is the part that decides whether "instant" means anything. In the US, automated application-to-person SMS runs on 10-digit long codes registered through The Campaign Registry. Since February 2025, every major US carrier blocks unregistered A2P messages outright, and it does so without a delivery notification. Your dashboard shows a sent message; the lead's phone never receives it.

Registration happens in two stages. Brand registration typically completes within hours to two business days. Campaign approval often takes one to four weeks, depending on the provider's carrier relationships. Your AI can be configured in an afternoon and still be unable to legally deliver a single text for a month.

Which raises a question worth asking before you sign anything: who owns the registration? If your sending number lives inside a CRM like HighLevel or HubSpot, the brand and campaign may sit with that platform rather than with CloseBot. CloseBot's native integrations are HubSpot and HighLevel, so this is a practical question, not a hypothetical one. Get a straight answer on who files the campaign, whose EIN is on the brand, and how long their last ten approvals took.

While the campaign is pending, build the agent. A free tier with 100 replies is enough to write and test the qualification flow without burning paid months on a number that can't send. 👉 [Build and test on the Free plan while 10DLC clears](https://closebot.com/plans?fpr=li87)

## The TCPA math behind every automated text

The Telephone Consumer Protection Act, codified at 47 U.S.C. § 227, sets statutory damages at $500 per message for standard violations and $1,500 per message for willful ones, with no cap on aggregate exposure. At 500 messages a month, a consent-recording gap is not a rounding error.

Consent records should capture the phone number, the exact opt-in language shown at the point of collection, a UTC timestamp, the IP address, the source URL and the opt-in method. If your forms don't store those fields, the AI is not the weak link in your compliance chain.

Three more requirements apply to every send. The FTC's Do Not Disturb registry and state-level DNC lists cover SMS, not just voice calls. Quiet hours have to be enforced per recipient time zone. Opt-out keywords STOP, UNSUBSCRIBE, CANCEL, END and QUIT must be honored immediately, with the request added to your internal do-not-contact list within 10 business days.

None of this is legal advice, and every vendor in this category says the same thing in their own footnotes: compliance responsibility stays with the operator. Run your consent flow past counsel before you scale volume.

## Where the AI stops and a human starts

The handoff is where most speed-to-lead deployments quietly fail. A lead texts at 9 a.m., gets qualified by the bot, then takes a call at noon with a rep who opens by asking what the lead needs. The lead has already answered that question once.

Plura solves this with a shared conversation database keyed to the phone number or email, so voice and SMS agents read the same record and the rep taking a transfer sees the thread. Verse solves a different slice of it by syncing qualification data into the CRM as the conversation progresses. Both approaches address the same underlying problem from opposite ends.

CloseBot's answer runs through its native HubSpot and HighLevel integrations and its Agent Node, which can call custom tools during a conversation. What you need to verify for your own stack is narrower than the feature list: does the full transcript land on the contact record before a human dials, can the agent hand off mid-thread without dropping context, and does the booking write back to the calendar your team actually uses. Ask for a live walkthrough of a handoff, not a screenshot of one.

## What buyers actually complain about

Reviews on G2 describe fast, natural replies to new leads, praise for the Agent Node's flexibility in information gathering and custom tool calls, and one agency reporting over $500k in gross commission income generated for real estate clients. That's the upside.

The complaints are specific and worth pricing into your rollout. Reviewers report bugs and glitches that cause timeouts or leave messages unsent, human support that hands tickets between agents without reading the history, and a learning curve for non-technical users who know what they want the agent to do but have to figure out the platform's way of doing it. One reviewer described the platform as handling most of the heavy lifting, and wished for more access under the hood.

Practically, that means checking your delivery logs for the first two weeks rather than trusting the dashboard's sent count, and budgeting a few days of build time even on a template-driven setup. A dropped message during a launch week is indistinguishable from a lead who never replied.

## When you shouldn't buy CloseBot

Three situations where the answer is no.

**You're a one-person service business taking a handful of texts a week.** CloseBot is a builder, and building costs your time. A done-for-you responder that ships with an owner dashboard, AI summaries and lead statuses runs $199/month with a 7-day free trial and cancellation anytime, which is more than CloseBot's Business tier costs but requires no configuration. For a solo operator, the setup hours are the expensive part.

**You don't have a compliant business entity or can't wait a month.** Without a brand and campaign that can clear 10DLC, no software will get your texts delivered. A human answering the phone for four weeks beats a subscription you can't use.

**You're not on HubSpot or HighLevel and need deep two-way sync.** CloseBot's native integrations are those two. Anything else means an integration project, and you should scope it before you scope the agent.

## How to choose, and what to confirm before you pay

Match the tier to your volume and business model:

- **Testing the concept, or under 100 AI replies a month:** Free. No card, no commitment, unlimited agents to build with.
- **Inbound operation past 100 replies, or a team that needs seats:** Business. Up to 100,000 replies, unlimited seats and uploads, no per-message fee. This is the tier most direct businesses should be on.
- **Agency reselling AI setters to clients:** Agency. The white-label portal and re-billing wallet are the whole point, and the markup is yours to set.
- **Healthcare or any workflow requiring HIPAA and audits:** the custom tier. Don't try to stretch Business into a compliance regime it wasn't sold for.

Four things to confirm in writing before you enter payment details. The actual price at checkout, since CloseBot's own pages have disagreed on it. The refund position, which is currently none, alongside the 7-day trial on paid plans. The per-message rate that applies to your account type, given the $0.012 and $0.006 discrepancy in official sources. And who files your 10DLC brand and campaign, with a realistic approval window attached.

Get those four answers and the decision takes about ten minutes. Skip them and you'll discover the gaps in month two, after the annual charge has cleared. 👉 [Open CloseBot's plans page and confirm the current price at checkout](https://closebot.com/plans?fpr=li87)

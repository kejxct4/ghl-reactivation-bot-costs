# GHL Database Reactivation AI Bot: What the Native Outbound Setup Costs, How the 5 Follow-Ups Work, and When You Need CloseBot (Plans and Per-Message Rates)

GoHighLevel can text your dormant leads first, chase them up to five times, answer whatever they reply and put a call on the calendar without a single workflow. It's a Labs feature called Conversation AI | Outbound AI Agents, it runs on SMS only for now, and a November 2026 walkthrough booked a fit call **2 minutes 40 seconds** after the lead's first reply on about **3 cents** of AI usage. Add nine texts at roughly a penny each with carrier fees and that booked call came to **13–15 cents**.

Below: the setup order that works, the three settings that decide whether replies get answered or sit in an inbox, the real cost picture, and CloseBot's plans and per-message rates for the cases where the native agent runs out of road.

**Quick pick.** Run your first reactivation on the native Labs feature with a test list of five to ten contacts and a drip of one message at a time. There's no separate AI Campaigns subscription to buy, so your only cost is SMS plus Conversation AI usage. If you're an agency selling done-for-you agents, or you need qualification gates, calendar-aware booking tools and a white-label portal, CloseBot's Agency plan is built for that. Its Free plan includes 100 messages a month and paid plans come with a 7-day trial.

👉 [Check CloseBot's current plans and per-message rates](https://app.closebot.com/a?fpr=li87)

## CloseBot plans: what each tier actually costs per message

| Plan | Who it's for | Message economics | Notes from the plan page | Start |
| --- | --- | --- | --- | --- |
| **Free** | One-person shops testing an agent | 100 messages a month included, then **$0.08 per message** | No fee, no commitment | [Start on the CloseBot Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own agents | Per-message cost is included in the plan price up to your limit, with wallet-based overage protection past it | Built for businesses, not resellers | [Open the Business plan signup](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies selling done-for-you agent offers | **$0.012 per message**, flat, re-billable at whatever markup you set | White-label client portal, unlimited team seats, up to 100k AI replies, unlimited training uploads, re-bill all costs, 24/7 human support | [See the Agency plan and start the trial](https://app.closebot.com/a?fpr=li87) |

Four things about that table decide your real bill.

**Your own model keys.** CloseBot V2 runs on API keys you supply for Anthropic or OpenAI, and those token costs aren't covered by the plan. The per-message rate pays for CloseBot's orchestration, not the model.

**Segments, not conversations.** One message equals one segment unless you use the Agent Node with a large tool set, which switches to token billing and can charge several segments for a single message.

**Rate discrepancy on agency plans.** The pricing page states a flat $0.012 per message for agencies. CloseBot's help docs still show $0.006 per message on agency plans, with one user included and $5 per additional user. If you're modelling reseller margin, confirm which rate your account sits on before you quote a client.

**No refunds.** There's a free plan and a 7-day trial on any paid plan, then you're billed. The trial is the risk window, not a money-back period. Knowledge uploads are billed on text size only, and 1MB of text is roughly 1,000 pages, so a normal FAQ library adds very little.

## How the native GHL reactivation bot runs, in order

Do these in sequence. Outbound won't send until the agent is activated, and a campaign can't use an agent that hasn't been.

1. **Turn on Labs.** Settings > Labs > enable Conversation AI | Outbound AI Agents. In agency accounts, open the sub-account's Features and Limits and make sure Conversation AI is ticked, or the Conversation AI menu won't open at all.
2. **Check the number.** Toll-free numbers need toll-free verification and carriers block every text until it clears. A local number under the account's approved A2P registration texts right away.
3. **Build the list.** Contacts > Advanced Filters > Last Appointment with a date operator that matches what "dormant" means for you, then + Add Nested Filter > DND set to SMS DND disabled. Narrow further with a tag, pipeline stage or custom field. Name it Reactivation and set 100 contacts per page so you can read the names.
4. **Build the agent.** AI Agents > Conversation AI, or Guided Form Setup > Create New Bot > Appointment Booking. Set the brand voice, bind the SMS channel in Bot Settings, pick the calendar and the details to collect in Bot Goals, and load the questions dormant contacts always ask into Bot Training. Save as Suggestive first, then move it to Autopilot.
5. **Activate outbound.** Deploy > Outbound, choose the sending number, confirm SMS compliance and the agent's outbound configuration, then switch it on. Test agent > outbound lets you play the lead; nothing in the tester reaches a real contact and the name field stays blank.
6. **Launch as a drip.** Contacts > AI Campaign, or select contacts and click Start AI campaign. Choose your Smart List or a prebuilt segment: engaged contacts, uncontacted new leads, open opportunities with no activity, no appointment since, lost opportunities, each with a 7, 15 or 30 day window or a custom one. Set the batch size, interval, weekdays and hours.

## The three settings that decide whether replies get answered

A well-prompted agent still loses replies if any one of three things is missing: it's in Autopilot, it's bound to the SMS channel, and it's assigned to the campaign. Miss one and the reply lands in your inbox with nobody on it. Turn on "Assign this agent when a contact replies" so the same agent picks up every thread.

Then check your older automations. A follow-up sequence from last year still firing at the same list will text people who are already mid-conversation with the bot.

## What the first text should say

Engagement is the job of message one. Selling is not. A workable opener asks whether they're still looking to grow and reminds them they enquired a while back.

The second message is where most campaigns either start a conversation or get blocked. Damian Qualter's demo uses "my manager asked me to reach out, I don't want to annoy anyone, are you still interested?" It lowers the barrier and makes a yes or a no easy to give, which is all you need at that stage.

Qualify on four things: what they need, where they're up to, timescale, and budget only if it changes what your team does next. Someone with no budget who is just looking shouldn't be offered a call at all.

Three ways to close: book into the calendar (the usual default), live transfer to a salesperson if they're free to talk now, or a callback at a set time with a caller ID they'll recognise as your office line.

Add a one-line description of the call format to the agent's instructions. In the November build the agent was asked whether the call was a sales pitch and said it didn't know the format rather than inventing one, which is honest but costs you a beat in the conversation.

## What a reactivation campaign actually costs

HighLevel hasn't announced a separate price for AI Campaigns. Normal SMS charges and Conversation AI usage apply, the same as before the feature existed.

AI usage bills every reply as its own line item. The model list includes Claude and Gemini, and choosing a small model doesn't drop a reply to that model's price, because HighLevel runs two of its own GPT models behind the scenes on the same reply. That's why the per-reply cost comes in above the sticker price of the model you pick.

The 13–15 cents figure is one conversation, not a rate card: 3 cents of AI plus nine texts at about a penny each in and out with carrier fees. A thousand-contact blast will cost more than a thousand times that number if people reply.

Platform safety limits apply even though campaign length isn't hard-capped, and HighLevel's own example is 1,000 SMS per minute at a one-minute frequency. Pause and Cancel are also limited to eligible job types such as queued bulk SMS, so don't plan on stopping a running campaign mid-flight. Test small, then scale.

## Where the native bot stops

- SMS only. No email, no WhatsApp, no voice.
- Automatic follow-ups cap at five per conversation.
- The plain-language audience builder (Build with AI) is marked coming soon, and so are opening messages that pull open opportunity value, deal stage, notes and appointments from the CRM.
- No white-label portal and no client re-billing layer, which matters if you're an agency.
- Holiday blocking isn't built in. Calendar open hours will happily book a call on Thanksgiving, which is exactly what happened in the demo build.

## CloseBot on top of HighLevel: what the extra layer does

CloseBot connects a HighLevel sub-account as a conversation source through OAuth, then replies to eligible conversations on supported HighLevel channels using a job flow, persona, tools and filters you configure. Its tools cover checking availability, booking, rescheduling and updating the contact. A qualified node gates those tools, so a lead who hasn't answered your qualifying questions can't reach the booking step.

Booking queries the connected calendar for real availability rather than relying on times written into a prompt. There's also a debugging panel for testing before deployment and a Sales Intelligence Pixel tied to connected sources.

What that buys you over the native agent: a visual flow with real gates, one bot running across multiple sub-accounts, and an agency layer with a white-label portal and re-billing.

On G2, reviewers consistently mention reply speed and natural tone, the HighLevel connection, the builder and debugging panel, and the free tier. One support team reports saving 2–3 hours a day with about 2% of bot responses needing revision. Those are reviewer claims, not audited figures.

| What you're comparing | Native GHL AI Campaigns | CloseBot |
| --- | --- | --- |
| Where it lives | GHL Labs feature, no extra subscription | Separate app connected to HighLevel via OAuth |
| Channel | SMS only | Conversations on supported HighLevel channels |
| Who starts the conversation | Smart List or prebuilt segment, plus CRM triggers such as form submitted, lead ad, contact created, appointment booked | Job flow running on a connected source |
| Follow-ups | Up to 5 automatic, sent inside active hours in the lead's time zone | Defined inside the flow |
| Qualification gating | Handled by prompt instructions | Qualified node blocks tools until criteria are met |
| Booking | Appointment booking action against a chosen calendar | Availability check, book, reschedule, update contact |
| Billing | SMS plus Conversation AI usage; no separate AI Campaigns fee announced | Plan fee plus per-message rate plus your own model tokens |
| Agency resale | Not part of the feature | White-label portal, re-billing, team seats |

## Which one to pick

**You just want to text old leads and book calls from GHL.** Use the native Labs feature. Build the Smart List with the date filter and the DND filter together, drip one at a time, watch the first replies yourself for a few days, then widen the batch.

**You're an agency reselling AI receptionists or booking agents.** CloseBot's Agency plan is the tier built for that, with the white-label portal and markup you keep. Confirm the per-message rate on your account first, because the docs and the pricing page disagree.

**You want a flow builder and gated qualification for one business.** CloseBot's Business plan covers it, and message costs are included up to your limit. Start on the Free plan if you're unsure of your monthly volume, since 100 messages tells you a lot about reply rates before you pay anything.

👉 [Compare CloseBot's Agency and Business plans side by side](https://app.closebot.com/a?fpr=li87)

## Before you launch either one

Confirm written consent for SMS on every contact you're about to text, and fix A2P registration or carrier filtering first, because an AI campaign makes a delivery problem worse rather than hiding it.

Filter out SMS DND contacts at the list stage and leave the AI disclaimer on the first message. Block holidays in the calendar, not just outside business hours. Verify the agent is in Autopilot, bound to the SMS channel and assigned to the campaign before the first send.

Then run the test: five to ten contacts you control, drip batch of one, and reply in the voice of an annoyed customer rather than a friendly one. If the agent handles that without inventing answers, you're ready for the real list.

👉 [Open CloseBot's plan page and pick the tier that matches your volume](https://app.closebot.com/a?fpr=li87)

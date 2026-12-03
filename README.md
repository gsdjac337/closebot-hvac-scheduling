# HVAC AI Scheduling Software: Can CloseBot Book the Job, What $64/Month Covers, and When You Still Need a Full FSM (Plans, Message Limits, Trial Terms)

CloseBot's public pricing runs from a free tier with 100 messages a month to a **$64/month** Core plan for businesses, plus an Agency tier built for resellers. What it does is qualify a lead in a chat thread and write the booking into your CRM calendar. What it does not do is route trucks, balance a dispatch board, or hold refrigerant records. Whether that makes it the missing piece or a duplicate of software you already pay for depends entirely on which half of your lead flow is leaking.

This breaks down all three plans, how per-message billing behaves as volume climbs, the four filters any real scheduling engine should apply before it recommends a technician, and the specific situations where an HVAC contractor should not buy CloseBot at all.

> **Most HVAC shops should start on the Free plan and watch message volume for two weeks.** 100 messages a month is enough to learn whether chat leads convert before you commit to **$64/month** on Core. Agencies reselling to contractors want the Agency tier, where messages bill at **$0.012** and you set your own markup. Paid plans carry a 7-day trial and there are no refunds, so use the trial.
>
> 👉 [Compare CloseBot's Free, Core and Agency plans](https://closebot.com/plans?fpr=li87)

## All CloseBot plans side by side

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Build your own agent, 100 messages/month included, knowledge library billed on uploaded text size | $0, then **$0.08 per message** past 100 | Monthly, no commitment | [Start free](https://closebot.com/plans?fpr=li87) |
| **Core** | Lead qualification and booking for businesses of any size; message costs included up to your plan limit, with wallet-based overage protection | **$64/mo USD** | Monthly | [See Core pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | White-label, client rebilling, one user included, **$5 per additional user**, messages rebillable at your markup | Base fee quoted per account, plus **$0.012 per message** | Monthly, 7-day trial | [Start the Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two billing details matter more than the headline numbers. First, a "message" is a segment, and if your agent uses the Agent Node with a large tool set and long instructions, you are billed token costs instead, which can mean several segments per message. Second, knowledge library storage is charged on the actual text size of what you upload, and 1MB of text is roughly 1,000 pages, so a handful of spec sheets and price books is not going to move your bill.

## What CloseBot actually is, and where it stops

CloseBot is conversation AI for lead qualification and booking inside a CRM, with native HubSpot and HighLevel integrations. The agent works through a sequence of micro-goals (confirm the property, capture the system type, check the service area, offer times), writes what it learns into structured CRM fields, answers an off-topic question from your knowledge base, then returns to the qualification step in the same reply. Booking happens inside the thread rather than by dropping an external scheduling link, which matters because scheduling pages bleed mobile users.

That is a genuinely useful layer for an HVAC shop whose leads arrive as texts, form fills, WhatsApp messages and social DMs. It is not a field service management system. It has no dispatch board, no technician skill matrix, no truck inventory, no maintenance agreement engine and no equipment history tied to a serial number.

The integration question is the one to settle before you pay anything. If your operation runs on HubSpot or HighLevel, CloseBot sits directly on top of the calendar and contact records you already use. If your office runs on ServiceTitan, Housecall Pro, Jobber or FieldEdge, confirm what the booking actually writes to and who approves it before you assume the appointment lands where your dispatcher can see it.

One more thing to verify against your call volume: CloseBot's booking flow is built around messaging channels. Independent reviews of the platform describe it as SMS, WhatsApp and social messaging first, with voice handled by pairing a separate voice provider. If 90% of your no-heat calls come in by phone, that gap decides your architecture.

## What "AI scheduling" should mean: four hard filters and four ranking rules

Search results for HVAC AI scheduling software are full of claims that a tool "finds the best technician." The useful question is what happens before it ranks anyone. The most detailed vendor documentation in this category separates the process into two stages, and the split is worth copying into your own evaluation.

**Hard filters, applied with no exceptions.** A technician is removed from consideration entirely if they lack an exact skill match for the job, are already booked in that window, are over their daily job capacity, or are on time off or outside business hours. These are not preferences the engine weighs against other factors. They disqualify.

**Ranking, applied to whoever survives.** Travel distance from that technician's previous job, current workload balance, the customer's stated morning-or-afternoon preference, and performance history on similar job types. The output should be a recommended slot with written reasoning and at least one alternative, and a human clicks Accept before the visit exists.

Ask every vendor these five questions:

1. Does it show availability, or does it recommend a specific slot and explain why?
2. Is a skill a hard rule or a soft preference?
3. Does the engine check vacation blocks, company work hours and holidays, or only the shared calendar?
4. Is recurring seasonal maintenance a real recurrence engine tied to an agreement record, or a duplicated job?
5. What record does an online booking create, and who approves it?

Then apply the reality check that vendors rarely volunteer. The calendar does not fill or rebalance itself on a timer. Recurring maintenance comes from a workflow you configure. Automatic demand forecasting, seasonal capacity protection and overnight rebalancing sit outside these products, even the ones marketed hardest as AI dispatchers. Skills, capacity ceilings and availability all need initial configuration before any of it works.

CloseBot's role in that picture is upstream of all of it. It gets a qualified human with a confirmed address and system type onto the calendar. Routing that person to the right truck is a different purchase.

## Why response speed beats routing for most HVAC shops

78% of homeowners hire the first contractor to respond. That single number explains why so many HVAC software pitches now lead with answering rather than optimizing.

The three ways a job gets lost in a normal week are unglamorous. A no-heat call lands on a day already packed with tune-ups and someone has to reshuffle the board by hand. Visits get booked into whatever gap exists, so a technician spends the afternoon crossing town. Equipment details end up on paper or in a camera roll instead of on the job, and the return visit starts from zero because the follow-up was booked from memory.

Notice that two of those three are response and record problems, not routing problems. In an industry with 120,461 US contractors and $159.4B in revenue, the shop that answers in thirty seconds and books cleanly wins work that a better-optimized competitor never hears about.

That is the honest case for a tool like CloseBot. It also defines its ceiling. If your leads already get answered fast and your pain is a dispatcher manually rebuilding the board every morning, a conversational agent will not touch that pain.

## The real cost: per-message versus per-seat

HVAC software is usually priced per user per month. The benchmark in this category is $29 per user per month with a five-user minimum, which puts the floor at $145/month before you have handled a single lead, with a 14-day free trial and a free tier for teams of up to three. That model punishes headcount.

CloseBot prices on usage. On the free tier, the first 100 messages are included and anything beyond runs $0.08 each, so 300 messages in a month costs about $16 in overage. Core at $64/month bundles message costs up to your plan limit and adds wallet-based overage protection once you exceed it. Agency accounts pay $0.012 per message plus a base fee, include one user, charge $5 for each additional seat, and can rebill clients at whatever markup you set.

Which curve is cheaper depends on a number you can measure this week: how many inbound conversations you actually handle.

| Monthly conversation volume | What tends to fit |
| --- | --- |
| Under 100 messages | Free tier, $0 |
| A few hundred | Core at $64/month, since overage at $0.08 adds up fast |
| Thousands, or reselling to clients | Agency per-message rate with markup |

For a contractor, the two line items are not substitutes. An FSM covers dispatch, equipment records, maintenance agreements, invoicing and EPA documentation. CloseBot covers the conversation that turns an inquiry into a booked appointment. Budget both if you need both, and expect roughly $64 plus whatever your field service platform charges.

That EPA piece is not optional anymore. Since 1 January 2026, appliances holding 15 lb or more of HFC refrigerant need a leak rate calculated at every top-up (10% trigger for comfort cooling, 20% for commercial refrigeration), repairs within 30 days with verification tests, and records kept at least three years. A chat agent will never hold that data.

👉 [Start on the free plan and count your real message volume first](https://closebot.com/plans?fpr=li87)

## Who should skip CloseBot

**Shops already running a mature FSM with low digital lead volume.** You are paying for a dispatch board, an equipment history and a price book. Adding a conversational layer only pays if unreturned texts and slow form replies are a measurable problem.

**Anyone who needs routing solved.** Travel-aware scheduling, route sequencing and board rebalancing belong to the dispatch side of an FSM. CloseBot does not do them.

**Teams that need automatic demand forecasting or seasonal capacity protection.** No product in this comparison set includes those, including the ones that market hardest on AI.

**Shops where nearly every lead is a phone call.** Verify voice handling before you buy, because a messaging-first agent leaves the majority of your intake untouched.

**Two- and three-person crews that just need a shared calendar.** A free FSM tier covers that at no cost.

## What users actually report

Reviews of CloseBot on G2 cluster around speed to lead, ease of setup and round-the-clock coverage, with users describing it as faster to configure than building the same flows natively in GoHighLevel. The recurring complaints are worth knowing: one reviewer said the bot offers contacts only a few time slots per day even when the connected calendar shows more availability, and another reported that it does not always cancel appointments correctly. A third mentioned that the interface requires a lot of clicking to reach one place.

None of that is disqualifying, but it tells you what to test during the 7-day trial: run a reschedule and a cancellation end to end, and check that the times offered match the calendar your office sees.

## FAQ

**Can CloseBot dispatch a technician automatically?**
No. It books appointments into a CRM calendar. Assigning a technician to a truck, sequencing a day and rebalancing when a job runs long are FSM functions.

**Will it book someone who is on vacation or outside business hours?**
That depends on the calendar it writes to. Vacation blocks, company hours and holiday rules need to exist in the system of record, so confirm they are configured before you let the agent book unsupervised.

**Are skills and certifications treated as hard rules?**
Not in a chat agent, which has no technician model at all. If skill enforcement matters, that requirement belongs to your FSM, and you should ask whether an unmatched technician is filtered out or merely ranked lower.

**How do I see what happened on the previous visit?**
Through your field service platform's job history, not through CloseBot. Equipment records, photos and parts used live on the work order.

**Can I move my existing customer and equipment data across?**
CloseBot is not the system holding that data. If you are also changing your field service platform, ask about importing from spreadsheet exports of ServiceTitan, Housecall Pro, FieldEdge or QuickBooks, and get the field mapping done during the trial.

**Is there a refund if it doesn't work out?**
No refunds. There is a free plan and a 7-day trial of any paid plan before billing starts, so the trial is your entire risk window.

## How to decide

Match the tool to the leak you can name. Losing inquiries because nobody replies to texts and form fills within minutes, and running on HubSpot or HighLevel: start on the free plan, watch the message count for two weeks, then move to Core at $64/month once you clear 100 messages consistently. Reselling AI booking to contractors as a service: the Agency tier at $0.012 per message with rebilling is built for exactly that.

Losing jobs because your dispatcher rebuilds the board by hand every morning, or because technicians arrive without the equipment history: that is an FSM purchase, and a conversational agent will sit unused next to it.

Two things to confirm before you enter a card: which CRM or calendar the agent writes bookings into, and whether that appointment creates a request or a job, plus who approves it. Get both answered in writing during the trial, while cancelling still costs you nothing.

👉 [Start with CloseBot's free plan or the 7-day paid trial](https://closebot.com/plans?fpr=li87)

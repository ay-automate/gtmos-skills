# Example: Example Co marketing plan v1

> **This is an invented example.** It shows the bar for a plan made with the `gtmos-marketing-plan` skill. Example Co, its product, team, numbers, competitors and dates are made up, and it describes no real company or engagement. People appear only by role; competitors are lettered.

Use it as the "what good looks like" reference when drafting a new plan. Match its structure, depth and operational specificity, never its facts.

- **Archetype:** hybrid hardware + software (Archetype 3 in `references/client-types.md`). The monitor is the wedge; the Plus subscription is where the company means to make its money. The Shopify and Amazon side borrows from Archetype 7 (commerce), the app side from Archetype 2 (D2C subscription app).
- **Funding tier:** Tier 2, Seed close, per `references/funding-stage-unlocks.md`. A $2.7M seed closed in January 2026, the first marketing hire has started, and a small paid test budget is live. Tier 3 is a gate the plan has to earn.
- **Data mode:** written without GTM OS connected, from the team's Shopify, Stripe, Amazon, App Store Connect and Google Play exports. With GTM OS connected, each figure in §3 would also name the operation it came from (for example `money.revenue` or `journey.funnel`).
- **What makes it strong:** it names the uncomfortable number (blended LTV/CAC of 1.5) and builds the year around moving it; every conversion rate uses closed cohort windows; paid spend grows only through gates with numbers on them; every roadmap row has an owner by role; and the idea bank recounts all 139 ideas from `references/idea-cross-reference.md`, with a reason for each of the 43 skips.

---

# Example Co: Marketing Plan v1

**Prepared by:** the fCMO
**For:** the CEO, the technical co-founder and the Example Co team
**Date:** 2026-02-09
**Status:** Draft v1, for team review

## 1. Executive summary

This plan optimizes for one thing: **make each monitor we sell worth more before we pay to sell more of them.** Example Co sells a $169 home air-quality monitor and an optional Plus subscription. The hardware margin already pays back what it costs to win a buyer, but only 9.7% of buyers end up paying for Plus, so blended LTV/CAC sits at 1.5. Paid scale waits until that number clears 2.

**Three big bets, ranked by leverage:**
1. **Close the pairing gap.** In January, 71% of buyers paired their monitor with the app within 7 days; for Amazon buyers it was 58%. An unpaired monitor never sees a Plus offer, never gets a lifecycle email (Amazon buyers are invisible to us until they pair) and never turns into a review. Wi-Fi setup is 37% of support tickets. A network check before pairing, an in-box setup card and a pairing rescue flow are the cheapest growth this company will find this year.
2. **Make Plus the default, then prove it pays.** Test Plus switched on for 28 days at pairing with no card against today's opt-in 21-day trial. Raise the monthly price for new subscribers so annual becomes the obvious choice. Run an upgrade campaign at the 7,510 monitors already in homes without a paying Plus account. This is where the LTV is.
3. **Build the compounding layer under paid.** Google Shopping and Amazon carry the business today, and nothing compounds underneath them. Three SEO pillars built on the questions owners already ask (ventilation and CO2, humidity, filters), comparison pages against Competitors A, B and C, a review engine and a renter-to-landlord share loop lower CAC every month they exist.

**What twelve months looks like, plausibly:**
- 9,600 monitors sold, up from about 7,760 in the last twelve months.
- Pairing within 7 days up from 71% to 84%; share of buyers paying for Plus (closed cohorts) up from 9.7% to 15.8%.
- Plus ARR from $152K to about $183K, with annual plans rising from 58% to 66% of the mix.
- Blended CAC down from $41 to $37 for the year (about $33 in the holiday quarter); blended LTV/CAC from 1.5 to 2.2.
- Organic search sessions from 6,300 to 16,500 a month, with comparison pages ranking for competitor terms.
- A Tier 3 decision taken at month 9 on the numbers. The forecast assumes no paid scale.

**The 90-day priorities** (the rest of this doc operationalizes them):
1. Ship the Wi-Fi network check, the in-box setup card and the pairing rescue flow.
2. Launch the Plus-default test on half of new pairings.
3. Replace three subscriber counts (Stripe, App Store, Google Play) with one weekly number and one owner.
4. Rewrite the Amazon listing and both app store listings; ask for reviews after a buyer's first useful alert.
5. Publish the three comparison pages and the Pillar 1 hub with its first four spokes.
6. Hold paid at $7,200 a month, with a kill criterion per channel, until pairing reaches 78%.

## 2. Strategic frame

### What Example Co is, in one sentence
A home air-quality monitor you buy once, plus an optional Plus subscription that turns its readings into alerts, room history and filter reminders.

### The category we're claiming
Example Co competes in a defined category, home air-quality monitors, and does not need to invent one. Three competitors frame it:
- **Competitor A:** premium monitor at $229, polished hardware, every software feature free. Wins design reviews.
- **Competitor B:** $79 monitor sold mostly on Amazon, basic app, no history. Wins on price.
- **Competitor C:** a thermostat brand that added an air sensor to its thermostat. Wins on "already in the house."

Our claim is narrower: **a monitor that tells you what to do, in which room, and stays quiet otherwise.** In the seed deck's words: "A reading is trivia. A reading with an action is a habit." Against A we win on actions per room, against B on the app, against C on measuring the room you are actually in (a sensor in the hallway can't see your office).

**Market-quality gate.** The problem is medium-sized and high-frequency for part of the year: closed windows in winter, cooking, smoke days, humid summers. That puts it near the habit-forming, easy-to-churn-on-price quadrant rather than the large-and-frequent one, so the plan treats Plus retention as a first-order problem. The seasonal dip in attention is why §6 offers a pause before a cancellation.

### Who we're for (ICP, distilled)
- **Primary buyer:** homeowners and long-term renters, mostly in their thirties to fifties, who work from home part of the week and already own two or more smart-home devices. Recent movers and renovators over-index.
- **Stated problem:** "I want to know if the air in my house is OK."
- **Real problem:** they don't know what to do with a number. They want to know when to open a window, run the fan, change a filter or check the humidity, and silence the rest of the time.
- **What they're buying:** one less thing to think about at home, and proof that what they did worked.
- **Secondary (CEO-owned, kept lean):** small property managers who want humidity and condensation alerts in rental units before a damp problem becomes a repair bill.

### The business model logic
- The monitor lists at $169 and sells at an average of $152 after Amazon promotions and the welcome code, earning $49 of contribution per unit after cost of goods, shipping and fees. Plus costs $6 a month or $59 a year; 2,360 households pay for it.
- The seed deck's thesis: **the hardware pays for the customer; Plus pays for the company.** $49 of hardware margin already covers a $41 blended CAC at purchase, so every Plus subscriber and every second monitor is margin on an acquisition already paid for. Hardware is still most of today's revenue; the model is built to shift that.
- The compounding thesis: room history and filter schedules get more useful the longer they run, which raises switching cost, and multi-room homes buy a second unit (about 9% of buyers within their first three months).

### Brand voice (the non-negotiable)
From the two-page voice guide written by the CEO and the head of product:
- **Tone:** calm, practical, specific. A good building engineer explaining things to a neighbor.
- **Order:** the reading first, then the action, then (only if asked) the why.
- **YES vocabulary:** reading, room, ventilate, open a window, run the fan, filter, humidity, "worth checking," "back to normal."
- **NO vocabulary:** toxic, deadly, invisible killer, detox, "pure air," fear countdowns, and any health or medical claim. We report readings; we don't diagnose.
- **Claims rule:** every number in public copy names its source (sensor spec sheet, firmware test notes, or aggregated owner data shared with consent). Copy that implies a health outcome doesn't ship.
- **CTA rule:** one call to action per message. Seasonal urgency is fine when it's real (a smoke forecast); invented urgency is not.

## 3. Current state

### Team composition (marketing surface area)
| Person | Role | Marketing surface area |
|---|---|---|
| **The CEO** | Co-founder, CEO | Investor relations, Amazon account relationship, property-manager pilots, pricing decisions, final voice approval |
| **The technical co-founder** | Hardware and firmware lead | Sensor accuracy claims, firmware changelog, the device side of setup |
| **The head of product** | Product | App onboarding and pairing, Plus paywall, analytics events, App Store and Google Play listings |
| **Mobile engineer** | Engineering | App releases, event instrumentation, pairing code |
| **Operations and support lead** | Operations | Fulfillment, Amazon inventory, support inbox and tags, review replies |
| **The growth marketer** | Growth Marketing Manager (joined January 2026) | Paid tests (Google Ads, Meta Ads, Amazon ads), Customer.io flows, Shopify store, the weekly numbers |
| **The fCMO** | Fractional, two days a week | Strategy and sequencing, SEO and content direction, test design, this plan |

The growth marketer is the first marketing hire, π-shaped (deep in paid acquisition and in lifecycle email) and titled Manager. The gap is **content**: nobody owns the trust engine day to day. Until the Tier 3 gate, the fCMO directs and a freelance writer executes; a content marketing manager is the next hire if the gate opens (§10).

### Marketing budget (current)
- **Paid acquisition:** $7,200/mo (February 2026 run-rate), live for five weeks since the seed closed. Google Ads (Shopping and Search) $3,200, Meta Ads $2,400, Amazon Sponsored Products $1,600.
- **Tooling stack:** about $1,340/mo. Shopify plan and apps (including the review app), Customer.io, an SEO tool, one HubSpot seat for property-manager leads, misc SaaS. Google Analytics is free.
- **Retainers and headcount:** fCMO $5,800/mo; freelance writer $1,100/mo (four articles); the growth marketer $9,400/mo fully loaded.
- **Total:** $24,840/mo, about $298K a year.
- **Blended CAC:** $24,840 ÷ 613 monitor buyers in January = **$41**. Paid-only CAC would read $11.75 and mislead everyone; the blended figure includes the salary, the fCMO, the writer and the tools (`references/budget-planning.md`).
- **Spend as % of revenue:** $298K against $1.31M trailing-twelve-month revenue = 22.8%, inside the standard-growth band.

**Funding tier:** Tier 2, Seed close. The 90-day plan may use the paid test budget but cannot assume paid scale. Tier 3 opens only through the gate in §10.

### Phase of SaaS growth
Plus ARR is $152K, which puts the recurring line in Phase 3, the acceleration phase in `references/growth-patterns.md`. But Plus was only about a tenth of last year's $1.31M revenue; the rest ($1.18M) was one-time hardware. The binding constraint is converting owners into subscribers, not traffic. Section 10 treats hardware as linear with seasonal steps and Plus as the line the plan is trying to bend.

### What's already done (acknowledge, then build on)
| Asset | Status | Marketing leverage |
|---|---|---|
| Pre-order launch (September 2024) | 1,240 pre-orders from the site | Most engaged segment of the email list; first to ask for a referral program |
| 9,870 monitors shipped | Installed base | 7,510 sit in homes without a paying Plus account: the cheapest Plus growth available |
| Amazon listing and store reviews | 4.3 stars from 1,170 Amazon ratings (39% of January units); 640 store reviews at 4.6 | Amazon is a discovery engine of its own, and its reviews name Wi-Fi setup as the top complaint; store reviews are not yet used in ads or on Amazon |
| Last August's smoke week | Sold out for 13 days; site traffic 6× normal | Demand is seasonal and predictable; the ops lead estimates about 520 lost orders |
| Customer.io wired to Shopify and the app's pairing event | Live | Post-purchase and Plus trial flows already send |
| Room report (shareable PDF from the app) | Shipped in November; shared 1,960 times | Seed of a share loop, especially renters to landlords |
| Property-manager pilots | 2 managers, 78 units (47 and 31) | Reference cases for the secondary ICP |
| Blog | 22 posts, 6,300 organic sessions/mo | One post ("CO2 in a home office") brings 41% of organic traffic |

### What's in-flight (drafted but not shipped)
| Item | Status | Blocker |
|---|---|---|
| Pairing redesign with a Wi-Fi network check | Designed; three weeks of engineering | Competes with the spring firmware release for the mobile engineer |
| Plus-default test spec | Drafted by the head of product | CEO decision on the revenue risk of a card-free start |
| Amazon listing rewrite | Copy drafted | New photos showing the app next to the device |
| Comparison pages (vs A, B, C) | Two of three drafted | Claims check on Competitor C's published sensor specs |
| Property-manager one-pager | Draft | No volume price for larger portfolios |

### What's stuck (and needs to unstick this quarter)
| Issue | Cost of inaction | Action |
|---|---|---|
| Three subscriber counts (Stripe, App Store, Google Play) | Churn, LTV and investor updates disagree with each other | Weekly reconciled count owned by the head of product, from week 2 |
| Amazon buyers are invisible until they pair | 241 January buyers reachable only through the box | In-box setup card with a QR code to pairing; marketplace insert rules checked first |
| Wi-Fi setup is 37% of 380 monthly tickets | Lost pairings, support cost, one-star reviews | Network check before pairing (§5) |
| Blog posts don't link to product pages | Organic visitors rarely reach the store | Internal links and a product block on every post, weeks 1–2 |
| Meta purchase tracking undercounts iPhone buyers | Noisy paid reads; we may kill a channel that works | Server-side purchase events from Shopify before any budget change |

### Audit rubric snapshot
Scored from materials (no formal audit run), using `references/current-state-rubric.md`. The CEO can push back on any score where the team has better data.

| # | Section | Score | Note |
|---|---|---|---|
| 1 | Positioning | **3** | "Tells you what to do" is clear internally; the site still leads with sensor specs. |
| 2 | Customer research | **3** | 412 survey responses and tagged support tickets, not yet turned into copy. |
| 3 | Homepage | **3** | Clean, fast, product-first. No answer to "why not Competitor C's thermostat?" |
| 4 | Sales / product pages | **4** | Specs, reviews and photos are strong; store conversion (0.89%) is held back by traffic mix more than by the page. |
| 5 | Conversion pages | **2** | No multi-room page, landlord page or accuracy page. |
| 6 | Competitor comparison | **1** | Two drafts, nothing live, on the highest-intent searches in the category. |
| 7 | Resources / content | **2** | 22 posts, one doing most of the work, no pillar structure. |
| 8 | Onboarding | **2** | 22% of first pairing attempts fail; Amazon buyers pair at 58%. |
| 9 | Email lifecycle | **3** | Post-purchase and trial flows live. No rescue, offline, win-back or upgrade flows. |
| 10 | Sales material | **1** | Property-manager one-pager in draft; no case studies. |
| 11 | Messaging | **3** | The voice guide is good but applied unevenly (the Amazon copy reads like a spec sheet). |
| 12 | Pricing | **2** | Never tested. $169 list against a $152 average is discount leakage nobody owns. |
| 13 | CRO | **2** | No test history on the store or the paywall. |
| 14 | GTM / launches | **2** | The pre-order launch went well; nothing since, and no seasonal launch calendar. |
| 15 | Ads | **3** | Three channels live with conversion tracking, five weeks of data. |
| 16 | SEO | **2** | 6,300 organic sessions/mo, mostly from one post. Keyword research done for this plan. |
| 17 | Internationalization | **1** | Ships to Canada with US units and prices. Q4+ at the earliest. |

**Total: 39 / 85 (46%).** The shape is "strong recent revenue, weak compounding": product pages, ads and basic lifecycle carry the business, while comparison, content, SEO and sales material are thin, and the onboarding gate leaks Plus revenue before lifecycle can help. Activation (§5) and Acquisition (§4) get the most moves for that reason.

## 4. Acquisition

### Current state
January: 613 monitors sold, 372 on Shopify (61%) and 241 on Amazon (39%). The site had 41,800 sessions (19,600 paid, 7,700 direct, 6,300 organic search, 4,500 social and referral, 3,700 email) and converted at 0.89%. Five weeks of paid data: Google Shopping returns an order for about $26, Meta for about $64, and Amazon Sponsored Products runs at a 22% ad cost of sales. Too early to scale anything; early enough to see that Shopping and Amazon carry purchase intent and Meta needs creative work.

### The plan
1. **SEO and content (the primary compounding investment).** Keyword research for this plan found 180 tier-1 terms in three clusters, mostly low difficulty because Competitors A and B publish little. Three pillars, each a hub with spokes: **Pillar 1, ventilation and CO2 at home** (home offices, kitchens, closed rooms in winter); **Pillar 2, humidity and condensation** (basements, bathrooms, rentals); **Pillar 3, filters and HVAC upkeep** (when to change, what filter ratings mean). A smoke-day hub goes live before July. Owner: the fCMO with the freelance writer; the technical co-founder checks every number.
2. **Comparison pages.** "Example Co vs Competitor A," "vs B," "vs C," plus "best air-quality monitor for a home office" and "for a rental." Spec tables sourced from public spec sheets and one honest line on where the competitor is better. These are the highest-intent searches in the category and the pages AI answer engines quote. Owner: the fCMO.
3. **Amazon as a search engine.** Rewrite the title, bullets and A+ content to show the app next to the device (shoppers can't see what Plus does today). Request reviews through Amazon's own button. Sponsored Products defends brand terms and targets Competitor B's listings with the alerts-and-history angle. Kill criterion: ad cost of sales above 31% for four weeks at full budget cuts it to brand defense only. Owner: the growth marketer with the ops lead.
4. **The paid test layer (Tier 2, live).** Google Shopping is the workhorse; Meta is the creative lab (short videos of a reading falling after a window opens). Judge each channel on blended contribution per order, not platform-reported return. Kill criterion for Meta: cost per order above $71 for three weeks at $2,100+ of spend means pause and recut creative. Paid rises to $9,300/mo in Q2 only if pairing reaches 78%; before that, more spend buys more monitors that never pair.
5. **A seasonal demand calendar.** Spring filter season (March to April), smoke season (July to September), closed-window winter (November to February). Each gets an inventory buffer agreed with the ops lead six weeks ahead, a landing page, a list email and a paid boost. Last August's 13-day stockout cost an estimated 520 orders.
6. **App stores as discovery (cross-ref §5).** People who don't own a monitor find the app and can do nothing with it. In Q2, add a demo mode (a sample home's readings) with a "get the monitor" link.
7. **Property managers (CEO-owned, kept lean).** Marketing supports with a one-pager, two pilot case studies once the pilots reach six months, a landlord page and the room-report loop (§7). The CEO posts on LinkedIn weekly for this audience. No paid spend here this year.
8. **Earned media on seasonal hooks.** The CEO answers journalist queries on smoke days and winter ventilation. From Q2, an aggregated, consented data story ("how CO2 moves through a work-from-home day") gives reporters something no competitor has. No paid PR.

### 90-day acquisition moves
- **Weeks 1–2:** internal links on all 22 posts, comparison drafts finished, Amazon rewrite approved, server-side purchase events for Meta. **Weeks 3–4:** comparison pages live, Amazon listing live with new photos, seasonal calendar and inventory dates agreed.
- **Weeks 5–8:** Pillar 1 hub and first four spokes live, Pillar 3 hub early for spring filter season, Meta creative round two. **Weeks 9–12:** Pillar 2 hub live, smoke-day hub drafted, paid read for the Q2 budget decision.

### 12-month acquisition outlook
- **Q1:** comparison pages and Pillar 1 live; paid held at $7,200/mo; organic at 7,800 sessions/mo. **Q2:** all three pillars and the smoke hub live; paid at $9,300/mo if pairing is at 78%; organic at 10,500/mo.
- **Q3:** smoke season without a stockout; video tests with a fractional designer; paid at $11,600/mo; organic at 13,600/mo. **Q4:** holiday and winter push; paid at $15,340/mo (more only if the Tier 3 gate opened); about 44 new articles across the year; organic at 16,500/mo.

### Skills + tools
- **Skills:** `gtmos-seo-keyword-research`, `gtmos-seo-keyword-clusters`, `gtmos-seo-content-brief`, `gtmos-seo-audit`, `gtmos-seo-schema`, `gtmos-seo-geo`, `gtmos-seo-competitor-pages`, `gtmos-research-competitor`, `gtmos-content-strategy`, `gtmos-content-claims-gate`, `gtmos-ads-campaigns`, `gtmos-ads-creative`, `gtmos-analytics-tracking`, `gtmos-marketing-launch`
- **MCPs / APIs:** Shopify, Google Ads, Meta Ads, Amazon Seller Central (ads and review requests), Google Analytics, Google Search Console, the SEO tool's API, App Store Connect, Google Play Console

## 5. Activation

### Current state
Two activations, in order: **pairing** (the monitor joins the app) and **Plus** (a trial becomes a paid plan). The December cohort is the most recent with every window closed:

| Step | December cohort | Rate |
|---|---|---|
| Monitors sold | 1,094 (703 Shopify, 391 Amazon) | |
| Paired within 7 days | 700 | 64% of buyers |
| Started the 21-day Plus trial | 322 | 46% of paired |
| Paid after the trial | 106 | 33% of trials |
| **Buyer → paid Plus** | | **9.7%** |

December pairs low because gifts sit in boxes. January is the cleaner pairing read: 71% overall, 79% for Shopify buyers, 58% for Amazon buyers. January's trial-to-paid rate is **pending**: trials for buyers after mid-January are still open, so they stay out of the denominator instead of counting as failures. Where pairing breaks: 22% of first attempts fail, mostly on 5 GHz-only or mesh networks, and 40% of those people don't try again that week.

### The plan
1. **Wi-Fi network check before pairing (bedrock fix).** The app checks the phone's network before setup starts and walks people through the fix on one screen. Target: first-try pairing success from 78% to 91%. Owner: the head of product and the mobile engineer.
2. **In-box setup card.** A card on top of the device with a QR code to setup and one line on what the first week will show. For Amazon buyers it is the only channel we have, so the ops lead confirms marketplace insert rules before print (no review requests, no off-platform discount).
3. **Pairing rescue flow.** Shopify buyers who haven't paired by Day 3 get a short setup video and an offer of a live setup chat with support; a second email goes on Day 6. Amazon buyers who pair late get the same help in the app. Owner: the growth marketer in Customer.io.
4. **The Plus-default test.** Control: today's opt-in 21-day trial with a card. Variant: Plus on for 28 days at pairing, no card, dropping to the free tier unless they subscribe, with reminders on Day 21 and Day 26. Half of new pairings get each arm. Primary metric: buyer → paid Plus at Day 40 after pairing, closed windows only; guardrails are refunds and app store rating. Kill criterion: if the variant is not at least 1.3× the control across the first three closed weekly cohorts, stop and test a shorter card-free window. The week-12 read covers only cohorts whose windows have closed; the full read lands in Q2. Owner: the head of product; analysis by the fCMO.
5. **A first-week value moment.** Activation means **paired, one room named and one alert accepted within 7 days**. Then make the first alert pay off: when a user opens a window after a CO2 nudge, the app shows the result ("CO2 down from 1,400 to 650 ppm in 22 minutes"). That screen is also the review ask and the share moment (§7).
6. **App store listings (cross-ref §4).** Both listings rewritten in voice, readings first and then actions; screenshots show the action screen, not the dashboard.

### 90-day activation moves
- **Weeks 1–2:** pairing events checked end to end, network check built, setup card designed, test spec approved. **Weeks 3–4:** network check shipped, rescue flow live, setup card in new stock, Plus-default test live.
- **Weeks 5–8:** first-week result screen shipped, app store listings rewritten. **Weeks 9–12:** pairing read against the 78% target, first closed-cohort read of the test, Q2 test chosen.

### 12-month activation outlook
- **Q1:** pairing at 78%, first-try success at 91%, test running with a first read. **Q2:** test winner shipped to everyone; demo mode live; pairing at 82%; buyer → paid Plus at 12.7%.
- **Q3:** onboarding forks by source (Shopify, Amazon, referral, gift); pairing at 84%; buyer → paid at 14.1%. **Q4:** gift flow (Plus starts at pairing, not at purchase); buyer → paid at 15.8%.

### Skills + tools
- **Skills:** `onboarding` (upstream marketingskills), `signup` (upstream marketingskills), `paywalls` (upstream marketingskills), `gtmos-marketing-cro`, `gtmos-analytics-experiments`, `gtmos-analytics-tracking`, `gtmos-lifecycle-email`, `gtmos-content-copywriting`
- **MCPs / APIs:** Customer.io, Shopify (orders and buyers), App Store Connect, Google Play Console, Stripe (trial and plan state), the app's event stream in Google Analytics

## 6. Retention

### Current state
2,360 paying Plus subscribers after de-duplication: 1,290 billed through Stripe, 815 through the App Store and 255 through Google Play; 58% are on annual plans. Monthly-plan churn is **6.8% a month** (it read 8.1% before duplicates were removed; see §11). First-year annual renewals so far: **63%**. Blended 12-month logo retention: **52%**; revenue retention: **56%**.

The leading signal is hardware, not email: 11% of paired monitors go offline for more than ten days in their first three months (unplugged, moved, new router), and subscribers with an offline monitor churn at about three times the rate of the rest.

### The plan
1. **Offline monitor rescue (#46).** After 72 hours offline, a push and an email: "Your monitor in the office is offline. Here's how to reconnect." Kill criterion: if fewer than one in five offline monitors are back within a week after six weeks of sends, rewrite the flow.
2. **Filter reminders as the habit.** Subscribers with a filter reminder churn at about half the rate of those without. Move filter setup into the first week of Plus (after the first alert) and send the first reminder with a one-tap "done."
3. **Monthly home air digest.** One email a month to every paired owner, Plus or free: each room's month in one line plus one suggested action. Free users see what Plus would have flagged, which makes it an upgrade path too.
4. **Cancellation flow with a pause (#94).** Ask why, then offer a pause of one to three months (many owners only care in winter and smoke season). Saves and reasons tracked weekly.
5. **Seasonal win-back (#52).** Churned subscribers get one email before smoke season and one before winter, each tied to something their own monitor recorded since they left.
6. **Annual default (cross-ref §8).** Annual plans renew at 63% while monthly plans lose 6.8% a month; moving the default moves retention.
7. **One subscriber count.** The head of product owns a weekly reconciled count across Stripe, the App Store and Google Play. Until it exists, every retention number here carries a footnote.

### 90-day retention moves
- **Weeks 1–2:** weekly reconciled count live; offline detection event confirmed in the app. **Weeks 3–4:** offline rescue flow live.
- **Weeks 5–8:** filter setup moved into the first Plus week; cancellation flow with pause shipped. **Weeks 9–12:** first monthly digest sent; smoke-season win-back drafted.

### 12-month retention outlook
- **Q1:** offline rescue and pause live; churn measured weekly from one count. **Q2:** digest monthly; win-back before smoke season; monthly churn at 6.1%.
- **Q3:** cohort views by source and by test arm; monthly churn at 5.7%. **Q4:** winter win-back; monthly churn at 5.2%; 12-month logo retention trending toward 59%.

### Skills + tools
- **Skills:** `gtmos-lifecycle-email`, `gtmos-lifecycle-churn`, `gtmos-analytics-experiments`, `gtmos-content-copywriting`, `paywalls` (upstream marketingskills)
- **MCPs / APIs:** Customer.io (flows and push), Stripe, App Store Connect, Google Play Console, the app's device-status events, Google Analytics

## 7. Referral

### Current state
No program, but the signals are there: 21% of survey respondents first heard of Example Co from a friend or family member, about 9% of buyers buy a second monitor within three months, and room reports have been shared 1,960 times since November. One in six renters in the survey has shown a room report to their landlord.

### The plan
1. **Two-sided referral (#137), Q1.** Owners share a link from the app; the friend gets $22 off a monitor, the owner gets two free months of Plus (or store credit). Built with a Shopify referral app, tracked in Shopify and Customer.io. Target: 4% of orders by end of Q2, 7% by end of Q4. Kill criterion: under 2% after three months means testing the reward before dropping the channel.
2. **Room report as a share loop (#93), Q2.** The PDF becomes a share link with a "measured with Example Co" footer and a landlord-friendly summary. Renters send it to landlords; some landlords become property-manager leads for the CEO.
3. **Ask at the result moment.** The "your action worked" screen (§5) carries one line: share the result or the referral link. Never before the first useful alert.
4. **Affiliate program (#62), Q2.** For home-improvement and smart-home writers who already review monitors: 8% commission, claims guidelines in the agreement, no paid endorsements.
5. **Holiday gifting, Q4.** A gift checkout with a note that starts the recipient's Plus clock at pairing, not purchase, so a gift's trial never expires in a box.

### 90-day referral moves
- **Weeks 1–4:** reward decided, referral app configured, share entry point placed on the result screen. **Weeks 5–8:** referral live for all paired owners; first attributed orders checked against Shopify.
- **Weeks 9–12:** room report share link scoped; affiliate terms drafted.

### 12-month referral outlook
- **Q1:** two-sided referral live. **Q2:** 4% of orders from referral; share link and affiliate program live.
- **Q3:** landlord leads from shared reports routed to the CEO's HubSpot pipeline. **Q4:** gift flow live; 7% of orders from referral.

### Skills + tools
- **Skills:** `referrals` (upstream marketingskills), `gtmos-lifecycle-email`, `gtmos-content-copywriting`, `gtmos-content-social`
- **MCPs / APIs:** Shopify (referral app, discount codes), Customer.io, Stripe (Plus credits), HubSpot (landlord leads)

## 8. Revenue

### Current state
| Product | Price | Volume signal |
|---|---|---|
| Example Co Monitor | $169 list, $152 average | 613 units in January, 1,094 in December; $49 contribution per unit |
| Two-pack | $299 | The only multi-room option today |
| Example Co Plus | $6/mo or $59/yr | 2,360 paying, 58% annual; MRR $12,676 |
| Property-manager pilot | $129 per unit + $33 per unit per year | 2 managers, 78 units |

Trailing twelve months: **$1.31M revenue**, of which hardware $1.18M and Plus $0.13M. Plus ARR today: **$152K**.

### The plan
1. **Pricing audit.** The $17 gap between list and average is Amazon promotions stacking with the welcome code. Decide who owns discounts and set a floor.
2. **Monthly to $7 for new subscribers; annual stays $59.** Annual then works out to $4.92 a month against $7, and the upgrade screen shows annual first. Target: annual share from 58% to 66%. Existing monthly subscribers keep $6.
3. **The Plus-default test (§5).** The largest revenue move in the plan. One added guardrail: if refunds plus chargebacks from the variant exceed 6% of its paid conversions, pause it.
4. **Installed-base upgrade campaign.** 7,510 monitors without paid Plus, segmented by whether the monitor is online, offered whichever Plus start wins the test. Target: 9% upgrade over the year, about 676 subscribers.
5. **Multi-room bundles.** A three-pack at $419 and an in-app prompt when someone moves the monitor between rooms (the app sees room renames). Target: second-unit attach from about 9% to 14%.
6. **Filter reorder test (Q3).** Filter reminders link to filters on the Shopify store. Margin per order is measured before it enters any LTV math.
7. **Property-manager pricing (CEO-owned).** A volume price for larger portfolios and a one-year term. Target: six paying managers, about 420 units, by end of Q4.

### Unit economics
| Metric | Value | Note |
|---|---|---|
| ARPC (avg monthly revenue per Plus subscriber) | $5.37 | MRR $12,676 ÷ 2,360, all three billing sources |
| Hardware contribution per unit | $49 | $152 average price less cost of goods, shipping, payment and marketplace fees |
| Blended CAC (per monitor buyer) | $41 | January: $24,840 ÷ 613 |
| Annual retention rate (Plus) | 52% | 12-month logo retention, monthly and annual plans blended |
| Plus LTV (rough) | $134 | $5.37 × 12 ÷ 0.48 |
| Buyer → paid Plus | 9.7% | December cohort, closed windows |
| Blended LTV per monitor buyer | $62 | $49 + 9.7% × $134 |
| LTV / CAC | 1.5 | Below the benchmark of 3. This is the number the plan moves. |

Year-end targets: ARPC about $5.60 (new subscribers on the $7 / $59 mix), annual retention 59% (Plus LTV about $164), second-unit attach 14% (hardware contribution about $56 per buyer), buyer → paid 15.8%. That is about $82 of blended LTV per buyer and, on the year's $37 CAC, an LTV/CAC of **2.2**. Still under 3: the path to 3 runs through filter revenue and property managers in year two.

### 90-day revenue moves
- **Weeks 1–2:** pricing audit; discount owner and floor decided. **Weeks 3–4:** Plus-default test live with the revenue guardrail.
- **Weeks 5–8:** monthly price change for new subscribers; annual-first upgrade screen. **Weeks 9–12:** upgrade campaign, first segment (online monitors); three-pack page built.

### 12-month revenue outlook
- **Q1:** pricing audit closed; price change shipped; upgrade campaign started. **Q2:** test winner in production; three-pack live; annual share at 61%.
- **Q3:** filter reorder test; property-manager volume price set; annual share at 64%. **Q4:** holiday bundles with Plus; six paying property managers; annual share at 66%.

### Skills + tools
- **Skills:** `pricing` (upstream marketingskills), `paywalls` (upstream marketingskills), `gtmos-revops-lifecycle`, `gtmos-sales-enablement`, `gtmos-analytics-experiments`
- **MCPs / APIs:** Stripe (plans, prices, credits), Shopify (bundles, discounts), App Store Connect and Google Play Console (in-app prices), HubSpot (property-manager pipeline)

## 9. 90-day roadmap

Every row has an AARRR stage and an owner by role.

### Weeks 1–2: Unblock
| Move | Stage | Owner |
|---|---|---|
| Pairing events checked end to end; Wi-Fi network check built | Activation | Head of product + mobile engineer |
| Weekly reconciled subscriber count | Retention + Revenue | Head of product |
| Plus-default test spec approved | Activation + Revenue | CEO (decision), head of product |
| Internal links and product blocks on all 22 posts | Acquisition | fCMO + freelance writer |
| Server-side purchase events for Meta | Acquisition | Growth marketer |
| Amazon listing rewrite approved | Acquisition | Growth marketer + ops lead; CEO approves voice |
| Pricing audit and discount floor | Revenue | CEO + fCMO |

### Weeks 3–4: Foundation
| Move | Stage | Owner |
|---|---|---|
| Network check shipped; pairing rescue flow live | Activation | Mobile engineer; growth marketer |
| Setup card in new stock (marketplace insert rules checked first) | Activation | Ops lead + fCMO |
| Plus-default test live | Activation + Revenue | Head of product |
| Comparison pages live (vs A, B, C) | Acquisition | fCMO; claims check by the technical co-founder |
| Amazon listing live with app photos | Acquisition | Growth marketer + ops lead |
| Offline rescue flow live | Retention | Growth marketer |
| Seasonal calendar and inventory dates agreed | Acquisition | Ops lead + growth marketer |
| Referral reward decided, referral app configured | Referral | Growth marketer + CEO |

### Weeks 5–8: Velocity
| Move | Stage | Owner |
|---|---|---|
| Pillar 1 hub + first four spokes; Pillar 3 hub for filter season | Acquisition | fCMO + freelance writer |
| Meta creative round two | Acquisition | Growth marketer |
| First-week result screen shipped | Activation | Head of product |
| App store listings rewritten | Activation | Head of product + fCMO |
| Filter setup in the first Plus week; cancellation flow with pause | Retention | Head of product + growth marketer |
| Monthly price change; annual-first upgrade screen | Revenue | Head of product; CEO approves |
| Referral live for all paired owners | Referral | Growth marketer |

### Weeks 9–12: Compound
| Move | Stage | Owner |
|---|---|---|
| Pillar 2 hub live; smoke-day hub drafted | Acquisition | fCMO + freelance writer |
| Paid read and Q2 budget decision | Acquisition | Growth marketer + fCMO; CEO decides |
| Pairing read; first closed-cohort read of the Plus-default test | Activation + Revenue | Head of product; fCMO |
| First monthly home air digest | Retention | Growth marketer |
| Upgrade campaign, first segment; three-pack page | Revenue | Growth marketer |
| Room report share link and affiliate terms scoped | Referral | Head of product + fCMO |
| 90-day review and Q2 recalibration | Cross-cutting | fCMO + CEO |

## 10. 12-month outlook

### Framing
- **Budget method: Method 1, revenue-based** (`references/budget-planning.md`). The company has a measured blended CAC ($41 in January) and a fresh seed, so the question is what a sensible spend buys. Posture: 27.1% of trailing revenue, a little above the standard-growth band because the round just closed.
- **Core budget:** $355,200 for the year: Q1 $74,520, Q2 $80,820, Q3 $94,320, Q4 $105,540. Paid inside it: $7,200, $9,300, $11,600 and $15,340 a month by quarter. A fractional designer ($2,200/mo) joins in Q3.
- **Experimental buffer:** 15%, $53,280, for channel tests (video, a reseller pilot, filter reorder). **Total: $408,480.**
- **What it buys:** at a year-average blended CAC of $37, the core budget buys 9,600 monitor buyers (1,850, 2,210, 2,370 and 3,170 by quarter). Hardware revenue: about $1.46M at the $152 average price.
- **Plus ARR at year end:** the starting $152K keeps 56% ($85K). New subscribers: 1,300 from new buyers (about 13.5% across the year as buyer → paid climbs from 9.7% to 15.8%) plus 676 installed-base upgrades, so 1,976. Each adds about $49.73 of year-end ARR ($5.60 × 12 × 74% retention, since most join mid-year), $98K in all, for **about $183K**.
- **Growth pattern:** linear hardware with seasonal steps (smoke season, holidays). Plus grows linearly unless the Plus-default test produces a step; the forecast does not assume one. The 3-3-2-2-2 path in `references/growth-patterns.md` starts past $1M ARR and after a Series A, so it does not apply this year.
- **Reality check:** the annual numbers are a direction of travel, not a promise. The quarterly review is where the plan adjusts.

**The Tier 3 gate (month 9).** Paid moves into the Tier 3 range only if all three hold for two consecutive months: blended LTV/CAC at 2.0 or better, pairing within 7 days at 82% or better, and Google or Meta holding cost per order within target at the Q3 budget. If the gate opens, Q4 paid rises from the buffer and a board-approved top-up; if not, Q4 runs as written.

### Q1: Months 1–3 (Feb–Apr 2026)
- **Funding state:** Tier 2, Seed close. Paid $7,200/mo.
- **Focus:** Unblock pairing, start the Plus-default test, stake the comparison and Pillar 1 ground.
- **Outcomes by end of Q1:**
  - Network check, setup card and pairing rescue live
  - Plus-default test running, first closed-cohort read done
  - One weekly subscriber count with an owner
  - Comparison pages, the Pillar 1 hub with four spokes, rewritten Amazon and app store listings, and two-sided referral live
- **KPI targets:** pairing within 7 days 78% (from 71%); first-try pairing success 91%; organic sessions 7,800/mo; blended CAC about $40; Amazon rating 4.4.
- **Channel/Product/Market S-curve position:** Google Shopping and Amazon are the current channel curve, still rising; SEO is the next one, staged now. Plus alerts are the current product curve; multi-room is staged. Homeowners now; property managers in pilot.

### Q2: Months 4–6 (May–Jul 2026)
- **Funding state:** Tier 2. Paid $9,300/mo, only if Q1 pairing reached 78%.
- **Focus:** Ship the test winner and get ahead of smoke season.
- **Outcomes by end of Q2:**
  - Plus-default winner in production for all new pairings
  - Pillars 2 and 3 complete; smoke-day hub live before July
  - App demo mode for non-owners; monthly digest, pause option and seasonal win-back running
  - Room report share link, affiliate program and three-pack live
- **KPI targets:** buyer → paid Plus 12.7%; pairing 82%; annual share of new plans 61%; organic sessions 10,500/mo; referral 4% of orders; blended CAC at or below $37.
- **Channel/Product/Market S-curve position:** SEO starts to compound on the comparison pages while paid is still the main curve. The Plus default changes the slope of the Plus curve. The renter-to-landlord loop seeds the property-manager curve.

### Q3: Months 7–9 (Aug–Oct 2026)
- **Funding state:** Tier 2 with a fractional designer. Tier 3 gate review at month 9.
- **Focus:** Smoke season without a stockout; video and reseller tests from the buffer.
- **Outcomes by end of Q3:**
  - Smoke season served from planned inventory
  - Video creative and YouTube tests live
  - HVAC contractor reseller pilot running with three contractors
  - Filter reorder test read, property-manager volume price set, Tier 3 gate decided on the numbers
- **KPI targets:** buyer → paid Plus 14.1%; pairing 84%; monthly Plus churn 5.7%; organic sessions 13,600/mo; blended CAC about $40 (smoke season pulls in more paid traffic).
- **Channel/Product/Market S-curve position:** Paid near its efficient ceiling at the Tier 2 budget; SEO is a real second curve. Next curves staged: resellers (channel) and property managers (market).

### Q4: Months 10–12 (Nov–Jan)
- **Funding state:** Tier 2, or Tier 3 if the gate opened. Paid $15,340/mo as written.
- **Focus:** Holidays and winter: the gift flow and the year-end numbers.
- **Outcomes by end of Q4:**
  - Gift flow live (Plus starts at pairing) and holiday bundles with Plus
  - Winter win-back sent; about 44 new articles live across the year
  - Six paying property managers, about 420 units
  - Year-two plan drafted, including the content hire decision
- **KPI targets:** buyer → paid Plus 15.8%; annual share 66%; monthly Plus churn 5.2%; blended CAC at or below $33 for the quarter; blended LTV/CAC 2.2 on the full-year CAC; referral 7% of orders.
- **Channel/Product/Market S-curve position:** The hardware curve steps up on the holidays; the Plus curve is set by the default and the annual mix; property managers are the next curve to fund in year two.

## 11. Marketing operations stack

### The thesis
Example Co has six people and a fractional CMO, and the plan above would normally take a much larger marketing team. It is executable because each move maps to (a) a skill that encodes the workflow and (b) a connection to the system where the work happens (Shopify, Stripe, Customer.io, the ad platforms, the app stores), so the growth marketer and the fCMO orchestrate and review instead of hand-building every flow and report. The fCMO keeps the shared context current (voice guide, claims sources, test log) and hands work to people only where a person does it better. With GTM OS connected, the same tables would also name the engine behind each move, here mainly SEO & GEO and Performance Ads (see `gtmos-engine-catalog`).

### Skills mapped to AARRR stages
| Stage | Primary skills | Supporting skills |
|---|---|---|
| **Acquisition** | `gtmos-seo-keyword-research`, `gtmos-seo-content-brief`, `gtmos-seo-competitor-pages`, `gtmos-ads-campaigns`, `gtmos-ads-creative` | `gtmos-seo-audit`, `gtmos-seo-schema`, `gtmos-seo-geo`, `gtmos-content-strategy`, `gtmos-research-competitor`, `gtmos-marketing-launch` |
| **Activation** | `onboarding` (upstream marketingskills), `paywalls` (upstream marketingskills), `gtmos-marketing-cro` | `signup` (upstream marketingskills), `gtmos-analytics-experiments`, `gtmos-analytics-tracking`, `gtmos-content-copywriting` |
| **Retention** | `gtmos-lifecycle-email`, `gtmos-lifecycle-churn` | `gtmos-analytics-experiments`, `gtmos-content-copywriting` |
| **Referral** | `referrals` (upstream marketingskills) | `gtmos-lifecycle-email`, `gtmos-content-social` |
| **Revenue** | `pricing` (upstream marketingskills), `gtmos-revops-lifecycle` | `gtmos-sales-enablement`, `gtmos-analytics-experiments` |
| **Cross-cutting** | `gtmos-marketing-positioning`, `gtmos-content-claims-gate`, `gtmos-research-customer` | `marketing-ideas` (upstream marketingskills), `gtmos-content-brand-voice` |

### MCPs / APIs mapped to stages
| Stage | Existing connections at Example Co | fCMO tooling layer |
|---|---|---|
| **Acquisition** | Shopify, Google Ads, Meta Ads, Amazon Seller Central, Google Analytics | Google Search Console, the SEO tool's API, Shopify and ad-platform connections for the weekly read |
| **Activation + Retention** | App Store Connect, Google Play Console, Customer.io, Stripe, app events | Customer.io and Stripe connections for flow drafts and test reads; the reconciled subscriber table |
| **Referral** | Shopify referral app, Customer.io | Shopify connection for attributed orders |
| **Revenue** | Stripe, Shopify, App Store Connect, Google Play Console, HubSpot | Stripe and Shopify connections for the unit economics |
| **Cross-cutting** | Shared drive (voice guide, calibration notes, survey) | Plan repo, test log, claims source list |

### A concrete example
In the week before this plan, the growth marketer and the fCMO joined the Stripe, App Store and Google Play subscriber exports into one table in a single working session, using the Stripe connection and the two store exports. The join found 140 subscribers counted twice (people who had moved from in-app billing to web billing). Monthly-plan churn fell from 8.1% to 6.8% once they were removed, and the investor update was corrected before it went out. Neither of them wrote code. The same pull, join and check now runs weekly and feeds the north star in §13.

### Capability unlocks by funding stage
| Stage | Headcount | Tooling | Channels live |
|---|---|---|---|
| **Tier 2, Seed close (now)** | Six people including the growth marketer; fCMO; freelance writer | Current stack + skill library + connections | Organic, Amazon, Google Ads and Meta Ads at $7,200/mo, lifecycle, referral |
| **Tier 2, Q3** | + fractional designer | + creative production tools | + video and YouTube tests, reseller pilot from the buffer |
| **Tier 3, Seed deployment (gate at month 9)** | + content marketing manager | + product analytics upgrade | Paid in the Tier 3 range across Google, Meta and Amazon; property-manager program |
| **Tier 4, Series A (beyond this plan)** | + performance lead; fCMO moves to advisor | + attribution tooling | International (Canada first), brand campaigns |

### Team and agency model (RACI)
| Function | Owned by (internal strategic role) | Executed by (IC / contractor / agency) |
|---|---|---|
| Growth marketing (demand engine) | The growth marketer | The growth marketer; Amazon ads may move to a small marketplace agency at Tier 3 |
| Product marketing (story engine) | The fCMO, with the head of product | The fCMO; the head of product for in-app copy |
| Content marketing (trust engine) | The fCMO for now: this is the missing owner. If the Tier 3 gate opens, the first Q4 move is hiring a content marketing manager (Manager title, not Head of) | Freelance writer; the technical co-founder checks every number |

## 12. Tactical idea bank

The `marketing-ideas` (upstream marketingskills) skill catalogs 139 tactics. `references/idea-cross-reference.md` maps them to 143 rows, because four ideas serve two stages (#79, #91, #114, #117). Sections 4–8 prescribe what we are doing; this section maps what is possible, with Example Co's status for every row. Ideas that share a status and a note are grouped on one row.

### Status legend
**Now (Q1):** in the 90-day plan or alongside it without new capacity. **Q2:** layered in once the pairing and tracking foundations are in. **Q3+:** needs the designer, the buffer or proof from an earlier move. **Q4+:** long-game, the holidays or year two. **Skip:** doesn't fit the product, the voice or a six-person team (reason given).

### 12.1 Acquisition ideas
| # | Idea | Status | Example Co note |
|---|---|---|---|
| 1, 2, 7 | Easy Keyword Ranking, SEO Audit, Internal Linking | Now | 180 tier-1 terms, mostly low difficulty; store and blog audit and internal links in weeks 1–2 |
| 5, 49 | Content Repurposing, Monthly Newsletters | Now | Each pillar article feeds the new monthly send to 18,400 contacts, a short video and an Amazon A+ module |
| 11 | Competitor Comparison Pages | Now | Example Co vs Competitor A, B and C, live by week 4 |
| 13, 37 | Competitive Ad Research, Reddit Keyword Research | Now | Competitor A and B ads reviewed before each Meta creative round; owners' own words mined from home-improvement threads |
| 25, 26, 31 | Facebook Ads, Instagram Ads, Google Ads | Now | The live test: Google $3,200/mo as the workhorse, Meta $2,400/mo as the creative lab |
| 59 | Article Quotes | Now | The CEO answers journalist queries on smoke days and winter ventilation |
| 114 | Moneyball Marketing | Now | Cheap keywords and competitor terms nobody bids on (see 12.6) |
| 129 | Review Sites | Now | Amazon review requests and the Shopify review app after the first useful alert |
| 3, 8, 9 | Glossary Marketing, Content Refreshing, Knowledge Base SEO | Q2 | Glossary pages (PM2.5, VOC, dew point); the 22 older posts refreshed; help center rebuilt around setup searches |
| 6, 74 | Proprietary Data Content, Press Coverage | Q2 | Aggregated, consented readings pitched before smoke season; consent wording first (§13) |
| 12 | Marketing Jiu-Jitsu | Q2 | "A sensor in your hallway can't see your office," against Competitor C |
| 17, 18, 98 | Quiz Marketing, Calculator Marketing, Template Marketing | Q2 | "Which rooms need a monitor?" quiz, filter-life calculator, printable filter schedule |
| 29, 33 | Reddit Ads, Cross-Platform Retargeting | Q2 | Small Reddit test once organic answers exist; retarget pillar readers who visited the store |
| 36, 38 | Quora Marketing, Reddit Marketing | Q2 | Readings-only answers to "is my CO2 normal"; the technical co-founder takes accuracy questions |
| 39, 133 | LinkedIn Audience, Investor Marketing | Q2 | The CEO's weekly post for property managers; seed investors' intros to property managers and HVAC distributors |
| 40, 42, 102 | Instagram Audience, Short Form Video, Social Screenshots | Q2 | "Window opened, CO2 dropped" clips and owners' result screens, shared with consent |
| 54, 58 | Affiliate Discovery via Backlinks, Newsletter Swaps | Q2 | Sites linking to Competitor A reviews; home-improvement newsletters |
| 108, 109 | Changelogs, Public Demos | Q2 | Public firmware changelog; live readings page from the team's office monitor |
| 4, 10, 20 | Programmatic SEO, Parasite SEO, Microsites | Q3+ | Regional smoke pages and a smoke microsite once the hub proves demand; setup guides on DIY platforms |
| 14, 15 | Side Projects, Engineering as Marketing | Q3+ | Indoor-vs-outdoor readings tool by ZIP code; ventilation planner for home offices |
| 22, 125 | Public APIs, App Marketplaces | Q3+ | Read-only local API for smart-home hobbyists; listings in smart-home app directories |
| 23, 24, 32 | Podcast Advertising, Pre-targeting Ads, YouTube Ads | Q3+ | Paid from the buffer, once the designer can make video at a steady pace |
| 35, 44, 64 | Community Marketing, Comment Marketing, Community Sponsorship | Q3+ | Owners' forum; useful replies and small sponsorships in home-improvement communities |
| 56, 57, 63 | Reseller Programs, Expert Networks, Integration Marketing | Q3+ | HVAC contractors and home inspectors as resellers and recommenders; smart-home co-marketing (not Competitor C) |
| 78, 79, 82 | Product Hunt Launch, Early-Access Referrals, Product Hunt Alternatives | Q3+ | Launch of the web dashboard at app.example.com, with an early multi-room view for owners who refer (#79 also in 12.4) |
| 84, 87 | Giveaways, Powered By Marketing | Q3+ | Giveaway with a newsletter swap partner; "Monitored by Example Co" QR code in property-manager units |
| 100, 101, 127 | Promo Videos, Industry Interviews, YouTube Channel | Q3+ | Seasonal brand film; HVAC technicians on the blog; setup videos that also cut tickets |
| 115, 122 | Curation as Marketing, Humor Marketing | Q3+ | Filter and purifier guides by room size; dry, readings-based humor in ads only, never about health |
| 126, 138 | YouTube Reviews, Podcast Tours | Q3+ | Review units to independent reviewers (no paid endorsements); the CEO on home-renovation podcasts |
| 28, 55, 60 | LinkedIn Ads, Influencer Whitelisting, Pixel Sharing | Q4+ | Only once the property-manager program or affiliate partners prove they sell |
| 77, 80, 106 | Black Friday Promotions, New Year Promotions, End of Year Wraps | Q4+ | Bundles with Plus (not deeper discounts); a January "fresh start"; "your home's air this year" in the app |
| 88, 105 | Free Migrations, Annual Reports | Q4+ | Import room history from other monitors' exports; a year in review from consented data |
| 123, 131 | Open Source as Marketing, International Expansion | Q4+ | Open-source the local API client; Canada first (metric units, local prices) |
| 65–72 | Live Webinars, Virtual Summits, Roadshows, Local Meetups, Meetup Sponsorship, Conference Speaking, Conferences, Conference Sponsorship | Skip | No live or hosted events this year: six people, a buyer who doesn't attend home-air events, and every event hour comes out of pairing and content work |
| 16, 61, 89, 117, 128 | Importers, Shared Slack Channels, Contract Buyouts, Product Competitions, Source Platforms | Skip | Software or B2B mechanics: nothing to import, no shared channels or contracts, not a developer product, not a review-site buyer |
| 27, 30, 34, 41, 119 | Twitter Ads, Quora Ads, Click-to-Messenger Ads, X Audience, OOH Advertising | Skip | Low purchase intent for home hardware, or no founder bandwidth (#41); the test budget goes to Shopping and Amazon |
| 43, 83, 112, 113, 118, 120, 121 | Engagement Pods, Twitter Giveaways, Reality TV, Controversy, Cameo, Marketing Stunts, Guerrilla Marketing | Skip | Off-voice; controversy about indoor air drifts straight into health claims |
| 76, 97, 99, 103, 104, 107, 130 | Documentaries, Playlists, Graphic Novels, Online Courses, Book Marketing, Podcasts, Live Audio | Skip | Long-form media the team can't sustain and the buyer doesn't look for |
| 81, 85, 86 | Early Access Pricing, Vacation Giveaways, Lifetime Deals | Skip | Lifetime deals and early-access pricing cap Plus LTV, the number this plan moves; vacation giveaways are off-category |
| 19, 21, 73, 75, 110, 111, 116 | Chrome Extensions, Scanners, Media Acquisitions, Fundraising PR, Awards, Challenges, Grants | Skip | No product fit (#19, #21), too costly (#73), moment passed (#75: the seed was announced in January), or no path to a purchase (#110, #111, #116) |

### 12.2 Activation ideas
| # | Idea | Status | Example Co note |
|---|---|---|---|
| 47, 51 | Founder Welcome Email, Onboarding Emails | Now | A short note from the CEO at pairing; the pairing rescue flow (Day 3, Day 6) |
| 48 | Dynamic Email Capture | Now | Room checklist offer for store visitors who don't buy |
| 90 | One-Click Registration | Now | One-tap sign-in with the phone's platform account |
| 91 | In-App Upsells | Now | Annual-first upgrade screen in weeks 5–8; multi-room prompt in Q2 (also 12.5) |
| 95 | Concierge Setup | Now | Live setup chat offered in the rescue flow, staffed by support |
| 96, 124 | Onboarding Optimization, App Store Optimization | Now | Network check, setup card, first-week result screen; both store listings rewritten in voice |

### 12.3 Retention ideas
| # | Idea | Status | Example Co note |
|---|---|---|---|
| 46 | Reactivation Emails | Now | Offline monitor rescue |
| 50 | Inbox Placement | Now | Alerts and marketing sent from separate subdomains so alerts always land |
| 94 | Offboarding Flows | Now | Cancellation with a pause option, weeks 5–8 |
| 45, 135 | Mistake Email Marketing, Support as Marketing | Q2 | A plain "we broke it" email only when something real breaks; top support answers become help articles |
| 52, 53 | Win-back Emails, Trial Reactivation | Q2 | Seasonal win-back before smoke season and winter; one nudge to lapsed trials and test drop-offs |
| 134 | Certifications | Q4+ | Certified-installer badge for HVAC resellers, if #56 works |

### 12.4 Referral ideas
| # | Idea | Status | Example Co note |
|---|---|---|---|
| 137 | Two-Sided Referrals | Now | $22 off for the friend, two months of Plus for the owner |
| 62, 93 | Affiliate Program, Viral Loops | Q2 | Writers at 8% commission; the room report share link, renters to landlords |
| 79, 92 | Early-Access Referrals, Newsletter Referrals | Q3+ | See 12.1; newsletter referrals once the monthly send has a steady audience |

### 12.5 Revenue ideas
| # | Idea | Status | Example Co note |
|---|---|---|---|
| 91 | In-App Upsells | Now | Annual-first screen and multi-room prompt (also 12.2) |
| 132 | Price Localization | Q4+ | Canadian prices, with #131 |

### 12.6 Cross-cutting / brand foundation ideas
| # | Idea | Status | Example Co note |
|---|---|---|---|
| 139 | Customer Language | Now | Support tags, 412 survey answers and Amazon reviews feed every page and email |
| 114 | Moneyball Marketing | Now | A method, not a tactic: cheap keywords, unbid competitor terms, owners' own words |
| 117, 136 | Product Competitions, Developer Relations | Skip | The reference's developer-specific rows; the local API (#22) gets docs, not a DevRel program |

### Idea-bank summary
- **Acquisition, 116 rows:** 14 Now, 22 Q2, 28 Q3+, 10 Q4+, 42 skipped. The dominant stage, as expected for a company whose top of funnel is paid with little compounding underneath.
- **Activation, 8 rows:** all Now, because activation is where the money leaks. **Retention, 8 rows:** 3 Now, 4 Q2, 1 Q4+.
- **Referral, 5 rows:** 1 Now, 2 Q2, 2 Q3+. **Revenue, 2 rows:** 1 Now, 1 Q4+. **Cross-cutting, 2 rows:** both Now. **Developer-specific, 2 rows:** both skipped.
- **43 unique ideas skipped** (44 rows, since #117 appears twice), each with a reason above.

**What this proves:** the 90-day plan runs 27 of the 139 ideas (about 19%), and the Q2 layer brings that to 55 (about 40%). Another 29 wait for Q3+ capacity and 12 are long-game. That is the right share for a six-person company at Tier 2: depth on the few moves that fix the leak, and an inventory to pull from as the gates open.

## 13. Measurement, RACI, open decisions, appendix

### Measurement: the metrics that matter
**North star (proposed): blended LTV / blended CAC per monitor buyer**, reported in its two parts so the team can see which one moved:
- **Hardware contribution per buyer:** unit contribution plus second units bought within three months.
- **Plus value per buyer:** share of buyers paying for Plus at Day 40 (closed cohorts) × Plus LTV.
- **Blended CAC:** all marketing cost (ads, salary, fCMO, writer, tools, referral rewards) ÷ monitor buyers, by month.

Today 1.5; year-end target 2.2 on the full-year CAC. It holds the thesis in one number: the hardware pays for the customer, Plus pays for the company. **Team-level weekly metric:** share of monitor buyers paying for Plus at Day 40, closed cohorts only (9.7% today, 15.8% target). It moves faster than LTV, and everyone on the team can affect it.

**Leading indicators by AARRR stage:**

| Stage | Leading indicators | Source |
|---|---|---|
| Acquisition | Organic sessions (total and per pillar), comparison page rankings, store conversion, Amazon rating and review count, paid cost per order by channel | Google Analytics, Search Console, SEO tool, Amazon Seller Central, ad platforms |
| Activation | First-try pairing success, pairing within 7 days (Shopify vs Amazon), activation (paired + room named + alert accepted), buyer → paid Plus at Day 40 | App events in Google Analytics, Shopify, Stripe |
| Retention | Monthly Plus churn, annual renewal rate, offline monitors back within a week, filter reminder setup rate, pauses vs cancellations | Reconciled subscriber table, app device events, Customer.io |
| Referral | Share of orders from referral, room report shares, landlord leads, affiliate orders | Shopify, app events, HubSpot |
| Revenue | ARPC, annual share of new plans, second-unit attach, average price vs list, property-manager units | Stripe, App Store Connect, Google Play Console, Shopify, HubSpot |

**Kill criteria and guardrails** (collected from the sections above):

| Initiative | Stop or change when |
|---|---|
| Meta Ads | Cost per order above $71 for three weeks at $2,100+ of spend |
| Amazon Sponsored Products | Ad cost of sales above 31% for four weeks at full budget |
| Plus-default test | Variant below 1.3× control on the Day 40 paid rate across three closed weekly cohorts, or refunds above 6% of its paid conversions |
| Offline rescue flow | Fewer than one in five offline monitors reconnect within a week, after six weeks |
| Referral program | Under 2% of orders after three months |
| Guardrails | Either app store rating below 4.0 pauses paywall tests; any complaint that copy implied a health outcome triggers a copy review that week |

**Review cadence:**
- **Weekly:** the fCMO, the growth marketer and the CEO, 40 minutes on Monday: AARRR scoreboard from the reconciled numbers, this week's ships, blockers.
- **Monthly:** 70 minutes on the first Tuesday, adding the head of product and the ops lead: metrics against the quarterly KPI targets, test reads, idea bank reprioritization.
- **Quarterly:** half-day recalibration. Month 9 includes the Tier 3 gate decision.

### RACI
| Domain | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Strategic plan (this doc) | fCMO | CEO | Head of product, growth marketer | Team |
| Brand voice and claims | fCMO | CEO | Technical co-founder | Team |
| Pairing, onboarding and app store listings | Head of product, mobile engineer | Head of product | fCMO, ops lead | Team |
| Plus paywall and the Plus-default test | Head of product | CEO | fCMO, growth marketer | Team |
| Lifecycle flows, referral and affiliate | Growth marketer | fCMO | Head of product, CEO | Team |
| SEO content and comparison pages | fCMO, freelance writer | fCMO | Technical co-founder (numbers) | Team |
| Paid tests (Google, Meta, Amazon) and the Amazon listing | Growth marketer | fCMO | CEO, ops lead | Team |
| Pricing and discounts | CEO | CEO | fCMO, head of product | Team |
| Subscriber reconciliation | Head of product | CEO | Growth marketer | Team |
| Property-manager pilots and investor narrative | CEO | CEO | fCMO | Team |
| Next marketing hire (Tier 3) | fCMO | CEO | Growth marketer | Team |

### Open decisions blocking the plan
Ranked by impact:

1. **Approve the Plus-default test.** A card-free start may lower Plus revenue while the test runs. *Blocks: the largest activation and revenue move, the installed-base offer, the Q2 forecast.*
2. **One source of truth for subscribers.** Who owns the weekly reconciled count, and which table is canonical? *Blocks: churn, LTV, the north star, investor updates.*
3. **Monthly price to $7 for new subscribers.** *Blocks: the annual-default math and the ARPC target.*
4. **What the setup card may say on Amazon.** Marketplace rules limit inserts. *Blocks: the only channel to Amazon buyers before they pair.*
5. **Tier 3 gate thresholds.** The CEO and the board sign off on the three conditions now, not at month 9. *Blocks: Q4 paid and the content hire.*
6. **Consent wording for aggregated data.** *Blocks: proprietary data content, press stories, the year-in-review idea.*
7. **Property-manager volume price.** *Blocks: the one-pager, the landlord page and the Q4 target.*
8. **Second marketing hire: content manager or a second growth role?** *Blocks: the Q4 capacity plan.*

### Appendix: deep-dive links
- **Published in the team's plan repo:** `marketing/seo/keyword-plan.md` (180 tier-1 terms in three clusters), `marketing/activation/pairing-funnel.md` (pairing by source and failure reason), `marketing/activation/plus-default-test.md` (spec, metrics, kill criterion), `marketing/retention/subscriber-reconciliation.md` (the join, duplicate rules and weekly process).
- **Founder-authored strategic context** (shared drive): seed deck, brand voice guide, firmware calibration test notes, support tag export, post-purchase survey (412 responses).
- **fCMO working drafts** (ask the fCMO for access): comparison page drafts (A, B, C), Amazon listing rewrite, seasonal demand calendar.

---

*Example Co Marketing Plan v1. Prepared by the fCMO, 2026-02-09. For team review and discussion.*

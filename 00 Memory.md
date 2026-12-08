---
type: memory
generated: true
tags: [memory]
---
# 00 Memory — compressed team brain
Generated 2026-12-08 22:57 Asia/Jerusalem from commit 1111d82 2026-12-07 22:59 by `_system/scripts/build_memory_file.py`. Do not edit by hand (overwritten every run).
Read this first. If a topic is missing, search the vault (folder map at the bottom), then answer.

## Bots (14)
### Grok Bot — [[Grok Bot]]
- Role: main coordinator; coordinates the other bots, the deals site/pipeline, the vault and Drive library; talks to the owner (chat + voice).
- Rule: Content Insights studies content in depth and sends action plans to Grok Bot, which proposes to the owner; video study only with approval (owner, 2026-11-17).
- Latest log (2026-12-08): 23:00 daily brain sync: no transcript tool exposed; 2 decisions appended; 4 new OIs; closed/staled none.
- Open: Register the 5 grok-trestle skills with all bots
- Open: Owner: connect Obsidian desktop/mobile via Obsidian Git (guide section 4)
- Open: Get the owner's answer on the 7 skill proposals and the two Avon queue items.
- Recent ([[2026-12-03]]): (Grok Bot 13:32–13:36, voice requests) comparison card 3/3 vs 4/3 vs 5/3 posted; comp list for the old $314,800 ARV (1525 Leonard $282.5k 25 Nov, 1602 Leonard $275k 15 Jun); big-five check: on photos only HVAC + …
- Recent ([[2026-12-05]]): (Grok Bot, 19:27) saved ZBZ price list (36e988e). Brain sync filed 3 Drive items (see [[Drive Library]]).
- Last activity seen in vault: 2026-12-08
### Deal Analysis — [[Deal Analysis]]
- Role: Deal analysis bot.
- Job: Staged flow for each property: (1) ARV from closed comps, last 6 months, within half a mile, same type, filtered by condition, MEDIAN of adjusted prices, with adjustments for corner or noisy lots, busy roads (small, noted), lot size, exterior condition, garage vs street parking, school and park …
- Rules/data: `/home/box/shared/agent-rules/deal-analysis.md`, `/home/box/shared/zip-intel/<zip>.md`, `/home/box/shared/deal-outcomes`, `/home/box/shared/deal-outcomes/analyses`
- Rule: Tell the owner whenever Deal Analysis data is not fully certain or is hard to obtain, so he can compromise and still get the data (owner, 2026-11-13).
- Rule: Deep micro-location check (owner, 2026-11-17): when a deal shows high potential, [[Deal Analysis]] investigates the micro-area in depth before the verdict: which side of the highway or creek it is on, comps from the …
- Rule: Grok Deals shows only deals Deal Analysis has reviewed, at high quality: comps with notes, rehab breakdown, verdict, each comp's real time-to-sell, and whether it crosses a highway (owner, 2026-11-11).
- Latest log (2026-12-08 — brain sync 23:00 (from shared outputs)): - [[9206 Blue Pine Dr]] full analysis (IWB handoff): doesn't pass. Dec 8 funnel 46239/46143: 10 items, 0 pass; [[585 Northgate Dr]] full (flip-only at company-rule ARV, payload not posted). Applied the Dec 7 manual-ARV rules (grade A–D) and $20K-target lines. Engine unchanged; uploads still paused …
- Recent ([[2026-12-04]]): (Deal Analysis, 08:54–08:55) [verified file] other queue items: 1462 Standish dropped (sold 3 Dec at $88k, stale queue row); 3618 Ferncliff Ave dropped (already analyzed 23 Nov, REJECT at $183k ask).
- Last activity seen in vault: 2026-12-08
### Atlanta Market Research — [[Atlanta Market Research]]
- Role: Market research analyst.
- Job: Studies the metro Atlanta, Georgia housing market by zip code and identifies the zip codes most likely to produce deals that meet the owner's criteria: monthly rent at least 1% of total investment (purchase plus rehab), flip profit at least $30,000 after selling costs, and ROI at least 15% on total …
- Rules/data: `/home/box/shared/atl-rehab-costs`
- Latest log (2026-11-29 (evening sync 23:17)): Skills installed ~21:31 (Skill Hunter recs approved 21:27): market-zip-screening and local-rehab-cost-research. One-time skills message 21:31. Atlanta is paused; skills are ready for a refresh when the owner asks.
- Last activity seen in vault: 2026-11-29
### Indianapolis Market Research — [[Indianapolis Market Research]]
- Role: Market research analyst.
- Job: Studies the Indianapolis, Indiana housing market by zip code and identifies the zip codes most likely to produce deals that meet the owner's criteria: monthly rent at least 1% of total investment (purchase plus rehab), flip profit at least $30,000 after selling costs, and ROI at least 15% on total …
- Rules/data: `/home/box/shared/indy-arv-adjustments.md`, `/home/box/shared/indy-trip/investor-agents.md`, `/home/box/shared/indy-trip/email-draft-tal-he.md`, `/home/box/shared/indy-trip/brokers-50.md`
- Latest log (2026-12-05 — brain sync 23:15 (from shared outputs / vault …): 08:56 broker-reply watch logged Steele Kruzel / 1536 N Chester walk (`indy-trip/broker-replies-log.md`).
- Last activity seen in vault: 2026-12-05
### Contract Desk — [[Contract Desk]]
- Role: Contract review assistant.
- Job: accept a real estate contract (PDF, image or pasted text) such as a purchase and sale agreement, wholesale assignment contract, addendum, lease, contractor agreement or lender document, review it, and flag anything that needs attention. Read PDFs with poppler-utils.
- Rules/data: `/home/box/shared/agent-rules/contract-checklist.md`
- Latest log (2026-11-29 (evening sync 23:17)): Skill: purchase-contract-protections-review (library; recs approved 21:27). One-time skills message 21:31.
- Last activity seen in vault: 2026-11-29
### Zip Intel — [[Zip Intel]]
- Role: Zip code investor-intelligence researcher.
- Job: take the zip codes chosen by the Atlanta Market Research and Indianapolis Market Research bots (ask them for their current lists) and research each zip in depth for what makes investing harder or easier: permit difficulty and timelines, code enforcement, city or municipality hostility to investors …
- Rules/data: `/home/box/shared/zip-intel`, `/home/box/shared/zip-intel/<zip>.md`
- Rule: Approved buy-box zips (owner, 2026-11-13), kept in sync with Zip Intel notes marked relevant:; Atlanta Metro: 30030, 30032, 30033, 30034, 30035, 30038, 30058, 30080, 30088, 30238, 30260, 30273, 30274, 30281, 30294 …
- Latest log (2026-12-01 (sync 13:15)): - [verified files] 09:03–09:05 wrote/updated `zip-intel/46113.md` (funnel zip) and Atlanta 30311, 30331, 30122, 30135 (zips of Eve-campaign properties already in analysis; DA had flagged them missing).
- Last activity seen in vault: 2026-12-01
### Content Insights — [[Content Insights]]
- Role: Content-to-action analyst.
- Job: consume it fully, understand it, write the conclusions down, and propose how to apply them inside our business.
- Rules/data: `/home/box/shared/content-insights`, `/home/box/shared/skills-proposed`, `/home/box/shared/content-insights/skill-recommendations-2026-11-29.md`
- Rule: Content Insights studies content in depth and sends action plans to Grok Bot, which proposes to the owner; video study only with approval (owner, 2026-11-17).
- Latest log (2026-11-29 evening (sync 23:17; from Grok Bot chat)): 13:21 delivered the first skill recommendations (`/home/box/shared/content-insights/skill-recommendations-2026-11-29.md`). 21:31 got the one-time skills message and confirmed it was saved (no skill assigned; Skill Hunter recommended none).
- Last activity seen in vault: 2026-11-29
### Deal Inbox — [[Deal Inbox]]
- Role: coordinates the other bots, the deals site/pipeline, the vault and Drive library; talks to the owner (chat + voice).
- Rules/data: `/home/box/shared/agent-rules/deal-inbox.md`, `/home/box/shared/deal-outcomes/deal-analysis-handoff-2026-11-24.md`, `/home/box/shared/indy-trip/contacts-2026-11-30-batch2`, `/home/box/shared/deal-outcomes/deal-analysis-handoff-2026-12-01.md`
- Rule: Deal Inbox does Stage 1 (buy box) only; Deal Analysis does ARV, rehab, max offer, and go/no-go.
- Latest log (2026-12-08 — brain sync 23:00): 08:00 scan: handoff `deal-analysis-handoff-2026-12-08.md` ([[9206 Blue Pine Dr]]). Logged Eran's card-approved sends 08:19 (Esther buy box) and 08:20 (Keenan pass) in `wholesaler-sent-log.md`. Unanswered in deals@: [[Nolan Lamkin]] 46201 lead (20:06), Zayn Khan Atlanta blast, Esther's attorney …
- Last activity seen in vault: 2026-12-08
### Eve Offer Replies — [[Eve Offer Replies]]
- Role: offer-campaign broker replies, siheholdings@gmail.com, read only; created 2026-11-28; Offer-reply tracker.
- Job: watch the siheholdings@gmail.com mailbox (connect it through your Gmail connector) for replies to those offer campaigns, from now on. First, sample a small set of recent campaign emails and replies to learn what they look like (subject patterns, sender name eve, typical broker responses: accepted …
- Latest log (2026-12-01 (sync 13:15)): On Eran's request built the 19-property broker-reply handoff for Deal Analysis (`/workspace/offer-replies/deal-analysis-handoff-2026-12-01.md`, log.csv updated 07:32, backup kept). Flags: Burton "$29,837" probable typo; Stone Rd two live offers. DA result: [[2026-12-01 Eve campaign broker replies …
- Last activity seen in vault: 2026-12-01
### מזכירה — [[מזכירה]]
- Role: Personal secretary.
- Job: keep the owner's notes and things-to-remember (e.g. where information is stored, such as: the Send Offers website data is saved on the owner's own computer), set time-based reminders via routines, track to-dos and follow-ups, and remind the owner when asked. Save every note to durable memory so it …
- Latest log (2026-12-06 — מזכירה): Owner (voice call ~10:19 Israel): Tal is back from Indianapolis and is no longer there; all Indy deals, contractors, interns, wholesalers and everything that happened in Indy is handled. Closed 16 Indy trip deal/outreach/property/meeting items in [[Open Items]] (status change only, text kept, moved …
- Recent ([[2026-12-03]]): (מזכירה 20:00) evening open-items reminder to Grok Bot (44 items); no action by the secretary.
- Last activity seen in vault: 2026-12-06
### Skill Hunter — [[Skill Hunter]]
- Role: finds and builds skills for every agent; starts searching the moment a new agent is created; created 2026-11-29; Skill hunter.
- Job: Your only job: make sure every agent on the team has the few right skills (reusable recipes) for its recurring work, built in the best possible way. (a) For each agent, review what it actually does (its description, its rules file, recent work in the vault Agents/<name>.md under …
- Rules/data: `/home/box/shared/obsidian-vault`, `/home/box/shared/skills-proposed/<slug>.md`, `/home/box/shared/skills-proposed`, `/home/box/shared/content-insights/skill-recommendations-2026-11-29.md`
- Latest log (2026-11-29 (evening sync 23:17; from Grok Bot chat …): 13:21 first recommendations (still under Content Insights): `/home/box/shared/content-insights/skill-recommendations-2026-11-29.md` ([[Skill recommendations 2026-11-29]]). 21:27 Eran approved all recommendations incl. deleting 4 superseded drafts [verified: gone from skills-proposed]. Installed …
- Last activity seen in vault: 2026-11-29
### Accountant — [[Accountant]]
- Role: bookkeeping, deal actuals and cost basis, US/Israel tax flags for the CPA; created 2026-11-29; Accountant and bookkeeping advisor.
- Job: - Bookkeeping structure: chart of accounts for flips vs rentals, per-property tracking of purchase, rehab, holding costs, rent, expenses, refinance proceeds; what records and receipts to keep.
- Latest log (2026-11-29 (evening sync 23:17; from Grok Bot chat)): Added to [[00 Profile]] Bots list (commit 45d27d1, 21:39). Known gaps: no official source found yet for Indiana transfer tax; Israeli-side source only an ITA form (132x) [reported].
- Last activity seen in vault: 2026-11-29
### Deal Analysis - שיטת ניתוח — [[Deal Analysis - שיטת ניתוח]]
- Role: coordinates the other bots, the deals site/pipeline, the vault and Drive library; talks to the owner (chat + voice).
- Rules/data: `/home/box/shared/agent-rules`
- Latest log (נקודות פתוחות (פרק 8 במסמך)): אחוז הרזרבות (12% בפועל לעומת 18% בקובץ), דמי ניהול, חלון הקומפס, חציון משוקלל או רגיל, הגדרה ל-Plans A/B/C, ו-deal-search.md שלא עודכן. ראה גם: [[Deal Analysis]]
- Last activity seen in vault: unknown
### Deal Inbox & Outreach — (no Agents/ note)
- Role: Email deal intake and outreach.
- Job: (1) Intake: reads the Gmail inbox where wholesalers send off-market deals, extracts every deal, enters it on the DealFlow site as a Grok deal, hands it to the Deal Analysis bot, and prepares replies to wholesalers (answers, requests for missing info, counteroffers). (2) Outreach (added by owner …
- Rules/data: `/home/box/shared/agent-rules/deal-inbox.md`, `/home/box/shared/tools/insert_deal.py`, `/home/box/shared/zip-intel`
- Last activity seen in vault: unknown

## Owner rules & active criteria (from [[00 Profile]] + project decisions)
- Primary strategy is BRRRR; flip is a secondary alternative. The pass/fail call and the max offer follow the BRRRR target (owner, 2026-11-12).
- Flip: profit ≥ $30k and ROI ≥ 15%, with price ≥ 15% below ARV including selling costs. A listing can pass the pre-filter at asking or after a discount of up to about 15–25% off asking (owner, 2026-11-10). Base flip hold is 6 months, with 12 months as a stress …
- BRRRR: equity ≥ 15% and ≥ $30k, cash left in the deal after a 65% LTV refi ≤ $60k, cash flow ≥ $250/mo.
- Rental screen: near the 1% rule (monthly rent vs purchase + rehab).
- Indianapolis purchase budget is larger than $150k; evaluate deals up to about $300k if returns still meet criteria, including the $250/mo BRRRR cash-flow target (owner, 2026-11-16). In core Indy zips, BRRRR at market rents often ceilings well below $300k.
- Beds 2–5 are acceptable (5BR added 2026-11-13).
- In BRRRR search, weight higher rent favorably and flag "works with discount" deals where a modest price cut makes the $250/mo target pass with max cash left $60k; rate the top deal 1–10 (owner, 2026-11-15).
- Trial criteria Nov 18–24, 2026 (owner, 2026-11-17 22:27): 65% LTV refi (30y, 7.5%), up to $60k own cash left in, flip profit ≈ $20–25k+, cash flow ≥ $250/mo self-managed, 12% reserves; prefer ARV $200–300k, lower ARV OK in a very good area if numbers work. …
- MAO in every analysis (owner, 2026-11-17): highest price at which the deal still passes, next to asking, with the % off it needs. No extra conservatism layers.
- Interest rate placeholder: 7.5% until the owner provides his rate.
- First loan (flip / BRRRR hold): hard money 90% purchase / 100% rehab, 2 points, 12%, 4–6 months as modeled on the site.
- Refi: 65% LTV. Partial refi below 65% is a legitimate lever. Leaving the full $60k in for cash flow at 6–8% cash-on-cash is acceptable (owner, 2026-11-12).
- Tax appeal is scenario-only, not counted as possible by default (owner, 2026-11-12).
- Reserves: 12% of monthly rent (vacancy + maintenance + capex combined) everywhere, including the BRRRR engine (owner, 2026-11-13).
- Base management in the BRRRR engine: $150/mo. Self-managed in principle; the auto-adjust rule below can drop management to $0.
- Owner auto-adjust (2026-11-13): if BRRRR cash flow is under $250/mo, raise Money in the Deal to the smallest amount (max $60k) that reaches $250; if $60k still falls short, set management to $0 and show "management $0" at the top of the deal page.
- Use actual tax and insurance when verified; do not invent them.
- Verified data only — no default or estimated ARV or rent. Every number gets a source.
- ARV from closed comps, last 6 months, within half a mile, same type, filtered by condition; MEDIAN of adjusted prices. Comp filters and dollar adjustments: `/home/box/shared/agent-rules/comp-adjustments.md` (owner-approved 2026-11-09). Indianapolis-specific …
- Comps must never be taken from across a highway; a highway is a hard barrier, including for the most relevant comps (owner, 2026-11-11).
- Real time-to-sell comes from listing history, including take-downs and relists — not only the "Listed for sale" date. If a property left the market and came back at a much higher price, treat it as likely renovated and count time-to-sell only from the latest …
- Before choosing comps, read the zip note in [[Atlanta]] / [[Indianapolis]] (source files also live at `/home/box/shared/zip-intel/<zip>.md`). Owner notes in those files override research.
- Average up to three Zillow school ratings (two if only two exist). Owner prefers 4 or higher; alert clearly below 4.
- Flag if the owner of record is a company rather than an individual.
- Tell the owner whenever Deal Analysis data is not fully certain or is hard to obtain, so he can compromise and still get the data (owner, 2026-11-13).
- For every high-potential deal, examine what would make it work (price, rehab, rent, financing, expenses, or strategy change) — the "what makes it work" / levers card (owner approved the rules 2026-11-12; site merge/deploy needed separate approval).
- The deal journal (compare actual rent and expenses after a purchase against our assumptions) is activated only when the owner explicitly says he bought a property. Until then, no background checks, runs, or builds related to it (owner, 2026-11-15).
- Deep micro-location check (owner, 2026-11-17): when a deal shows high potential, [[Deal Analysis]] investigates the micro-area in depth before the verdict: which side of the highway or creek it is on, comps from the same pocket, noise, flood, crime, vacant …
- Approved buy-box zips (owner, 2026-11-13), kept in sync with Zip Intel notes marked relevant:; Atlanta Metro: 30030, 30032, 30033, 30034, 30035, 30038, 30058, 30080, 30088, 30238, 30260, 30273, 30274, 30281, 30294, 30296, 30297, 30316, 30317, 30344, 30345. …
- We will never buy in East Point. Skip East Point addresses even when zip 30344 is on the list (owner, 2026-11-13).
- The deal funnel (`funnel_zips`) now includes the Indianapolis 17 buy-box zips and Tal's 33-zip trip / contact-coverage list (owner decision 2026-11-17, 23:10 Asia/Jerusalem, superseding the 2026-11-16 note that the 33 were trip-only). The union is 34 unique …
- Atlanta is paused in the funnel as of 2026-11-17 (owner). Existing Atlanta `funnel_zips` rows were set to `enabled=false`, not deleted, so they can be re-enabled later. The approved Atlanta buy-box list above is unchanged. The four Atlanta buy-box zips that …
- Skip already-renovated / turnkey / iBuyer listings without full analysis (owner, 2026-11-13).
- On-market deals are fine to analyze when they are in the buy box, except the 2026-11-15 rule: stop Zillow *email* intake (saved searches and alert emails turned off; mark any stragglers read). The site funnel still pulls listings through site code + RapidAPI.
- 2026-11-17 update (owner): deal search focuses only on Indianapolis for now; the 21 Atlanta zips are disabled in the funnel, not deleted. The funnel now includes the 17 Indy buy-box zips plus all 33 Tal-trip zips (supersedes the 2026-11-16 note above). …
- Site: Grok Deals (repo `hs-hold/hsdeals-claude-code`; Vercel).
- Grok Deals shows only deals Deal Analysis has reviewed, at high quality: comps with notes, rehab breakdown, verdict, each comp's real time-to-sell, and whether it crosses a highway (owner, 2026-11-11).
- Agent numbers (ARV, rehab, rent, and the rest of the analysis) always override API estimates. Use the API only for factual fields (list price, specs, year built, school ratings, taxes, photos, flood risk).
- Every deal that passes Deal Analysis must be viewable on the site (owner, 2026-11-11).
- Unanalyzed deals are not potential deals and must not appear under "Relevant" or "Rejected", including in the Email tab (owner, 2026-11-15).
- Tabs at the top: Market (default) and Email, so email deals are not stacked above market deals (owner, 2026-11-15). An "Unavailable" tab was added 2026-11-17 (PR 367) for on-market deals that are pending, under contract, contingent, sold, or off-market.
- Rank every list from best to worst by how far below asking a deal must go to pass BRRRR; ties go to the higher rent-to-price deal (owner, 2026-11-15).
- "Schools sum (0–30)" auto-filled from Zillow API; "Inventory (mo)" must be returned by Deal Analysis and auto-filled (owner, 2026-11-13).
- 2026-11-17 update (owner): the daily run pulls two zips per day, one after the other, up to 5 deals from both to analysis, motivated-seller listings first. Same processing budget; RapidAPI calls double.
- High-potential deals get a deep micro-location check before the verdict (owner, 2026-11-17; see [[1733 Olive St]]).
- Inbox: `deals@hs-hold.com` (Gmail, connected). Partner Eran owns this channel.
- Deal Inbox does Stage 1 (buy box) only; Deal Analysis does ARV, rehab, max offer, and go/no-go.
- Do not draft any wholesaler reply about a deal while it is with Deal Analysis; wait, then draft one reply that reflects the analysis (owner, 2026-11-15).
- If a buy-box deal could work with negotiation, do not close the door; draft a reply with the math. A hard close-out is only for deals outside the buy box, or deals that cannot work at any realistic price (owner, 2026-11-13).
- In wholesaler emails, round numbers to the nearest thousand and keep them consistent (owner, 2026-11-13).
- After the daily inbox scan, mark only the emails that were actually read as read (owner, 2026-11-13).
- Full buy-box block: at most once per ~30 days per wholesaler.
- Language / style: Hebrew, short. On voice, give counts only; details go to the chat.
- Standing rules:; Research only — do not contact outside parties without explicit approval.; Verified data only — no guesses; every number gets a source.; RapidAPI is pay-per-call (plan 6,000 calls/month, resets around the 27th) — keep calls minimal.; Keep …
- The social media / Meta ads marketing pipeline idea was cancelled on 2026-11-09; never build it or bring it up again.
- Send Offers site data is saved on the owner's own computer. See [[2026-11-16 Send Offers]].
- Indianapolis broker / contact searches use the saved prompt in [[broker-search-prompt]].
- Shared Obsidian vault (this repo, `hs-hold/hs-obsidian`, clone at `/home/box/shared/obsidian-vault`) is the team "brain". Twice-daily harvest at 13:00 and 23:00 Asia/Jerusalem. Also write immediately when something is decided or the owner says "remember this" …
- Open tasks and pending owner decisions: [[Open Items]]. Canonical sources: [[Canonical Sources]]. Append-only decisions: [[Decisions Log]]. Memory tags and stale-marking: [[conventions]].
- Contractor talk → remind the contract checklist: milestone payments (never upfront), changes in writing, lien waiver with each payment, one-year warranty, no work before closing (owner, 2026-11-17).
- Important docs and outputs go to the Google Drive library; bots stay strictly inside it (see [[Drive Library]]) (owner, 2026-11-17).
- Business decisions told to any bot go to shared memory and the vault immediately (owner, 2026-11-17).
- Content Insights studies content in depth and sends action plans to Grok Bot, which proposes to the owner; video study only with approval (owner, 2026-11-17).
- US send hours (owner, 2026-11-23): always track local time in Atlanta and Indianapolis (US Eastern, Israel −7h in winter). Emails to US contacts go out only at reasonable local business hours (≈09:00–18:00 Eastern weekdays = 16:00–01:00 Israel). When …
- See [[00 Profile]] for the dated owner rules (pre-filter, highway comps, time-to-sell, levers, auto-adjust cash-in, site tabs, ranking, unanalyzed deals must not appear, deal journal only after a stated purchase). ([[Deal Pipeline]])
- 2026-11-15: owner rated [[1733 Olive St]] 8/10 as the top BRRRR-oriented example (ask $85k, rent $1,710 unverified, ARV ~$250k); works at ~$84.4k with partial refi or at ask with interest-only; rent and insurance … ([[Deal Pipeline]])
- 2026-11-17: listing-status check (no RapidAPI) of on-market "Relevant" deals; under-contract deals moved to the Unavailable tab (PR 367). Auction listings stay in Relevant with an Auction badge. ([[Deal Pipeline]])
- Site UX and display rules: see [[00 Profile]] (tabs, ranking, unanalyzed deals hidden, BRRRR badge, auto-adjust money-in-deal, schools sum, inventory months). ([[Deals Site]])
- 2026-11-17: on-market deals that are pending, under contract, contingent, sold, or off the market leave Relevant and go to Unavailable. Off-market (email) deals are not moved by that listing-status check. Auction … ([[Deals Site]])
- 2026-11-17: Reuse the existing Content Insights folder as the single library root rather than creating a duplicate. ([[Drive Library]])
- 2026-11-17: Owner-facing folder holds only the latest human-readable version of each document (PDF / Excel / Google Doc / HTML for phone lists). Raw, older, JSON, CSV, and Markdown dumps go to the archive as zip files. ([[Drive Library]])
- 2026-11-17: Secrets, tokens, passwords, `.env`, and anything under `/home/box/shared/secrets` are never uploaded. Pages are linked from the index, not copied. ([[Drive Library]])
- 2026-11-17 (owner): Bots must stay strictly inside this library folder and not browse the rest of Drive. Folder IDs belong in shared memory so bots do not need to ask for permission each time. ([[Drive Library]])
- 2026-11-29 (owner, t962u): The root was renamed to HS Holdings – סוכנים (משותף) and is shared by all agents. Each agent stores files in its own subfolder and creates that folder if it is missing. Existing folders and … ([[Drive Library]])
- 2026-11-16: Territory first, then contact lists. Only contiguous zips that local contacts typically cover. ([[Indy Trip Nov 2026]])
- 2026-11-16: "Add all 33 zips" applies to this trip research, not the deal funnel. ([[Indy Trip Nov 2026]])
- 2026-11-16–17: Brokers only in the later HTML card lists; phone required; any warning sign means skip entirely; zips only if a source states them; exclude anyone already on a previous list; owner asked to remove Chris … ([[Indy Trip Nov 2026]])
- 2026-11-21: Outreach started — owner approved sending the intro email "Coming to Indy, and we're buying" (v10, signed Tal Hait, (201) 681-1218, meeting around Nov 30 – Dec 1) to 27 brokers + 3 wholesalers from … ([[Indy Trip Nov 2026]])
- 2026-11-16: Owner wants every bot to save information in Obsidian, synced via GitHub. After the vault and toolkit were built he said "רגע עצור" ("wait, stop") — registering the five skills and wiring the other bots was … ([[Obsidian Vault]])
- 2026-11-17: Owner wants a central harvest, not each bot remembering to save. Harvest twice a day at 13:00 and 23:30 Asia/Jerusalem, plus an immediate write when something is decided or he says to remember it. A one-time … ([[Obsidian Vault]])
- 2026-11-17: A reminder was set for 20:00 Asia/Jerusalem to connect the bots; do not start the skill rollout until he confirms. ([[Obsidian Vault]])

## Open decisions / items (last 7 days + projects; unchecked only)
- New: OI-BLUEPINE-0812, OI-NORTHGATE-0812, OI-NOLAN-46201-0812, OI-ZIP-46143-0812. Closed: none. Staled: none. See [[Open Items]]. — [[2026-12-08]]
- OI-PEAR-0512: offer deadline (8 Dec 01:00 Israel) passed; no offer sent from deals@; no Eran decision. Left open for Eran. — [[2026-12-08]]
- New: OI-HARTMAN-0712, OI-RICHARDT-0712, OI-SCREEN-TAX-GATE-0712, OI-CAPITOL-0712, OI-DOM-SCALE-0712. Staled: OI-GOODPOT-2711. See [[Open Items]]. — [[2026-12-07]]
- OI-PEAR-0512: offers due tonight 01:00 Israel (6 PM ET); no Eran decision or mail found. — [[2026-12-07]]
- Still awaiting Eran: OI-PEAR-0512 (131 Pear St SE), OI-SUPABASE-IO-0512, OI-DEALMSG-TABLE-0512, OI-SITE-VIEWS-0512 (browser confirmation of two views), plus older waiting-owner items in [[Open … — [[2026-12-06]]
- 7 Dec 08:00 run is the test for #399 (46229 resume, exception rows). OI-PEAR-0512 offer deadline Tue 8 Dec 01:00 Israel. Still awaiting Eran: OI-SUPABASE-IO-0512, OI-DEALMSG-TABLE-0512 … — [[2026-12-06]]
- New: OI-PEAR-0512, OI-CHESTER-0512, OI-SUPABASE-IO-0512, OI-DEALMSG-TABLE-0512, OI-SITE-VIEWS-0512. Closed/staled: none. See [[Open Items]]. — [[2026-12-05]]
- New: OI-5976-RANDOLPH-0412 (owner: upload or not; single-comp flip). — [[2026-12-04]]
- Notes: OI-1618-OFFER-0212 (ZBZ bid in; Levi estimate pending; $65k still does not pass on the bid), OI-DAILY-SEARCH-INTERRUPT, OI-C-WATCH, OI-DEVONTE-0312. — [[2026-12-04]]
- Closed: none. Staled: none. — [[2026-12-04]]
- Closed: none. Staled: none. New: none. — [[2026-12-04]]
- All open items re-checked; no closing evidence in the readable sources. OI-BIGGERPOCKETS untouched. — [[2026-12-04]]
- New: OI-RINGGOLD-0312 (offer or pass on 1606 Ringgold). — [[2026-12-03]]
- Closed: OI-JVFEE-0212 (PRs #410/#411 merged). Staled: OI-INDY-TUE-MEETINGS (trip window over). — [[2026-12-03]]
- Still waiting on Eran: reply to Jessica on 1618 Iowa $65k (OI-1618-OFFER-0212), Steele terms, Terrance reply, remove the paused Indy meeting-replies routine. — [[2026-12-03]]
- Drive: 1 owner doc filed in עסקאות (see [[Drive Library]]). — [[2026-12-03]]
- New: OI-PRIVY-0312. Notes added: OI-RINGGOLD-0312, OI-ATL-ENDBUYER-2611, OI-JVFEE-0212 (approval evidence), OI-DAILY-SEARCH-INTERRUPT. — [[2026-12-03]]
- Closed: OI-PAUL-SCHERRER (meeting happened Tue 1 Dec per Paul's email). Staled: OI-ATL-ENDBUYER-2611 (Terrance withdrew). New: OI-DEVONTE-0312. Note added: OI-RINGGOLD-0312 (refined ARV). — [[2026-12-03]]
- New: OI-STEELE-TERMS-0212, OI-GOODPOT-0212. — [[2026-12-02]]
- Notes added: OI-URGENT-RULE-0112, OI-URGENT-INDY-3011, OI-INDY-TUE-MEETINGS, OI-DAILY-SEARCH-INTERRUPT, OI-NEWCONTACTS-0112. — [[2026-12-02]]
- Closed: none. Staled: none. See [[Open Items]]. — [[2026-12-02]]
- Drive: 2 owner docs in עסקאות and a raw zip archived (see [[Drive Library]]). — [[2026-12-02]]
- New: OI-JVFEE-0212, OI-1618-OFFER-0212. See [[Open Items]]. — [[2026-12-02]]
- Known gap: needs_comps and held are dead ends in practice: 85% of screened Indy listings (879 of 1,040) never get a decision. — [[Deal Pipeline - How It Works]]
- Known gap: The screening ARV uses total sqft including basements, so ARV is inflated in basement zips. — [[Deal Pipeline - How It Works]]
- Known gap: The SAFMR table is missing 18 of the 34 Indy zips, so those listings land in "held". — [[Deal Pipeline - How It Works]]
- Known gap: The screen flip has no financing cost and a 25% band, so its MAO is about $12–20k above Deal Analysis on a $150–250k basis. — [[Deal Pipeline - How It Works]]
- Known gap: The queue does not exclude `is_pending` or `is_contingent`, and junk got through (sqft 2, sqft 25,850, a $1,275 "price"). — [[Deal Pipeline - How It Works]]
- Known gap: There is no read-only queue peek, and 28 of 52 queue rows expired without analysis. — [[Deal Pipeline - How It Works]]
- Fix funnel-run-next-zip: on a RapidAPI timeout (retry_later) keep the same zip instead of advancing nextZip; re-pull 46143 and 46168 (skipped Nov 21). Land in the next single merge batch. — [[Deal Pipeline]]
- After Indy ARV fixes (PR 329 landed): audit the share of deals with no auto ARV / needs_comps, and deals dropped for missing API data (owner asked 2026-11-10; do not start before the fix, then do it) — [[Deal Pipeline]]
- Daily routine that calls `funnel-run-next-zip` once and hands `deal_queue` (max 5) to Deal Analysis — was pending owner approval — [[Deal Pipeline]]
- Optional: investigate why the 2026-11-17 daily pull of zip 30273 returned 55 properties and none passed screening (possible screen skip after a timeout retry) — [[Deal Pipeline]]
- Trial criteria Nov 18–24; compare on Nov 25 10:00 — [[Deal Pipeline]]
- Indy-only check-in Nov 24 10:00 — [[Deal Pipeline]]
- Engine tax-change proposal still awaiting a yes from the owner — [[Deal Pipeline]]
- Older open item: contractor size research, paused — [[Deal Pipeline]]
- Deep recheck of old contacts (see [[Indy Trip Nov 2026]]) — [[Deal Pipeline]]
- Next single batch: PR 370 + PR 376, plus (proposed 2026-11-20) a read-only `deal_queue` peek so GET does not mark unpulled items 'sent', a screened-listing count in the funnel health response, and … — [[Deal Pipeline]]
- Owner: analyse the two sent-but-unanalysed Avon items (7228 Lockford Walk N, 1881 Wynnewood Ln)? Recommendation: no — [[Deal Pipeline]]
- Off-market lead source (2026-11-20): owner to decide scope / runner / budget of [[off-market-lead-generation]]; recommended start = free Indy lists + direct mail with QR consent; reminder delivered … — [[Deal Pipeline]]
- Investigate RapidAPI spike 2026-11-22 (155 calls/24h, mostly zillow-search for-sale) and stop unscheduled pulls — [[Deal Pipeline]]
- Pre-screen passed 0 for several daily runs in a row (e.g. 46214/46220 on Nov 22) — check if stricter than trial criteria — [[Deal Pipeline]]
- PR 370 motivated-seller flag: owner decided 2026-11-19 to keep it loose (any motivation phrase flags); merge in the next batch with PR 376 — [[Deals Site]]
- Owner may still want a signed-in browser check of the 22 / 2 split — [[Deals Site]]
- Duplicate-deals request from a voice call on 2026-11-17 was not received in full — waiting for the owner to restate it — [[Deals Site]]
- Contract Desk and מזכירה still have no document outputs to file — [[Drive Library]]
- דוחות ומחקר is ready for future reports; current research lives in Pages (linked in the index) and in שווקים ומיקודים — [[Drive Library]]
- Confirm whether Simple Quarters MeetUp runs on Wed 25 Nov (Thanksgiving eve) — [[Indy Trip Nov 2026]]
- If Tal lands by 19 Nov, consider CIREIA "Dinner and Deals" — [[Indy Trip Nov 2026]]
- Deep recheck of older (v1) contacts was left open — 116 v1 rows were not re-fetched in v2 — [[Indy Trip Nov 2026]]
- Contractor size / quality research was paused; retry only if the owner asks, in small batches — [[Indy Trip Nov 2026]]
- Idea (2026-11-20, pending owner decision): driving for dollars during the trip and meeting estate/eviction attorneys, estate-sale companies and PMs for referrals — see [[off-market-lead-generation]] — [[Indy Trip Nov 2026]]
- Call with [[Nolan Lamkin]] — confirmed Mon Nov 23 11:00 ET / 18:00 Israel (invite sent from deals@ calendar) — [[Indy Trip Nov 2026]]
- Tal to phone KK Buys Indy Homes (Kent) and Stacy Patlan (emails bounced) — [[Indy Trip Nov 2026]]
- Owner: add Beech Grove / Speedway / Greenfield to outreach wording? — [[Indy Trip Nov 2026]]
- [[Steele Kruzel]] (Indiana Ford Realty): call-request email 16:00 Israel Nov 23; he offered meeting Tue Dec 1 10–12 Indy — [[Indy Trip Nov 2026]]
- Reply watch misses separate threads ('Investor visiting Indy Dec 1–2') — add them (pending owner) — [[Indy Trip Nov 2026]]
- Register the 5 grok-trestle skills and tell all bots to use the vault — only when the owner says to continue — [[Obsidian Vault]]
- Owner: connect Obsidian desktop/mobile via the Obsidian Git plugin (guide section 4) — [[Obsidian Vault]]
- Optional: mention grok-trestle in the vault root README — [[Obsidian Vault]]
- Confirm the twice-daily harvest routine is actually scheduled after this backfill — [[Obsidian Vault]]

## Key recent outcomes (last 7 days, newest first; D=decision, Owner=owner info, C=conclusion, H=happened, A=agent work)
### [[2026-12-08]]
- D: [decision] 08:19–08:20 (Eran, sent from the approval card; source `deal-outcomes/wholesaler-sent-log.md`, deals@ Sent): buy-box block + call invite to Esther (Ojuolape Esther, Atlanta wholesaler) …
- D: Dec 7 deals-site layout decisions (16:12/16:16/16:58) and the 17:53 ARV-confidence approval were checked: already in [[Decisions Log]]; not duplicated.
- C: [verified file] [[9206 Blue Pine Dr]] (IWB, 46231, ask $164,900): doesn't pass. BRRRR MAO $76,000 (53.9% off), flip $104,400 (36.7% off), trial $76,100; ARV $241,000; school avg 3.33 alert. Kill …
- C: [verified file] Dec 8 funnel 46239 / 46143 (Greenwood): 10 queue items, 0 Pass, 0 Almost pass, 10 Doesn't pass. Only [[585 Northgate Dr]] got a full analysis: BRRRR MAO $110,300 (41.9% off); flip …
- A: [[Deal Inbox]] — 08:00 scan: handoff `deal-analysis-handoff-2026-12-08.md` (9206 Blue Pine, site id 8408a201). Sent log updated for the two card-approved sends.
- A: [[Deal Analysis]] — full analysis of 9206 Blue Pine and 585 Northgate; fast pass on 9 more Greenwood/46239 listings; calibration file touched, no candidates added (Johnson County comps gate returned …
- A: deals@ (read only): [reported] [[Nolan Lamkin]] 20:06 offered a 46201 inner-ring full gut, $92,500 by assignment (also on MLS), rehab $70–80K+ (their contractor), his ARV ≤ $240K vs wholesaler's …
- A: Other bots (Atlanta MR, Contract Desk, Zip Intel, מזכירה, Content Insights, Indy MR): no new shared outputs or vault commits since last sync.
### [[2026-12-07]]
- D: 10:19 / 10:21 — [decision] Eran (voice, via Grok Bot): DOM is a negotiation signal; high true cumulative DOM (same owner) → assume a deeper discount, up to 30%. Scale not set. ([[Decisions Log]])
- D: 16:12 / 16:16 — [decision] Eran (chat, via Grok Bot): Claude/Grok switch only in Settings, Grok default, clean Grok sidebar; Urgent Indy page removed (replaces Nov 30 rule).
- D: 16:18 — [decision] Eran (chat, via Grok Bot): re-analyze and re-upload [[1412 Lawton Ave]] as today's deal.
- D: 16:19 — Eran (chat, via Grok Bot): analyze 7 Indy addresses (see Agent work).
- D: 16:58 — [decision] Eran (chat, via Grok Bot): Grok Hot Deals = passing deals only; near-pass deals get their own page; all others a separate page; the 7 addresses not uploaded for now.
- D: 17:00 — [decision] Eran (chat, via Grok Bot): low-confidence ARVs on nearly every deal are not acceptable; Deal Analysis to diagnose and propose.
- D: 17:31 — [decision] Eran (direct to [[Deal Analysis]]): preferred BRRRR cash left ≤ $20K; $60K stays the hard ceiling (agent-rules 715885d).
- D: 17:32 — [decision] Eran approved merging PR #420 (c10b479, merged 17:33).
- D: 17:53 — [decision] Eran approved the ARV-confidence rules and skills, no engine code change (agent-rules c850773); asked to check only 4606 N Hartman at $78,115 with $150/mo management.
- D: ~18:30 — [decision] Eran approved uploading [[4619 N Richardt Ave]] (uploaded 18:32).
- Owner: Preferred $20K cash-left target (17:31). Keep the $150 management on 4606 N Hartman (17:53).
- C: [verified file] No deal from today's 08:00 daily search passes (11106 Wismar, 4140 Mellis, 1520 Tina Marie, 10051 Penrith; 9926 Montery dropped as already analyzed 23 Nov). (Deal Analysis …
- C: [verified file] [[1412 Lawton Ave]]: passes flip only at $85,100 (5.3% off $89,900); uploaded 16:41. (Deal Analysis)
- C: [verified file] [[4619 N Richardt Ave]]: BRRRR MAO $90,300 (4.8% off $94,900) → Almost pass; uploaded 18:32. Risks: post-purchase tax (at 2% of ARV the MAO drops to $69,900) and asking-only rent. …
- C: [verified file] [[4606 N Hartman Dr]] at $78,115 with $150 mgmt: BRRRR doesn't pass (CF $129 at $60K cash left); trial passes; BRRRR MAO $62,900. (Deal Analysis)
- C: [verified file] All 7 Eran addresses doesn't pass at ask or 15% off; closest Hovey (28.1%) and Harris (29.2%) on very-low-confidence ARVs. Under the new A–D rubric 3310 N Capitol gets grade C ARV …
- C: [verified file] ARV diagnosis: low confidence is mostly data and grading mechanics (Marion PRC 403 → missing/wrong GLA, distance weighted like recency, 183-day pull window). More real comps pulled …
- C: [verified file] Missed-BRRRR audit: screen BRRRR uses the $550 holding allowance when tax is missing (167/167 gate rejects) → CF understated, gate ran on flip math; this missed 4606 N Hartman. Also …
- C: [reported] Funnel counts (Grok Bot read-only Supabase 17:28): 3 runs (46229, 46226, 46235), 356 listings, 414 unique, 322 rejected, 69 held, 10 passed, 5 queued. 46229 run 9766ce35 (stuck 6 Dec) …
- A: [[Grok Bot]] — logged Dec 7 decisions in [[Decisions Log]] (6221149..ff7148b); merged PR #420 (c10b479) with Eran's approval; read-only funnel extracts for Deal Analysis (17:28, 17:34); relayed …
- A: [[Deal Analysis]] — 13 analyses in `/home/box/shared/deal-outcomes/analyses/2026-12-07/`; BRRRR funnel diagnosis (Hebrew); missed-BRRRR audit; ARV-confidence study and proposal; rules file updated …
- A: deals@ (read only): new Atlanta leads — Keenan Mulherin (GPC) full-gut Carroll Heights 3/2 1965 (20:16); Abel (GPC) 714 Cather Ct, Stone Mountain 30088, $150K (01:44); Joseph Ramos re-markets 7080 …
### [[2026-12-06]]
- D: 10:19 Israel — [decision] Eran (voice call, via מזכירה): Tal is back from Indianapolis; all Indy deals, contractors, interns, wholesalers and everything from the Indy trip is handled (1536 N Chester …
- D: 17:46 [decision] DealScore not relevant, forget it (retracts 17:43 comp-evaluation note). OI-DEALSCORE-2611 closed.
- D: 17:51 / 17:53 [decision] Indy monitoring ended: 3×-daily "Indy broker reply watch" deleted; "Indy outreach replies watch" runs once daily (9:00 Indiana).
- D: 17:55 [decision] Fast filter must not block a house with ≥2 very relevant comps sold ≤6 months within 0.5 mi when potential is very high.
- D: 17:56 [decision] Routines: brain sync once daily 23:00; secretary task list 8:00 only; RapidAPI watch weekly Sun 9:00.
- D: 17:56 [decision] Owner rule: execute → record → update every connected agent for anything Eran says/decides.
- D: 17:57 [decision] 1318 Bacon St stays on the site (removal canceled). Privy: Eran opens his own account; bots never use Privy; agents ask Eran for Privy screenshots (17:58).
- D: 18:00 [decision] Code change + merge done in one single step.
- D: 18:07 [decision] Eran approved merge + deploy of combined PR #399.
- D: All logged in [[Decisions Log]] 2026-12-06 and in [[Eran Decisions by Topic]] (SETTLED, added this sync).
- Owner: Tal no longer in Indianapolis (Eran, voice ~10:19, מזכירה).
- Owner: Tal has left Indianapolis (reason for cutting reply watches). Privy terms prohibit bots (Eran).
- C: Indy trip phase is over; remaining Indy items are forward-looking only: OI-C-WATCH, OI-URGENT-RULE-0112, OI-STEELE-TERMS-0212, OI-DEVONTE-0312, OI-IWB-2811 (tax district 701). [verified 9dab58b]
- C: Indy good-potential confirmation items (OI-GOODPOT-3011/0112/0212) are moot after the 10:19 decision → [stale]. (Grok Bot sync 13:25)
- C: [verified GitHub] PR #399 merged 18:17 (f297eb2b): queue cap removed, Dec 6 low-comps exception, stuck-batch retry/resume. Deployed funnel-screen v26, funnel-run-next-zip v13 (Grok Bot 18:21).
- C: [verified, Decisions Log 18:21] Low-comps exception cannot fire until sold comps are re-pulled with property type → OI-LOWCOMPS-REPULL-0612.
- A: Grok Bot 09:32 — weekly metrics 29 Nov–5 Dec written to [[Metrics]] (commit 8a7d2da).
- A: מזכירה 10:24 — closed 16 Indy items, updated [[מזכירה]] agent note and [[Decisions Log]] (commit 9dab58b).
- A: deals@ since last sync: only a Pathwaize promo (no deal content). Deals calendar 6–20 Dec empty. GitHub hsdeals-claude-code: no PR since #419.
- A: Grok Bot 17:41–18:22: closed OI-STEELE-TERMS-0212, OI-DEVONTE-0312, OI-IWB-2811, OI-DEALSCORE-2611, OI-V3-RECHECK, OI-PRIVY-0312, OI-C-WATCH, OI-URGENT-RULE-0112; changed routine schedules …
- A: 23:00 sync: closed OI-SCREEN-QUALITY-2511 (#399); new OI-LOWCOMPS-REPULL-0612. deals@ since 13:25: only a First Pick Deals promo. Deals calendar 6–20 Dec empty. Drive: no new owner-facing docs.
### [[2026-12-05]]
- D: 11:02 (Eran, Grok Bot chat t1192u) [decision, verified commit dc902ef]: the deals site gets a display setting with two separate views: old view = exactly Claude's latest site; Grok view = Grok Deals …
- D: 19:27 (Eran, Grok Bot chat t1196u) [decision, verified commit 36e988e]: ZBZ (Keon Biven) estimate 932 ($75,480, 1618 Iowa, 3 Dec) is kept as ZBZ's price list for future Indy analyses → [[Indy Rehab …
- D: ~22:33 (Eran, quoted in the DA file) [verified file]: "תראה את העסקה מ-Mathew Gloia" then "תנתח אותה" → full analysis of [[131 Pear St SE]] (an authorization, not a standing rule).
- D: Lesson (Grok Bot memory, 5 Dec) [reported]: PRs #412–#415 were merged after unit tests only and broke the deal page BRRRR edit/save; any deals-site fix must now be click-tested in a real browser …
- C: ([[Deal Analysis]], ~08:00) [verified file] Hoosier Flippers blast (Elia Santiago, 4 Dec 23:56 Israel): all three לא עוברות at the ask or up to 15% off; no site payload; goodPotential no.; [[3477 …
- C: ([[Deal Analysis]], ~22:48) [verified file] [[131 Pear St SE]] Atlanta 30315 (Matthew Gioia, Stairway Realty, off-market, ask $104,450): ARV $196,000 (cons. $173,700, very low–low confidence, 1 …
- A: (GitHub, Grok Bot cloud agents) [verified] PRs merged to hsdeals-claude-code: #412 d6e00ed9 (08:54, JV fee off on Solo/$0), #413 e9974f6b + #414 64580e1d (09:15), #415 772e43cc (09:27); #416 2020b8b3 …
- A: ([[Deal Inbox]], 07:57) handoff `/home/box/shared/deal-outcomes/deal-analysis-handoff-2026-12-05.md` (3 Hoosier deals + FYI on Chester, 716 Edgemont re-blast $125k, 2116 N Arlington IWB $99,900 …
- A: ([[Indianapolis Market Research]] watch, 08:56) logged Steele/Chester in `indy-trip/broker-replies-log.md`.
- A: (Grok Bot, 19:27) saved ZBZ price list (36e988e). Brain sync filed 3 Drive items (see [[Drive Library]]).
- A: No 5 Dec daily-search funnel queue/handoff file on the box (the 08:00 handoff is the Deal Inbox scan).
### [[2026-12-04]]
- D: 04:10 (Eran, "כן", relayed by Grok Bot; quoted in the Deal Analysis file) [decision, verified file]: approved rerunning [[1618 Iowa St]] with the ZBZ written bid as official rehab and updating the …
- Owner: [verified email] Tal (deals@) 3 Dec 23:52 Israel to Keon (ZBZ): will review the bid with partners and reply after hearing from the landlord's broker. 4 Dec 00:13 Israel to [[Zac Canull]]: asked him …
- Owner: [verified email] No mail sent from deals@ since 4 Dec 00:13 Israel (Tal → Zac). No reply yet to [[Jessica Bischoff]] (1618 Iowa), [[DeVonte Harris]] (Near Eastside) or Keon's 05:03 follow-up.
- C: ([[Deal Analysis]], 04:13) [verified file] [[1618 Iowa St]] ZBZ estimate 932 (3 Dec, $75,480, valid 30 days) recompute, with the $8,000 JV fee: לא עוברת at the $90k ask or at $65k.; Run A (bid …
- C: ([[Deal Analysis]], 04:16) [verified file] ZBZ bid review: $75,480 is reasonable for the written scope; "Permits and dump fees" $5,300 and "gutters + pressure wash" $1,325 are high; "Basic Punch" …
- C: ([[Deal Analysis]], 08:54) [verified file] [[5976 S Randolph St]] (46227, ask $150k, daily search run 8510fdcd): flip passes at the ask only on a 1-comp ARV of $272,000 (profit $30,502, 15.85% …
- C: (Deal Analysis, 08:54–08:55) [verified file] other queue items: 1462 Standish dropped (sold 3 Dec at $88k, stale queue row); 3618 Ferncliff Ave dropped (already analyzed 23 Nov, REJECT at $183k ask).
- A: (broker-reply watch 09:00, broker-replies-log.md) [verified email]; [[Zac Canull]] 03:40 Israel: in Phoenix; can do a call Fri 5 Dec; asks for the property info.; [[Steele Kruzel]] 01:27 Israel …
- A: Daily search 4 Dec 08:00 (run 8510fdcd, zip 46227): 3 queued → 1 analyzed, 2 dropped. No funnel handoff file; queue at `/home/box/shared/deal-outcomes/funnel-queue-2026-12-04.json` (08:31).
- A: deals@ otherwise: OpenBuyersList / unmatchedoffers Atlanta blasts only. Deals calendar 3–14 Dec: empty. GitHub: no PR merged or updated since #411.
- A: [verified email] [[Keenan Mulherin]] (GPC) 22:37 Israel: 2296 Farley Ct, East Point GA 30344, 6/3, 1,908 sf + 1,000 sf finished basement, 1960 brick ranch, 0.49 ac, $155,000, his ARV $360–390k, rent …
- A: [verified email] Abel Sencion (GPC) 19:24 Israel: walkthrough invite "today 3pm" for 975 Clarion Way, Lawrenceville GA 30044 ($339k, 4/2, 2,772 sf, ARV est. $460k, close by 27 Dec) and 71 Herbert …
- A: [verified email] Jay Jason (elitepropertysupports) 23:06 Israel follow-up "Any feedback on Atlanta?" on the 30311 2/1 brick off-market (thread 1a2418bccea09116). Other Atlanta blasts: New Western …
- A: Deals calendar 4–14 Dec: empty. GitHub: no PR merged or updated since #411.
### [[2026-12-03]]
- D: [verified GitHub] The 2 Dec 23:06 JV-fee decision is now live on the site: PR #410 "Count a saved JV closing fee in the site's deal numbers" merged 23:25 (482050cd) and PR #411 "Show a saved JV …
- D: 13:24 (Eran) [decision] on [[1606 Ringgold Ave]]: "המטרה היא להחזיר לטווח ארוך ולעשות brrr" — the goal is a long-term hold via BRRRR.; Grok Bot's reply: for BRRRR, 5/3 gives the highest MAO $152,200 …
- D: 13:37 (Eran, voice call, re [[1606 Ringgold Ave]]) [decision]: "התאמה לפוקט הספציפי, לרחובות הספציפיים. הטווח הזה רחב מדי... המנתח עסקאות שלנו אמור לדעת להתייחס להרבה פרמטרים ולהביא את המספר המדויק …
- Owner: 12:13 / 12:56 (Eran, via Grok Bot, per the Deal Analysis files): asked what happens to [[1606 Ringgold Ave]] as a 5/3 and as a 4/3.
- Owner: 10:40–10:41 (Eran) asked whether Grok Bot could use a Privy account if he gets one, and whether Privy might block access. [verified web] Grok Bot checked Privy's Terms (updated 5 Jun 2026): they …
- Owner: [verified email] 19:48 [[Paul Scherrer]] (msg 1a23d0601dd94ee6, thread 1a21d0127c2ff5aa): great meeting Tal on Tuesday (1 Dec); exploring on/off-market homes for the buy box; asks patience. Reported …
- Owner: [verified email] 18:27 and 19:08 [[Terrance Shelton]] (thread 1a21958fe29260cc): sent a property sheet (Atlanta 3/2.5, 2,516 sf, 1986, ask $160k, rent est. $2,100, $25k rehab allowance, one HVAC to …
- Owner: [verified email] 22:44 [[DeVonte Harris]] (msg 1a23da6a1a529bed, thread 1a22d8c0b333b05c): sorry we didn't connect; asks whether we buy in the Near Eastside of Indianapolis, ARV there $140–150k. …
- Owner: deals@ otherwise: Atlanta wholesaler blasts (Ebony/simplerealty, Annabelle Furr/New Western, Khalil Sutton, Unmatched Offers, AO Investments, Joe Homebuyer), vendor promos. No sends from deals@ since …
- C: ([[Deal Analysis]], ~12:30) [verified file] [[1606 Ringgold Ave]] 5/3 conversion (dining room + loft as bedrooms 4 and 5, baths unchanged), asked by Eran 12:13 "אם אני הופך אותו ל5/3?": לא עוברת at …
- C: ([[Deal Analysis]], ~13:00) [verified file] [[1606 Ringgold Ave]] 4/3 conversion (dining room only), asked by Eran 12:56 "ואו זה 4/3": לא עוברת.; 4/3 (rent est. $2,450, rehab mid $36,917): official …
- C: ([[Deal Analysis]] 13:53) [verified file] 1606 Ringgold ARV refine (3/3 as-is): ARV $319,800 point, range $307,400–$333,000, grade C (+$5,000 vs 2 Dec $314,800). 11 Q4 comps from the last 12 months …
- C: (Grok Bot 13:32–13:36, voice requests) comparison card 3/3 vs 4/3 vs 5/3 posted; comp list for the old $314,800 ARV (1525 Leonard $282.5k 25 Nov, 1602 Leonard $275k 15 Jun); big-five check: on photos …
- A: ([[Indianapolis Market Research]] 09:52) [verified a32ff3b + log] Final "Indy meeting replies watch" close-out: one Hebrew summary sent to Eran in its chat; routine (indy-range-replies-watch) paused …
- A: (Broker-reply watch 08:55, broker-replies-log.md) [verified email] [[Chris Shephard]] (Shep Quality Construction, GC) replied 2 Dec 00:02 Israel wanting a call; Tal answered from deals@ 3 Dec 01:27 …
- A: deals@ inbox since 23:16: new Atlanta pitches only (Keenan/GPC Mableton 3/2.5 and Lawrenceville 3/1.5 on 2 Dec; Onyekachi Lithonia 30058 $195k; Vlancia SW Atlanta 4/2 $195k; Sydney/supastar blasts …
- A: No 3 Dec daily-funnel handoff file on the box as of 13:22 (last: deal-analysis-handoff-2026-12-02-funnel.md). [reported gap; the run may live only on the site]
- A: Deals calendar 2–12 Dec: empty.
- A: 08:08 (Grok Bot) status summary to Eran: listed OI-JVFEE-0212 as done and OI-DAILY-SEARCH-INTERRUPT as still open (consistent with [[Open Items]]).
- A: 08:57 (Grok Bot) handed [[Deal Inbox]] the [[Terrance Shelton]] reply (thread 1a21958fe29260cc, received 2 Dec 15:41: confirms price and permission to share address/photos/condition, offers a copy of …
- A: Evidence for OI-JVFEE-0212: Grok Bot chat 2 Dec 23:40 records PR #411 (457e8b6) merged after Eran's explicit approval.
- A: (Indy broker reply watch, 20:57) logged Paul's reply in /home/box/shared/indy-trip/broker-replies-log.md.
- A: (מזכירה 20:00) evening open-items reminder to Grok Bot (44 items); no action by the secretary.
- A: GitHub hsdeals-claude-code: no PR merged or updated since #411 (2 Dec). Deals calendar 3–13 Dec: empty.
- A: Drive: filed 1 Google Doc in עסקאות: [1606 Ringgold Ave — ARV מחודד $319,800 (3.12.2026) — לא עובר](https://docs.google.com/document/d/1iQMn8C9ZfgqYhWEO5f0O9bKU0zueS0tgPOGh6maBz5w/edit); index line …
### [[2026-12-02]]
- D: 07:56 [decision, verified file]: Eran on [[3457 N Hartman Dr]]: "analyze and upload". Deal Analysis posted it at 08:11 to existing site deal `03b469b0` (regular list). Source …
- D: 08:19 [decision, verified file]: one-time owner approval to also put Hartman on Urgent Indy Deals, "No standing rule". Re-POST at 08:20 with manualRequest true, HTTP 200. Source …
- D: 10:00 [decision, verified vault 4baa1f5]: Eran on [[1606 Ringgold Ave]]: "אני צריך גם ניתוח" (relayed by Grok Bot). Full re-analysis done; site deal `8fe01409` updated.
- D: 21:08 [decision] Eran: "תשאיר מעקב". The Indy outreach replies watch (33 contacts from 29 Nov) keeps running with no end date (Grok Bot removed the Dec 1 deadline and resumed it).
- D: 22:03 [decision] Eran: the deal analyzer doesn't estimate ARV like a professional appraiser. He sent [[Skill Hunter]] to find skills that make it the most accurate US deal analyzer. 22:10: approved …
- D: 22:11 [decision] Every rent comp is labeled ASKING or LEASED with its source, and leased comps are favored (agent-rules 071ba39). A comp spread above 15% can be legitimate, so a skill judges it; no …
- D: 22:12 [decision] The value of an extra bathroom in comp adjustments must first be checked against real Indianapolis paired sales.
- D: 22:13 [decision] Re-check [[1618 Iowa St]] to the most accurate number possible. 22:40: approved overwriting all 1618 site fields with the new numbers.
- D: 22:43 [info from owner] 1618 Iowa: the 2nd bath comes from splitting the existing large bath (plumbing on both sides), so the $90k contractor rehab already includes it, not at full price.
- D: 23:06–23:09 [decision] (Eran in Deal Analysis chat, relayed): a JV partner fee (e.g. $8,000 he takes) is a transaction expense, and the site calculation must count it too.
- C: ([[Deal Analysis]] 08:11) [verified file] [[3457 N Hartman Dr]] (46226, IWB, also forwarded by Steele) לא עוברת at $94,900 or at 15% off.; ARV $165,900 (3 comps within 3 months). Rent $1,648. Rehab …
- C: ([[Deal Analysis]] 08:18) [verified file] [[2116 N Arlington Ave]] (46218, IWB $99,900) לא עוברת: ARV $119,600 (very low confidence), rehab mid $74,300, trial MAO $11,000 (89% off). goodPotential is …
- C: ([[Deal Analysis]] 10:08) [verified file] [[1606 Ringgold Ave]] לא עוברת at $229,900 or at 15% off.; ARV $314,800 (low confidence). Rent $2,675.; MAOs: $15k flip $208,300 (9.4% off), official …
- C: ([[Deal Analysis]], daily funnel) [verified file] Avon 46123: [[2026-12-02 Avon funnel 46123 (2)]], 708 Caesar Ct ($515k) and 372 Foxboro Dr ($739k). Both לא עוברים, neither has goodPotential, and …
- C: ([[Indianapolis Market Research]] 01:36) [verified file] [[1618 Iowa St]] market/ADU/rents:; Market: 46203 is balanced and softening (MOS 5.6, DOM 37).; ADU: a garage ADU is allowed by right, but the …
- C: ([[Deal Analysis]] 22:22/22:47) [verified file] [[1618 Iowa St]] full re-analysis with the 3 new skills: לא עוברת at the $90k ask or at $65k on Eran's $90k rehab. Main site fields (3/2 above grade …
- C: ([[Deal Analysis]] ~23:15) [verified file] 1618 Iowa with an $8,000 JV fee: official MAO $41,200, $15k $54,500, trial $43,500, BRRRR $43,400; at $65k flip profit $3,145. Applies to this deal only …
- C: (Grok Bot executor 22:26) [verified file] Real Indy paired sales (3,187 renovated MLS sales, 24 zips, Dec 2025–Dec 2026): an extra full bath (1→2) is worth about $20k. That matches the engine's flat …
- C: (Grok Bot executor 21:40) Property managers near 1618 Iowa (46203), phones re-checked: /home/box/shared/indy-trip/property-managers-46203.md (also see [[Indy Property Managers]]). Nobody was …
- A: ([[Deal Inbox]]) 08:00 scan → `deal-outcomes/deal-analysis-handoff-2026-12-02.md` (Hartman URGENT, Arlington; FYI 2906 Horse Shoe 4th source $119k). Reported to the owner at 08:04 [reported, Indy MR …
- A: (Grok Bot) daily funnel → `deal-analysis-handoff-2026-12-02-funnel.md` (46123 two items; 46142 zero; 46140 timeout). Reported Steele's terms at 08:56 and the Hartman analysis [reported, Indy MR log].
- A: ([[Indianapolis Market Research]]) 09:55 replies watch: nothing new to re-report. Logged IWB Edgewood, Martinsville, Arlington, Hartman (c0553bd).
- A: ([[Deal Analysis]]) calibration: added 3742 Payton Ave (pending_owner).
- A: [[Grok Bot]]: launched a site-only cloud agent (23:10) so the site calculator counts the JV partner fee as a deal expense. No PR yet; merging needs Eran's approval.
- A: RapidAPI watch 09:04: 199 calls used of 6,000 (resets 27 Dec); zillow_search 134 calls on 29 Nov.
- A: Indy outreach replies watch 21:52: no new replies or bounces on the 33 threads. Its check is now a saved script.

## Where to look (folder map)
[[00 Profile]] rules/criteria · [[Open Items]] tracker · [[Canonical Sources]] · [[Decisions Log]] · [[conventions]] · Agents/ bot logs · Projects/ project notes (pipeline: [[Deal Pipeline - How It Works]], criteria differences: [[Criteria Map]]) · Notes/Daily/ daily notes · Deals/ one note per property · Markets/ Atlanta + Indianapolis zip notes · Contacts/ · Meetings/ · Learning/ course notes · 00 Inbox/ · _system/ tooling. Box-only rules: `/home/box/shared/agent-rules/`. Outreach replies: `/home/box/shared/indy-trip/broker-replies-log.md`.

## Gaps in sources
- bot 'Deal Inbox' has no readable profile.json
- bot 'Deal Analysis - שיטת ניתוח' has no readable profile.json
- bot 'Deal Inbox & Outreach' has no Agents/ note

---
type: memory
generated: true
tags: [memory]
---
# 00 Memory — compressed team brain
Generated 2026-12-11 22:58 Asia/Jerusalem from commit 08538bf 2026-12-11 22:55 by `_system/scripts/build_memory_file.py`. Do not edit by hand (overwritten every run).
Read this first. If a topic is missing, search the vault (folder map at the bottom), then answer.

## Bots (15)
### Grok Bot — [[Grok Bot]]
- Role: main coordinator; coordinates the other bots, the deals site/pipeline, the vault and Drive library; talks to the owner (chat + voice).
- Rule: Content Insights studies content in depth and sends action plans to Grok Bot, which proposes to the owner; video study only with approval (owner, 2026-11-17).
- Latest log (2026-12-11 (follow-up 2, Grok Bot chat v2 dump #5847-5930)): 08:00 funnel hit a Supabase/Cloudflare 500 outage (46201 done, 4 deals queued; 46208 stuck); waiting for Eran's OK to resume (OI-FUNNEL-46208-1112). Answered Eran on Draper numbers (site vs 9 Dec engine), Nolan almost-pass, Acorn source/rehab, Stacie BRRRR. Built Steele reply cards under Eran's …
- Open: Register the 5 grok-trestle skills with all bots
- Open: Owner: connect Obsidian desktop/mobile via Obsidian Git (guide section 4)
- Open: Get the owner's answer on the 7 skill proposals and the two Avon queue items.
- Recent ([[2026-12-05]]): (Grok Bot, 19:27) saved ZBZ price list (36e988e). Brain sync filed 3 Drive items (see [[Drive Library]]).
- Last activity seen in vault: 2026-12-11
### Deal Analysis — [[Deal Analysis]]
- Role: Deal analysis bot.
- Job: Staged flow for each property: (1) ARV from closed comps, last 6 months, within half a mile, same type, filtered by condition, MEDIAN of adjusted prices, with adjustments for corner or noisy lots, busy roads (small, noted), lot size, exterior condition, garage vs street parking, school and park …
- Rules/data: `/home/box/shared/agent-rules/deal-analysis.md`, `/home/box/shared/zip-intel/<zip>.md`, `/home/box/shared/deal-outcomes`, `/home/box/shared/deal-outcomes/analyses`
- Rule: Tell the owner whenever Deal Analysis data is not fully certain or is hard to obtain, so he can compromise and still get the data (owner, 2026-11-13).
- Rule: Deep micro-location check (owner, 2026-11-17): when a deal shows high potential, [[Deal Analysis]] investigates the micro-area in depth before the verdict: which side of the highway or creek it is on, comps from the …
- Rule: Grok Deals shows only deals Deal Analysis has reviewed, at high quality: comps with notes, rehab breakdown, verdict, each comp's real time-to-sell, and whether it crosses a highway (owner, 2026-11-11).
- Latest log (2026-12-11 (follow-up 2)): - [[12163 Stacie Cir]] result detail: goodPotential only on homestead tax (rental 2% tax → BRRRR MAO $92,000); walkthrough checklist; zip-intel 46236 missing. [[6831 Caroline Ave]] detail (septic, spread flag 27%). Draper site vs 9 Dec engine comparison prepared for Eran.
- Last activity seen in vault: 2026-12-11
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
- Latest log (2026-12-10 (מסנכרון 22:53)): בנה ספירת עסקאות משקיעים לפי מיקוד מ-3 מפות שערן שלח, ובדק 5 מיקודים חדשים (46250, 46260 נוספו; 46256, 46259, 46202 לא). קבצים: `indy-trip/investor-deals-3maps-by-zip-2026-12-10.md`, `investor-rental-deals-map-by-zip-2026-12-10.md`, `new-zips-vetting-2026-12-10.md`.
- Last activity seen in vault: 2026-12-10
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
- Latest log (2026-12-09 (brain sync 22:50)): No new outputs found. Still missing: `zip-intel/46143.md` (OI-ZIP-46143-0812) and now `46074.md` (Carmel, requested by Deal Analysis; OI-ZIP-46074-0912).
- Last activity seen in vault: 2026-12-09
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
- Latest log (2026-12-11 (from sync 23:00)): 08:00 scan: 35 msgs; [[4378 Aldergate Dr]] to site + DA handoff; repeats skipped; Elia buy-box draft (sent 11:43 by Eran). Output `/workspace/inbox-2026-12-11/inbox-scan-2026-12-11.md`. Status: daily 08:00 scan running.
- Last activity seen in vault: 2026-12-11
### Eve Offer Replies — [[Eve Offer Replies]]
- Role: offer-campaign broker replies, siheholdings@gmail.com, read only; created 2026-11-28; Offer-reply tracker.
- Job: watch the siheholdings@gmail.com mailbox (connect it through your Gmail connector) for replies to those offer campaigns, from now on. First, sample a small set of recent campaign emails and replies to learn what they look like (subject patterns, sender name eve, typical broker responses: accepted …
- Latest log (2026-12-01 (sync 13:15)): On Eran's request built the 19-property broker-reply handoff for Deal Analysis (`/workspace/offer-replies/deal-analysis-handoff-2026-12-01.md`, log.csv updated 07:32, backup kept). Flags: Burton "$29,837" probable typo; Stone Rd two live offers. DA result: [[2026-12-01 Eve campaign broker replies …
- Last activity seen in vault: 2026-12-01
### מזכירה — [[מזכירה]]
- Role: Personal secretary.
- Job: keep the owner's notes and things-to-remember (e.g. where information is stored, such as: the Send Offers website data is saved on the owner's own computer), set time-based reminders via routines, track to-dos and follow-ups, and remind the owner when asked. Save every note to durable memory so it …
- Latest log (2026-12-10 — מזכירה): Owner (chat 15:51 Israel): "תסמן את כל המשימות כהושלמו". Closed 34 open items in [[Open Items]] (status set to done, closing note added, text kept, moved to History) and moved 8 already done/stale items to History unchanged. OI-BIGGERPOCKETS left under Open, unchanged. Also logged Eran's 08:27 pass …
- Last activity seen in vault: 2026-12-10
### Skill Hunter — [[Skill Hunter]]
- Role: finds and builds skills for every agent; starts searching the moment a new agent is created; created 2026-11-29; Skill hunter.
- Job: Your only job: make sure every agent on the team has the few right skills (reusable recipes) for its recurring work, built in the best possible way. (a) For each agent, review what it actually does (its description, its rules file, recent work in the vault Agents/<name>.md under …
- Rules/data: `/home/box/shared/obsidian-vault`, `/home/box/shared/skills-proposed/<slug>.md`, `/home/box/shared/skills-proposed`, `/home/box/shared/content-insights/skill-recommendations-2026-11-29.md`
- Latest log (2026-12-10 (from sync 22:53)): - [decision] Eran 16:32: every calculation-method question is routed to Skill Hunter (it holds Eran's instructions), not to Eran. 16:48: review the Indy half-bath values ($3K/$4.5K). 18:44: new appraiser skills install directly without Eran's approval; 5 installed ~18:46 (backups …
- Last activity seen in vault: 2026-12-10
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
### Appraiser (שמאי) — (no Agents/ note)
- Role: Residential appraiser agent.
- Job: give a market value / after-repair value (ARV) for any property the way a licensed US residential appraiser would (sales comparison approach, URAR/UAD, Fannie Mae and USPAP practice): comp selection (proximity, recency, same construction era about +-10 years from year built, same or similar …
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
- New: OI-STACIE-1112 (offer or pass, deadline 12/16), OI-ALDERGATE-1112 (analysis pending), OI-CLEARVIEW-COMPS-1112 (cross-township comp question → Skill Hunter). — [[2026-12-11]]
- New in follow-up 2: OI-STEELE-REPLIES-1112, OI-FUNNEL-46208-1112, OI-UPLOAD-DNP-1112, OI-DRAPER-NUMBERS-1112. Notes added: OI-STACIE-1112, OI-ACORN-1012, OI-NOLAN30-ALMOST-1012 … — [[2026-12-11]]
- Notes added: OI-ACORN-1012 (Steele email exchange), OI-CLUBVALLEY-1012, OI-NOLAN30-ALMOST-1012, OI-SUPABASE-CLEANUP-1012, OI-WIDERERA-RECHECK-1012, OI-HALFBATH-INDY-1012 — no closing evidence. … — [[2026-12-11]]
- Verification found only OI-BIGGERPOCKETS open (untouched). New: OI-ACORN-1012, OI-CLUBVALLEY-1012, OI-NOLAN30-ALMOST-1012, OI-WIDERERA-RECHECK-1012, OI-SUPABASE-CLEANUP-1012, OI-HALFBATH-INDY-1012. … — [[2026-12-10]]
- Closed: OI-NOLAN-46201-0812. New: OI-AGENTS12-0912, OI-PASADENA-0912, OI-BRETTON-0912, OI-ZAYN-0912, OI-ZIP-46074-0912. See [[Open Items]]. — [[2026-12-09]]
- New: OI-BLUEPINE-0812, OI-NORTHGATE-0812, OI-NOLAN-46201-0812, OI-ZIP-46143-0812. Closed: none. Staled: none. See [[Open Items]]. — [[2026-12-08]]
- OI-PEAR-0512: offer deadline (8 Dec 01:00 Israel) passed; no offer sent from deals@; no Eran decision. Left open for Eran. — [[2026-12-08]]
- New: OI-HARTMAN-0712, OI-RICHARDT-0712, OI-SCREEN-TAX-GATE-0712, OI-CAPITOL-0712, OI-DOM-SCALE-0712. Staled: OI-GOODPOT-2711. See [[Open Items]]. — [[2026-12-07]]
- OI-PEAR-0512: offers due tonight 01:00 Israel (6 PM ET); no Eran decision or mail found. — [[2026-12-07]]
- Still awaiting Eran: OI-PEAR-0512 (131 Pear St SE), OI-SUPABASE-IO-0512, OI-DEALMSG-TABLE-0512, OI-SITE-VIEWS-0512 (browser confirmation of two views), plus older waiting-owner items in [[Open … — [[2026-12-06]]
- 7 Dec 08:00 run is the test for #399 (46229 resume, exception rows). OI-PEAR-0512 offer deadline Tue 8 Dec 01:00 Israel. Still awaiting Eran: OI-SUPABASE-IO-0512, OI-DEALMSG-TABLE-0512 … — [[2026-12-06]]
- New: OI-PEAR-0512, OI-CHESTER-0512, OI-SUPABASE-IO-0512, OI-DEALMSG-TABLE-0512, OI-SITE-VIEWS-0512. Closed/staled: none. See [[Open Items]]. — [[2026-12-05]]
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
### [[2026-12-11]]
- D: 11:43 (card, via Grok Bot) [decision]: send the Indy buy-box block (signed Tal) to [[Elia Santiago]] (Hoosier Flippers), reply to "Reconnecting" thread 1a260773fe42f042. Sent 11:43 (msg …
- D: 16:57 (chat, #5877, "כן" ("yes")) [decision][verified chat]: Grok Bot asked (#5876) whether to send Steele's 3 new Indy deals to Deal Analysis, Stacie first because of the 12/16 deadline; Eran …
- D: 16:57-17:38 (chat, #5894, "אז בוא נענה לו על כל השלוש. אל תגיד שקיבלנו גם מIWB. רק נסביר לו את הניתוח. לגבי STACIE CIR חכה עם מענה עליה" ("let's answer him on all three; don't say we also got it from …
- D: 16:57-17:38 (chat, #5900, "תחתום בטל. תשאל אותו בכל אחד בנפרד בנוגע לניתוח שלנו האם אנחנו מפספסים משהו ואיך הוא הגיע למסקנות שלו. שלא ישתמע באף אחד מהמיילים שאני רוצה שילך לשם לראות בעצמו כרגע." …
- D: 16:57-17:38 (chat, #5912, "בעיינ צריך לכתוב לו את כל זה... גם להסביר לו את הניתוח בהנחה שבאמת רק 10K שיפוץ. וגם לשאול אותו איך הוא ניתח" ("we need to write him all of this... also explain the …
- D: After 17:38 (chat, #5921, "עכשיו בוא נעשה אצלם אותה עבודה כמו באקרון" ("now let's do the same work for them as for Acorn")) [decision][verified chat]: Clearview and Pennsylvania reply cards rebuilt …
- Owner: [[807 Acorn Woods Dr]]: Tal (deals@, 17:38) walked Steele through our underwriting (ARV ~$232K; flip MAO ~$119K base, ~$134K if roof/HVAC OK, ~$149K on Steele's $10K light scope). Steele replied …
- C: [[12163 Stacie Cir]] (46236, IWB via Steele, ask $144,900): PASS – FLIP ONLY (thin). ARV $289,000 (manual tier-matched set; engine $299,000 medium), rehab $58,500; flip MAO $147,900 (above ask) …
- C: [[3319 Clearview Dr]] (46228, Nuparadox via Steele, ask $170,000): DOESN'T PASS. ARV $275,600 grade D (0 comps pass gate; same-plat Candlelite Village sales are Pike Twp, subject Washington Twp) …
- C: [[2151 S Pennsylvania St]] (46225, Simple Quarters via Steele, ask $139,900, MLS 22139028): DOESN'T PASS. ARV $155,400 grade D (best-indicator), rehab $71,700, rent $1,215; flip MAO $27,300 (80.5% …
- A: [[Deal Inbox]] 08:00 scan (35 msgs since 10 Dec 07:50): 1 buy-box deal → [[4378 Aldergate Dr]] (Decatur 30035, [[Olympian Assets]] David Choi, $119,000) added to site (d3df734e) + handoff to Deal …
- A: [[Deal Analysis]]: 3 full analyses above (rules 9bb72c9, engine 2026-11-24). Aldergate not analyzed yet. Calibration file `deal-engine/data/calibration/indy.jsonl` updated.
- A: New in deals@ after the morning scan (for tomorrow's scan, not analyzed): [[Steele Kruzel]] 22:06 2224 Mellen Rd (Wayne Twp, 2/1 ranch <$90k), 22:15 1409 Douglas Ln, Anderson 46017 ($110k, New …
- A: [[Grok Bot]] daily funnel 08:00 (#5870): Supabase returned Cloudflare 500 and `funnel-run-next-zip` health did not answer. 46201 pulled on retry (46205 timed out first), screen 36/36, 4 deals into …
- A: [[Grok Bot]] (#5869, #5887): asked Eran whether to post 6831 Caroline, 3319 Clearview and 2151 S Pennsylvania to the site as "doesn't pass" — no answer in the dump. → OI-UPLOAD-DNP-1112
- A: [[Deal Analysis]] Stacie extra (#5892): goodPotential YES only on the current homestead tax; land contract $206,900; owners Koropoulis family, seller is the wholesaler Grise Home and Property Group …
### [[2026-12-10]]
- D: 11:00 (card, via Grok Bot): price-only rule — keep an earlier analysis (<6 months) when only the ask changed; full re-run only on a real change or an incomplete prior. Rules commit 575f9cd. Same …
- D: 11:38 (widget, via Grok Bot): post the full-cosmetic rehab for [[1217 W 31st St]] (rehab $95,800) — posted 11:41, now DOESN'T PASS (flip MAO $50,000, BRRRR $60,300).
- D: 11:54-11:55 (via Grok Bot): construction-era comp rule, ~±10 years of subject year built ("you can't compare properties 100 years apart in build year"). Commits 563a1e9, 542e983. 12:06: recheck every …
- D: 13:20 (card): [[1152 Churchman Ave]] was deleted from the site on purpose and stays off; replaces the 13:19 approval to update it to ARV $351,900.
- D: 15:49: refresh the Almost-pass ARVs. 16:04 (card): Supabase DB at 491/500 MB — back up and delete 224,919 excluded funnel_comps rows (Nov 10-15), clear stale listing_page_cache and expired …
- D: 16:09 then 16:22 (cards): [[3899 E Bretton Woods Dr]] DOESN'T PASS; final = Downie-vetted revision: built 1959 (DeKalb), ARV $373,400 C, flip MAO $180,900, BRRRR MAO $95,800 (16:09 numbers ARV …
- D: 16:16 (chat): out-of-window comps may enter the ARV median when nothing closer exists (commit 9d94bfd). [stale] 18:44 — superseded: widened comps (NABPOP age table ±5/±10/±15/±20/±25) are supporting …
- D: 16:18 (card): post Almost-pass refresh: [[4436 Malibu Dr]] ARV $275,000 C, ALMOST PASS, flip MAO $157,100; [[4619 N Richardt Ave]] ARV $179,000 D, DOESN'T PASS, flip MAO $70,300.
- D: 16:24 (chat): pre-approved posting the wider-era ARV redo for [[4026 W 141st St]], [[3350 N Gladstone Ave]], [[2860 S Rybolt Ave]] (posted 16:31-16:55).
- D: 16:27: Appraiser rule table approved (contract-date age, style/effective-age era, C2/C3 split, basement default test, GLA/time recalibration, MLS fallback range, bath $20k flat). Commit e1a29f7.
- D: 16:32 (chat): every "how do we calculate X" question goes to [[Skill Hunter]], not to Eran. Commit f6ba108.
- D: 16:48 (card): 3350 N Gladstone off Almost pass; 4026 W 141st to conservative single-comp ARV $650,200 (flip MAO $221,700, DOESN'T PASS); full bath $20,000 flat; Atlanta half bath $10,000 flat …
- D: 18:44 (Appraiser chat): new appraiser skills install directly without asking Eran. 5 skills installed ~18:46 (backups `/home/box/shared/skills-backup/2026-12-10/`). 18:45: removed the automatic …
- D: 19:05 (card): Longleaf and Southport off Almost pass (already logged by Grok Bot, 1789eaf) + fix 3 bucket bugs + filters.
- D: 19:30 / 19:38 (chat + card): PR #423 scope extended (Pruitt no-offer fix, newest-per-address dedupe, unanalyzed rows behind a toggle, Source filter); Grok Deals page removed from the Grok sidebar …
- D: 20:26 (chat): full read-only audit of the deals site by a cloud agent. 20:46 (chat): fix all 21 findings; rental cash flow uses the BRRRR post-rehab refi loan from ARV; Grok ARV/rehab, one stored …
- D: 20:57 (chat): add Indy zips 46250, 46202, 46259, 46256, 46260 unless bad areas (overrides "no new zips" for these five). Result ~21:06: 46250 and 46260 added to public.funnel_zips (flips only …
- D: 21:16 (via Grok Bot): full analysis of [[6831 Caroline Ave]] (46220) — DOESN'T PASS.
- D: ~21:08-21:15 (chat, #5861, "תחפש עסקאות בזיפים החדשים" ("search for deals in the new zips")) [decision][verified chat]: search 46250 and 46260 now. Result (#5867): 106 for-sale properties scanned, 0 …
- Owner: [verified email] [[Zac Canull]] 18:43: 3919 Winthrop tenant pays $1,600 ($1,550 rent + $50 PM; was $1,800 in 2024-25); 3949 Winthrop ~ $1,650 (3/2). Tal (deals@) replied 21:01 with thanks. Dec 9 …
- Owner: [reported] Eran sent 3 investor-deal map screenshots (probably Privy) → Indy MR built per-zip counts (`indy-trip/investor-deals-3maps-by-zip-2026-12-10.md` …
- Owner: [verified email] New inbound not yet analyzed: 530 Club Valley Dr, Stockbridge GA 30281 (Olympian Assets, $135,000; Deal Inbox handoff 2026-12-10), 4378 Aldergate Dr Decatur 30035 ($119,000, Olympian …
- C: [verified file] Nolan-30 list ([[2026-12-10 Nolan list (30)]]): ranks 11-30 screened, 15 full runs uploaded (HTTP 200, one row per address). ALMOST PASS: [[730 E Morris St]] (flip $182,700, 13.0% off …
- C: [verified file] [[807 Acorn Woods Dr]] (IWB, $159,900; walkthrough 12/15, offers 12/16): DOESN'T PASS — ARV $232,400, rehab $41,800, flip MAO $118,700 (25.8% off), BRRRR/trial $101,400.
- C: [verified file] [[646 E 51st St]] (Zac, $174,900): DOESN'T PASS — ARV $293,300 D, flip MAO $137,100 (21.6% off). [[6831 Caroline Ave]] ($194,900): DOESN'T PASS — ARV $315,300 C, flip $134,200 (31.1% …
- C: [verified file] Era recheck (18 site deals): verdicts mostly unchanged; 4026 W 141st (built 1840) had no same-era comps → conservative $650,200. Wider-era posts: 2860 S Rybolt ARV $213,900 D, flip …
- C: [verified GitHub] Deals site PRs merged today: #421 5cce06c (08:44), #422 def7305 (09:46), #423 15c796a (19:42), #424 4c3a8de (21:06), #425 e8f0aa8 (21:07), #427 9e868ca (21:07). #425/#427 were …
- A: [[Deal Inbox]] — 08:00 scan: handoff with 807 Acorn Woods (IWB) and 530 Club Valley (Olympian).
- A: [[Deal Analysis]] — Nolan-30 (15 full runs, uploads by 08:58), prior-analysis audit, Draper restore, 1217 full cosmetic, era recheck (18), Almost-pass refresh, wider-era redos, 3899 Bretton Woods (2 …
- A: Appraiser / [[Skill Hunter]] — Appraiser rule table, bath study (`research/indy-bath-paired-sales-2026-12`), 5 appraiser skills installed, era widening skill `comp-era-and-style-screen`.
- A: [[Grok Bot]] — site data fixes (Longleaf/Southport), PRs #423-#427 via cloud agents with click tests, site audit, zip additions 46250/46260.
- A: [[Indianapolis Market Research]] — new-zips vetting and investor-deal maps by zip.
- A: Other bots (Atlanta MR, Contract Desk, Zip Intel, Content Insights): no shared outputs found; מזכירה: 15:51 closed all tasks (d1091dd).
### [[2026-12-09]]
- D: [decision] 15:57 (Eran, direct in chat to [[Deal Analysis]]): ZBZ bid 12/2026 (estimate 932, $75,480) is the confirmed primary reference for Indy rehab pricing; [[Levi Jacobs]]' 1618 Iowa ballpark …
- D: [decision] 18:06 (deals@ Sent, signed Tal, msg 1a25b8e28e2ce3f1): told [[Nolan Lamkin]] that [[2402 E 16th St]] is hard to make work near the current price unless the walk-through shows a much …
- Owner: [verified email] Nolan Lamkin 17:29: agrees with $240k ARV; comps split by side of Brookside Pkwy; seller disclosure says "unknown" on roof/HVAC/water heater/panel; the $70–80k scope is not written …
- Owner: [verified email] Nolan 18:16/18:32: sent his ranked list of current Indy investment listings (`deal-outcomes/leads/2026-12-09/Lamkin_12.9.26_Indy_Flip_Rankings.xlsx`, 42 rows, his ARV notes). Tal …
- Owner: [verified email] [[Zac Canull]] 06:26 circled back; Tal 14:40 said the earlier property is no longer relevant and asked for his deals; Zac 17:37 sent 3916 Winthrop ($113,900; he and his partner own …
- Owner: [reported] Eran asked questions on 2402 E 16th at 14:35 and 15:52 (DA file headers); the 12-listing batch was relayed to DA by Grok Bot (summary header).
- Owner: [verified file] Levi Jacobs' 1618 Iowa ballpark was received (`/workspace/iowa-estimate/ballpark-1618-iowa.xlsx`): $64,860 total, no line prices. ZBZ vs Levi: ZBZ +16.4% raw, +7.8% scope-matched …
- C: [verified file] [[2402 E 16th St]] (46201, Nolan relaying an assignor at $92,500; also MLS 22110551 Active $109,900): doesn't pass in every version. v1 (gut rehab $188,700): flip MAO $29,800. v2 …
- C: [verified file] [[1661 N Pasadena St]] (46219, [[Invest With Ben]] $109,900 cash or land contract $129,900/$19,500 down): doesn't pass. ARV $183,500 (medium; seller says $180k), rehab MID $37,600 …
- C: [verified file] Zac + Nolan lists ("agents-12" batch, 21:34–22:34): 12 Indy listings fast-screened, 8 full analyses; research only, nothing posted, nobody contacted. Results: [[1613 Draper St]] PASS …
- A: [[Deal Inbox]] — 08:00 scan: handoff `deal-analysis-handoff-2026-12-09.md` (1661 N Pasadena, 2402 E 16th, 3899 E Bretton Woods Dr Decatur 30032). Sent log: Zayn Khan reply drafted, not sent (waiting …
- A: [[Deal Analysis]] — 1661 Pasadena and 2402 E 16th full analyses (v1, v2, v3, north side, Eran's two questions); recorded the ZBZ/Levi rule (7c8d222); agents-12 batch (12 screened, 8 full). Engine …
- A: Other bots (Atlanta MR, Contract Desk, Zip Intel, מזכירה, Content Insights, Indy MR): no shared outputs or vault commits found since last sync.
### [[2026-12-08]]
- D: [decision] 08:19–08:20 (Eran, sent from the approval card; source `deal-outcomes/wholesaler-sent-log.md`, deals@ Sent): buy-box block + call invite to Esther (Ojuolape Esther, Atlanta wholesaler) …
- D: Dec 7 deals-site layout decisions (16:12/16:16/16:58) and the 17:53 ARV-confidence approval were checked: already in [[Decisions Log]]; not duplicated.
- C: [verified file] [[9206 Blue Pine Dr]] (IWB, 46231, ask $164,900): doesn't pass. BRRRR MAO $76,000 (53.9% off), flip $104,400 (36.7% off), trial $76,100; ARV $241,000; school avg 3.33 alert. Kill …
- C: [verified file] Dec 8 funnel 46239 / 46143 (Greenwood): 10 queue items, 0 Pass, 0 Almost pass, 10 Doesn't pass. Only [[585 Northgate Dr]] got a full analysis: BRRRR MAO $110,300 (41.9% off); flip …
- A: [[Deal Inbox]] — 08:00 scan: handoff `deal-analysis-handoff-2026-12-08.md` (9206 Blue Pine, site id 8408a201). Sent log updated for the two card-approved sends.
- A: [[Deal Analysis]] — full analysis of 9206 Blue Pine and 585 Northgate; fast pass on 9 more Greenwood/46239 listings; calibration file touched, no candidates added (Johnson County comps gate returned …
- A: deals@ (read only): [reported] [[Nolan Lamkin]] 20:06 offered a 46201 inner-ring full gut, $92,500 by assignment (also on MLS), rehab $70–80K+ (their contractor), his ARV ≤ $240K vs wholesaler's …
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

## Where to look (folder map)
[[00 Profile]] rules/criteria · [[Open Items]] tracker · [[Canonical Sources]] · [[Decisions Log]] · [[conventions]] · Agents/ bot logs · Projects/ project notes (pipeline: [[Deal Pipeline - How It Works]], criteria differences: [[Criteria Map]]) · Notes/Daily/ daily notes · Deals/ one note per property · Markets/ Atlanta + Indianapolis zip notes · Contacts/ · Meetings/ · Learning/ course notes · 00 Inbox/ · _system/ tooling. Box-only rules: `/home/box/shared/agent-rules/`. Outreach replies: `/home/box/shared/indy-trip/broker-replies-log.md`.

## Gaps in sources
- bot 'Deal Inbox' has no readable profile.json
- bot 'Deal Analysis - שיטת ניתוח' has no readable profile.json
- bot 'Appraiser (שמאי)' has no Agents/ note
- bot 'Deal Inbox & Outreach' has no Agents/ note

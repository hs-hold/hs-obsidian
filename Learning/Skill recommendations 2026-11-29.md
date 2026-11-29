---
type: note
created: 2026-11-29
updated: 2026-11-29
tags: [learning, skills]
---
# Skill recommendations — 29 Nov 2026

Skill-hunter pass for the ten H.S HOLDINGS agents, requested by Grok Bot (coordinator) on the owner's approval (voice call, 29 Nov 2026). Research and recommendations only. No skill was installed, changed or deleted, and no agent or profile was changed.

Sources skimmed: each agent's `profile.json`; vault `Agents/<name>.md` and recent vault git history; rules under `/home/box/shared/agent-rules/` and Contract Desk `standing-rules.md`; the four library skills in `/home/box/agent-data/workflows/`; the seven earlier drafts in `/home/box/shared/skills-proposed/`.

Rule used throughout: recommend few, only when a skill is one recipe for a recurring task the agent already does; do not restate a job description or a rules file.

## Short list by agent

### Grok Bot
1. **Weekly offers and pipeline metrics** (existing library: `weekly-offers-and-pipeline-metrics`) — This is already the Sunday 09:30 metrics routine; the skill is the count list, diagnosis and recap recipe so the weekly report stays consistent.

Nothing else recommended. Daily deal search is already a standing pipeline in `agent-rules/deal-search.md`. Routing, decision logging and approvals are in the coordinator description, so a skill would only restate them. Offer numbers, contracts and market research should stay with the specialist bots.

### Eve Offer Replies
1. **Eve campaign reply processing** (new draft: `/home/box/shared/skills-proposed/eve-campaign-reply-processing.md`) — The bot is new (28 Nov 2026) and already has live campaign threads; this recipe standardizes classification, the running log, draft-only replies, and US Eastern send hours, without touching Deal Inbox or MAO.

### Deal Analysis
1. **Offer and MAO calculation** (existing library: `offer-and-mao-calculation`) — This is the company recipe for the four numbers, both exits, MAO versus ask, and the criteria check. The bot's rules file stays the detailed method for comps, rehab, rent and posting; the skill is the decision frame to load before any offer number is recommended.

No further skills. Comp adjustments, Big-5 rehab, micro-location, good-potential flags and auto-post already live in the rules files. Contractor vetting is a different job.

### Atlanta Market Research
1. **Market zip screening** (new draft: `/home/box/shared/skills-proposed/market-zip-screening.md`) — Ranking zips against current flip and BRRRR criteria is the bot's core recurring task (first ranking 9 Nov 2026). The skill replaces the old starter model with a sourced, dated recipe and keeps Atlanta's paused status visible.
2. **Local rehab cost research** (new draft: `/home/box/shared/skills-proposed/local-rehab-cost-research.md`) — The bot already delivered Atlanta component costs (25 Nov 2026, Tier A/B $/sf). This is the repeatable method for a refresh, not a property-level repair estimate.

Atlanta is paused, so these are ready when the owner asks for a refresh or when the market is reopened. No third skill.

### Contract Desk
1. **Purchase contract protections review** (existing library: `purchase-contract-protections-review`) — This is the diligence checklist the desk was created to run (inspection exit, assignability, earnest money, wholesaler two-contract rule, price at or below MAO) before anyone recommends signing or sending earnest money.

The owner checklist in `agent-rules/contract-checklist.md` is still empty; the skill fills that gap for purchase and assignment contracts. Leases, lender papers and contractor agreements stay a general review under the desk's description. Contractor project management is not this bot's job.

### Zip Intel
1. **Zip intel research** (new draft: `/home/box/shared/skills-proposed/zip-intel-research.md`) — The standing rules file is only two lines, but the bot already maintains one file per buy-box zip. The skill is the update recipe: read first, do not overwrite, owner notes win, cite sources, watch city/township splits.

Not recommended: market-wide zip ranking (Market Research) or property MAO (Deal Analysis).

### מזכירה (secretary)
No skill recommended. Notes, reminders and to-dos are already the job description, and recent work (sync time, follow-up reminders, task-list reconciliation) does not need a separate recipe. Earlier proposals that named the secretary as a temporary runner — property-manager vetting and contractor meeting checklists — are not work she actually does; see "Better as a new bot" below.

### Indianapolis Market Research
1. **Market zip screening** (new draft: `/home/box/shared/skills-proposed/market-zip-screening.md`) — Same core job as Atlanta, and Indianapolis is the active market, so this is the ranking recipe to keep the buy-box map current.
2. **Local rehab cost research** (new draft: `/home/box/shared/skills-proposed/local-rehab-cost-research.md`) — The bot already produced the 24 Nov 2026 Indy component study. This is the refresh method, including the comparison to internal Big-5 defaults.

Broker outreach and reply-watching for Tal's late-November trip were real but temporary (meetings 30 Nov–2 Dec, Tal returns 3 Dec). That work should not become a standing market-research skill; if outbound calling or list work becomes regular, it belongs with a dedicated acquisitions or off-market bot.

### Deal Inbox
No skill recommended. `/home/box/shared/agent-rules/deal-inbox.md` already is the recipe for the daily 08:00 scan, buy-box screening, site entry, handoff to Deal Analysis, and draft-only wholesaler replies. A new skill would duplicate that file. Counteroffer numbers should come from Deal Analysis (`offer-and-mao-calculation`), and the weekly pipeline recap belongs to Grok Bot.

### Content Insights
No skill recommended. The description already states the content-to-action brief, and as of 29 Nov 2026 it also states the skill-hunter process (review agents, recommend at most three, draft only to `skills-proposed`, never install). A skill would restate that role.

## Better suited to a new dedicated bot

These should not be assigned as standing skills to the current ten agents. Three are still drafts from 20 Nov 2026 (owner decision still pending); one is already in the library but has no natural current owner.

| Skill | Status | Why not a current agent | Suggested long-term owner |
|---|---|---|---|
| Contractor vetting and rehab scope | Draft: `/home/box/shared/skills-proposed/contractor-vetting-and-rehab-scope.md` | No current bot vets contractors, compares bids, or runs draws. Deal Analysis only applies a bid to MAO; Contract Desk may review an agreement later. | New **Rehab Desk** bot |
| Off-market lead generation | Draft: `/home/box/shared/skills-proposed/off-market-lead-generation.md` | No current bot pulls lists, skip-traces, or runs direct-to-seller outreach. Deal Inbox already processes inbound wholesaler email. Owner has not yet decided scope, runner or budget. | New **Off-Market Desk** bot |
| Seller and wholesaler call scripts | Draft: `/home/box/shared/skills-proposed/seller-and-wholesaler-call-scripts.md` | Scripts are for Tal and the partners on calls or in-market meetings. Secretary could prep a packet for a scheduled meeting, but that has not been a recurring bot task. | New **Acquisitions Desk** bot if outbound calling becomes regular; until then, a human packet on request |
| Property manager vetting and oversight | Already in the library: `property-manager-vetting-and-oversight` | The company self-manages rentals today. No agent is finding, interviewing or monitoring a PM. | New PM-oversight bot when hiring starts; until then, Grok Bot can load the library skill only if the owner begins that work |

## New drafts written this pass

- `/home/box/shared/skills-proposed/market-zip-screening.md`
- `/home/box/shared/skills-proposed/local-rehab-cost-research.md`
- `/home/box/shared/skills-proposed/eve-campaign-reply-processing.md`
- `/home/box/shared/skills-proposed/zip-intel-research.md`

The seven earlier drafts were left unchanged. The four that already correspond to library skills were reused, not rewritten.

## What was not done

- No changes under `/home/box/agent-data/workflows/`
- No changes to any agent, profile or rules file
- No one was contacted

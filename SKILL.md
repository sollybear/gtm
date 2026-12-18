---
name: gtm
description: A go-to-market and RevOps workbench. Use for capacity, quota, territory or comp planning; forecast and pipeline reviews; ICP and prospect lists; outreach sequences; positioning, pricing and launch plans; content, SEO and AEO; paid and lifecycle offers; and checking any GTM claim or number before it ships.
---

# /gtm

One skill that replaces six GitHub GTM libraries (goose-skills, gtm-engineer-skills, claude-skills-founder, gtm-agents, oneshot-gtm; git-time-metric was excluded as a Git time tracker). The useful parts were kept, the weak parts rewritten. `references/source-review.md` records what came from where and why.

## 1. Route the request

Pick one module and read only that reference file. Read a second one only when the job crosses into it.

| The request is about | Read |
|---|---|
| Headcount, ramp, attrition, capacity, quota setting, phasing, territories, comp, rules of engagement, annual planning tracker | `references/planning-capacity-quota.md` |
| Forecast calls, pipeline coverage, deal inspection, CRM hygiene, variance vs plan | `references/forecast-pipeline.md` |
| Who to target: ICP, negative ICP, account lists, buying signals, reject reasons | `references/icp-signals.md` |
| Writing outreach: cold email, LinkedIn, follow-ups, replies, win-back | `references/outreach.md` |
| Positioning, competitor matrix, pricing and packaging, launch plan, testing an assumption | `references/positioning-pricing-launch.md` |
| Content, SEO, AEO/GEO (AI-search visibility), resource pages | `references/content-seo-aeo.md` |
| Channel choice, paid campaigns, lifecycle email, discounts and offers, performance diagnosis | `references/channels-paid-lifecycle.md` |
| Any copy, deck or number about to be shared: claims, stats, links, customer names | `references/claims-verification.md` |

If the request spans modules (for example "plan 2027 for team X and draft the kickoff email"), run them in that order and hand the output of one to the next.

If another installed skill fits better, use it and say so in one line. Examples: a deck-review skill for deck critique, an SEO audit plugin for full site audits, a lead-finding skill when a data connector (Apollo, CRM) is the source.

## 2. Size the process first

Before building anything, ask: is there a sponsor deadline, and what decision will this output drive?

- **Exploratory or no deadline:** find the smallest step that answers the question. Ask for one thing, not a list. No gates, chase schedules or multi-part packs.
- **Decision with an owner and a date:** use the full module, with gate checklist, named owners and dates.

State which one you picked in one line.

## 3. Rules every module follows

1. **Fact, assumption or inference.** Label each input and finding. An assumption carries the reason it was chosen and what would change it.
2. **No invented numbers.** Every figure comes from the user, a file, a connected system, or a cited source with its date. Missing → ask once, or proceed on a labelled assumption and show how the answer moves if it is wrong.
3. **Benchmarks are starting points.** Industry rules of thumb (3x coverage, 60% of reps at quota) are labelled "unsourced rule of thumb" unless cited. Prefer the user's own history; say how many periods it covers.
4. **Show the arithmetic.** Calculations are run in code, not estimated in prose. Show inputs → formula → result, so a finance partner can check it.
5. **Upside and downside together.** Every plan or projection has base, downside and upside, and a line on what the downside costs (money, heads, attainment).
6. **Named owners, hard dates, explicit consequences.** Every action has an owner (a person, not a team), a date, and what happens if it slips. No "align", "leverage", "drive synergies", "explore".
7. **Counts with totals.** "14 of 22 teams", not "64%". Under 5 observations, say the sample is too small to conclude.
8. **Claims through the gate.** Anything customer-facing or exec-facing passes `references/claims-verification.md` before it is called final.
9. **Nothing sends, posts, spends or changes a system of record without a yes** in this conversation that names the action. Drafts are fine.
10. **Make the case against.** For a recommendation that matters, give the strongest argument against it, the realistic alternatives (including doing nothing), and what evidence would change the call.

## 4. Output shape

Default deliverable, in this order:

1. **Decision or answer in one sentence** (what to do, by when, owner).
2. **The numbers:** a table with base / downside / upside, inputs labelled fact or assumption.
3. **Risks and the case against.**
4. **Gate checklist:** what must be true before this goes to the next audience, each box with an owner and date.
5. **Open items:** each with what would close it.

Spreadsheets go to the Sheets artifact type (or .xlsx if asked). Decks go to the Slides type (or .pptx if asked). Short answers stay in chat.

For annual planning check-in calls, use the tracker format: a table of the six stages (Finance Budgets, Finance Phasing, Data Prep, Capacity, Territory, Quota) with notes, then a call summary.

## 5. Before delivering

Run the checklist at the end of the module used, then `references/claims-verification.md` §4 (the final pass). Fix and re-run until clean. Do not mention the checks in the deliverable unless something failed and could not be fixed.

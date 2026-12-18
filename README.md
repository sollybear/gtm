# Revenue Forge

**The `/gtm` skill for Claude: a go-to-market and RevOps workbench.**

One skill that consolidates and rewrites the useful parts of five open-source GTM skill libraries into a single workbench for revenue operations, sales planning and go-to-market work.

## What it covers

| Module | Use it for |
|---|---|
| Planning: capacity, quota, territory, comp | Headcount and ramp models, quota setting and phasing, territory balance, comp plan checks |
| Forecast and pipeline | Coverage derived from your own win rates, forecast categories, deal inspection, CRM hygiene, variance vs plan |
| ICP and signals | Fit definitions, negative ICP, account scoring, a library of buying signals, reject reasons |
| Outreach | Cold and follow-up sequences, LinkedIn, reply handling, win-back, UK/EU/US compliance notes |
| Positioning, pricing, launch | Competitor matrix, pricing and packaging, B2B launch plans, an evidence ledger for testing assumptions |
| Content, SEO, AEO | Demand research, page frameworks, AI-search readiness checks |
| Channels, paid, lifecycle | Channel decisions, test design, discount and offer math, performance diagnosis |
| Claims and verification | Checking every claim, number, link and customer name before anything ships |

Every module follows the same rules:
- Label each input as fact or assumption.
- Run the arithmetic in code.
- Show base, downside and upside.
- Name an owner and a date for each action.
- Never send, post or spend without an explicit yes.

## Install

**Claude Code:** copy the repo folder into `~/.claude/skills/gtm/`. Or clone the repo and symlink it:

```
git clone https://github.com/sollybear/revenue-forge.git
ln -s "$PWD/revenue-forge" ~/.claude/skills/gtm
```

**Claude apps (where skill upload is available):** zip the folder with `SKILL.md` at the top level and upload it as a skill.

Then ask Claude something like "/gtm build a 2027 capacity plan for a 30-rep team with a £16M target".

## Layout

```
SKILL.md                      router, shared rules, output shape
references/
  planning-capacity-quota.md  capacity math with a worked example, quota, territory, comp
  forecast-pipeline.md
  icp-signals.md
  outreach.md
  positioning-pricing-launch.md
  content-seo-aeo.md
  channels-paid-lifecycle.md
  claims-verification.md
  source-review.md            what was taken from each source repo, and the weaknesses fixed
  source-inventory.csv        every file reviewed in the source repos (945)
```

## Sources and credit

This skill was built by reviewing the following repositories and rewriting their methods. No source files are copied verbatim. See `NOTICE` and `references/source-review.md`.

- [gooseworks-ai/goose-skills](https://github.com/gooseworks-ai/goose-skills) (MIT)
- [onvoyage-ai/gtm-engineer-skills](https://github.com/onvoyage-ai/gtm-engineer-skills) (MIT)
- [emotixco/claude-skills-founder](https://github.com/emotixco/claude-skills-founder) (MIT)
- [gtmagents/gtm-agents](https://github.com/gtmagents/gtm-agents) (Apache-2.0)
- [oneshot-agent/oneshot-gtm](https://github.com/oneshot-agent/oneshot-gtm) (MIT)

## Disclaimer

The compliance notes in the outreach module are a summary, not legal advice. Comp guidance is design support, not HR, tax or legal advice.

## Licence

MIT. See `LICENSE`.

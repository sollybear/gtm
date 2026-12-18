# Source review: the six repos behind /gtm

Cloned and read on 18 Dec 2026. The full file list (945 files with paths and sizes) is in `source-inventory.csv`.

| Repo | Last commit | Files read | What it is |
|---|---|---|---|
| gooseworks-ai/goose-skills | 2026-11-16 | 185 SKILL.md (marketing 86, video 63, shared 26, entry 6, plus others) | Marketing and ad-creative playbooks tied to the GooseWorks MCP |
| onvoyage-ai/gtm-engineer-skills | 2026-10-11 | 12 SKILL.md | SEO and AEO/GEO content workflows |
| emotixco/claude-skills-founder | 2026-12-17 | 15 SKILL.md | Startup founder skills: validation, pricing, GTM, fundraising |
| gtmagents/gtm-agents | 2026-04-03 | 244 skills, 204 agents, 204 commands across 67 plugins | Broad GTM agent catalogue for Claude Code |
| oneshot-agent/oneshot-gtm | 2026-12-17 | 81 play/finder files, 104 prompts | Outbound agent app (TypeScript, Bun) with paid per-call actions |
| git-time-metric/gtm | 2019-08-02 | none | Git time tracker. Not GTM; excluded |

## Weaknesses and what /gtm does instead

**goose-skills**
- Needs a GooseWorks account and credits for most skills. → Removed. The methods run on the user's own data and tools.
- Very long, with internal jargon (atoms, markers, brain paths); claims-gate alone is 15 KB. → Cut to the decision rules (`claims-verification.md`).
- Built for D2C and paid social (63 video-ad skills, Meta-specific tooling). → Kept only channel-agnostic methods: channel decision, offer math, diagnosis, outreach rules.
- Strengths kept: the claims gate, spend gate, honest review, outreach QA, negative ICP and exclusions.

**gtm-engineer-skills (onvoyage)**
- Covers only SEO/AEO, which dedicated SEO audit plugins already cover. → Condensed to planning and writing; full audits route to such a plugin.
- 2,500-word minimum page length rewards padding. → Dropped; length follows the question.
- 50/50 composite score and A–F grade use arbitrary weights. → Replaced with pass/fail checks plus evidence.
- Strict CSV outputs for its own pipeline, plus Node scripts. → Dropped.
- Strengths kept: audit-content link and stat verification, page-type frameworks, AI-prompt research.

**claude-skills-founder**
- Scoped to pre-$10K-MRR startups with $0–500 budgets and Product Hunt/HN launches. → Widened to B2B launches inside a larger company and side businesses.
- Tied to Claude Code file paths (`founder/*.md`). → Removed.
- Its own evals show it adds little on strong models. → Kept the reasoning rules, not the scaffolding.
- Strengths kept: the evidence ledger (pass/fail marks set before results), "every recommendation has a because", sourced competitor prices.

**gtm-agents**
- Skills are about 1.3 KB outlines with no formulas, and the promised "calculators" don't exist. → Wrote the actual capacity, quota, coverage, accuracy and variance math, with a worked example.
- Benchmarks asserted without sources (4x coverage, 90% accuracy). → Derived from the user's own history, or labelled as rules of thumb.
- 50 files point to a missing `puerto/README.md`; the capacity agent runs on Haiku; no commit since April 2026 and 98 open issues. → Not used as a dependency.
- Strengths kept: forecast tiers and inspection questions, the CRM hygiene idea, the planning-domain map.

**oneshot-gtm**
- An app, not skills: needs Bun and an LLM key, and bills per call through the OneShot SDK. Telemetry is on by default. → Took the ideas only.
- Founder-to-founder tone and US-centric channels. → Rewritten for an enterprise sender, with UK/EU rules.
- Strengths kept: the signal library (hiring, job change, funding, stack, public request, gone quiet), the reject-reason categories, the ban on invented artifacts in emails, the reply categories.

## Gaps none of the six covered (added)

- The annual planning chain with stage exit gates, matching a six-stage planning tracker.
- Hire start-date sensitivity and the downside-math sentence.
- Over-assignment derived from historical attainment.
- Process sizing (exploratory vs owned decision) before any build.
- Two enterprise rules: healthcare outcome claims are treated as regulated, and ROE is checked before contacting existing customers.

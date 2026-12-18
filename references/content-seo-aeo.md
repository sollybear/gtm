# Content, SEO and AEO/GEO

From onvoyage gtm-engineer-skills (research-brand, research-keywords, geo-content-research, write-seo-geo-content, audit-content, audit-website-aeo, build-backlinks) and goose `make-content`, `improve-search-visibility`. For a full technical audit or implementation, use a dedicated SEO audit skill or plugin if one is installed. This module covers planning and writing.

## 1. Research (in this order)

1. **Brand facts:** what it sells, who to, pricing, proof, and voice. Take them from the site first, then third-party descriptions. Prefer how others describe it over its own marketing copy.
2. **Demand:** questions buyers ask, in their own words. Sources: search data the user has (Search Console), communities (Reddit, LinkedIn comments), sales call notes, support tickets. Each question gets a source.
3. **AI-answer prompts:** the questions people put to ChatGPT, Claude or Perplexity about the category, grouped by type (definition, comparison, how-to, best-for, cost, alternatives, troubleshooting, trust). Note which sources the answers cite today.
4. **Map each question to one page.** One canonical page per intent; flag cannibalisation.

## 2. Page frameworks

| Page type | Must contain |
|---|---|
| Definition / learn | 40–60 word direct answer up top; then context, examples, related terms |
| Comparison | Criteria table with sourced values and dates; fair statement of where each option wins; who should pick which |
| How-to / guide | Outcome first; numbered steps; pitfalls; worked example |
| Use case | The situation, the before, the approach, the measurable after (approved proof only) |
| FAQ / trust | Real questions from the demand list; short answers; links to the full page |

For writing, start each section with the answer in plain words, put numbers in tables, and use one idea per paragraph. Statistics need a source and a date. Use named entities consistently.

**Length follows the job.** The source's 2,500-word minimum is dropped: it rewards padding. Write as long as the question needs, and cut anything a reader would skip.

**Thought-leadership posts** (LinkedIn, Substack): one teachable point, one concrete example from real work (anonymised), and one question to the reader. Follow any series format the user has set.

## 3. AEO/GEO checks (lightweight)

- Is the page crawlable without JavaScript, and are AI crawlers allowed in robots.txt?
- Is there a title, a meta description, a single H1, and structured data that matches the visible content?
- Does each key question have a direct, quotable answer near the top?
- Is the entity (brand, product, author) described the same way across the site and its profiles?
- Are external facts cited with links that resolve?

Report as pass/fail with the evidence for each. Don't produce a composite score: the source's 50/50 weighting and A–F grades were arbitrary.

## 4. Checklist before delivering

- [ ] Every demand question has a source.
- [ ] One page per intent; cannibalisation is flagged.
- [ ] Every statistic and link has gone through `claims-verification.md` §2.
- [ ] No ranking, citation or traffic is promised.

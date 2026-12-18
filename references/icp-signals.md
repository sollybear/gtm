# ICP, account lists and buying signals

From goose `research-audience-fit-definition` (ICP definition, negative ICP, exclusions), oneshot-gtm finders, plays and reject-reason prompt (signals and fit categories), and gtm-agents prospecting/intent plugins (thin). Vendor coupling (GooseWorks credits, OneShot billing) has been removed. Data comes from the user, connectors (CRM, Apollo) or the web.

## 1. Fit definition

Fill every line and mark it **sourced** (with link or file) or **assumed** (with why). Never leave a line blank to ask about: assume, label, and let the user correct it.

| Part | Example of a filled line |
|---|---|
| Motion | New logo, expansion, partner, renewal |
| List unit | Account, buying group, location, partner |
| Firmographics | Industry, size band, region, ownership |
| Technographics / install base | Products owned or not owned (white space) |
| Trigger window | Signals that make now the right time, with a max age |
| Buyer roles | Economic buyer, champion, user, blocker, with title synonyms by company size |
| Negative ICP | From closed-lost and "not a fit" notes: who to skip and why |
| Exclusions | Current customers, open deals, do-not-contact, competitors, own domain (match on root domain) |
| Account value tiers | V1/V2/V3 rule from pricing, seats or locations |

Once the user corrects the definition, never widen or narrow it again without saying so.

## 2. Signal library (why now)

Each signal needs a source URL and a date, and goes stale after its max age.

| Signal | Use when | Max age | Angle |
|---|---|---|---|
| Hiring for the function | A job ad shows work your product does or speeds up | 45 days | The new hire's first months |
| Job change of a buyer | Known buyer moves to a fit account | 90 days | Their new remit |
| Funding or M&A | The round or deal changes priorities | 90 days | The stated use of funds, never the amount as an opener |
| Competitor or stack change | Evidence they use or are leaving a rival | 60 days | Switching cost honestly stated |
| Contract or renewal window | Known renewal date | 120 days before | Options before the date |
| Public request | They ask in a community or forum for a recommendation | 14 days | Answer the question first |
| Event or speaking | They spoke or posted about the problem | 30 days | Quote their exact point |
| Usage or white space (own data) | Owns A, peers like them also own B | Current | Peer-group gap |
| Public procurement notice | Tender or sources-sought | Until deadline | Fit to the stated requirement |
| Gone quiet | Past deal or customer silent beyond their normal rhythm | Their rhythm × 2 | Acknowledge the gap, no pitch |

For existing customers, the peer-group white-space model comes first: segment by products owned, use case, size and growth, and flag accounts missing what most of their peers have. Own data beats bought intent data.

## 3. Scoring

Score each account on fit (0–3), signal strength and recency (0–3), and value tier (V1–V3). Write the weights down. Show the top N with one line of reasons each, citing the fact behind it.

## 4. Reject reasons

When an account or person doesn't fit, give one sentence of at most 25 words naming the concrete mismatch, citing the fact behind it, plus one category:
- `wrong_audience`: wrong stage, industry, size, or they sell the same thing.
- `wrong_person`: the account fits but this person is not the buyer.
- `bad_timing`, `already_contacted`, `draft_problem`, `other`: only when the user or the record says so.

Where the signal came from (an event, a list) is provenance, never a fit reason. If nothing argues against fit, say so. Never invent a mismatch.

## 5. Checklist before delivering

- [ ] Every definition line is marked sourced or assumed.
- [ ] Exclusions are applied by root domain; counts are removed.
- [ ] Every signal has a URL and a date, within its max age.
- [ ] Scores have written weights; reasons cite facts.
- [ ] No contact data is scraped beyond what the user's connected tools or public business sources provide.

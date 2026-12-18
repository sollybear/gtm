# Channels, paid campaigns, lifecycle and offers

From goose `plan-campaign-channel-decision`, `plan-campaign-budget-and-tests`, `email-lifecycle-offer-math`, `analyze-performance-diagnose`, `spend-gate`; gtm-agents `paid-media` and `growth-experiments` (thin); and the founder `go-to-market` channel ranking. The GooseWorks credit and Meta tooling has been removed. The method is kept.

## 1. Channel decision

For each candidate channel, mark it **Run, Test, Later or No**, with:
- The deciding reason, backed by a fact about the buyer or the business ("our buyers are hospital pharmacy directors; they meet at X, not on Instagram").
- The evidence, and how sure you are, in words.
- Hours per week it needs, and from whom.
- What would change the decision.

Do one or two channels properly. A call based only on judgment becomes a Test, not a Run. Novelty is never a reason. If total hours exceed what's available, cut a channel and say which. Spending nothing on paid is a valid answer; show the numbers.

## 2. Test design

Each test has: a hypothesis; one variable; a primary metric; the pass and fail marks set before launch; the minimum sample or spend to read it, with the arithmetic; the duration; and a stop rule. Read the result only once the minimum is reached.

## 3. Offer math (discounts, free shipping, referral rewards)

```
contribution_per_order = AOV × margin%
discount_cost          = AOV × discount%
share_of_margin_used   = discount_cost ÷ contribution_per_order
break_even_lift        = discount% ÷ (margin% − discount%)   # extra orders needed to keep total contribution flat
```

- Free shipping: cost = average shipping cost × the share of orders that newly qualify.
- Check leakage: shared vs unique codes, stacking, and whether full-price buyers would see it.
- Recommend the cheapest offer that does the job, or a non-discount value, in two plain sentences.
- Margin unknown → show the cost per order in money, say "margin unknown", and don't call it affordable.

## 4. Performance diagnosis

1. **Plumbing first:** look for tracking breaks (zero conversions on days with spend, ROAS spikes with flat orders, missing UTM traffic). Mark the affected numbers as suspect.
2. **For each material move:** check the change log, noise, mix shift and denominator changes. Then name the cause, with one piece of evidence per cause and a confidence in words. List the causes you ruled out.
3. **Page/message match** for the top winners and losers: product, promise, offer, price.

## 5. Spend and change gate

No spend, launch, budget change or campaign edit without a yes in this conversation that names the action and the amount. Show any quote exactly as given. Scheduled or automated runs start paused.

## 6. Checklist before delivering

- [ ] Each channel row has a fact-based reason and an hours figure.
- [ ] Each test has marks and a minimum sample set before launch.
- [ ] Offer math shows its inputs, or "margin unknown".
- [ ] Diagnosis checks plumbing before causes.

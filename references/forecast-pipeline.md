# Forecast and pipeline

Built from gtm-agents `sales-pipeline/forecast-discipline` (the one substantive skill there), `revenue-forecasting-pipeline` and `revenue-analytics`. The fixed guardrails they asserted (4x coverage, 90% accuracy, 10% slip) are now derived from the user's own data.

## 1. Coverage: derive it, don't assume it

```
required_coverage = 1 ÷ win_rate_of_open_pipeline_in_the_window
```

Measure the win rate by value, by segment, for deals open at the same point in past quarters (for example, pipeline open on week 3 that closed won by quarter end). A 25% value win rate means 4x coverage; 40% means 2.5x. Report:

- Coverage now vs required, for each segment.
- Gap in money: `remaining_target − pipeline × win_rate`.
- Downside: the win rate of the worst of the last 4 quarters.

Only fall back to "3x new logo / 2x expansion" if there's no history, and label it as an unsourced rule of thumb.

## 2. Forecast categories and exit criteria

Write these down once, per org:

| Category | Must be true (evidence in CRM) |
|---|---|
| Commit | Economic buyer confirmed; paper process known with dates; mutual close plan; no open blocker |
| Best case | Champion confirmed; a dated next step; budget identified |
| Pipeline | Qualified need; a dated next step |
| Omitted | Anything without a dated next step |

A deal with no evidence for its category is moved down before the call, not argued about during it.

## 3. Inspection questions (every commit and best-case deal)

1. What changed since the last call? (champion, scope, procurement, competition)
2. What is the next step, its date, and its owner on both sides?
3. What negative signal exists? (budget freeze, legal, product gap, silence over 14 days)
4. If it slips, what replaces it this period?
5. What would make you move it down today?

## 4. Accuracy and slippage

```
forecast_accuracy = 1 − |forecast_at_week_N − actual| ÷ actual
slip_rate         = value of commit deals pushed out of the period ÷ commit value at week N
```

Track both by manager, at the same week each quarter. Set thresholds from the trailing 4-quarter median minus one spread. Any commit change over 5% week-on-week needs a written reason (kept from the source; a sensible default).

## 5. CRM hygiene (run before any forecast)

Count records and report each as "N of M":
- Open deals with a close date in the past.
- Open deals with no next step, or a next step over 30 days old.
- Stage age above twice the median for that stage.
- Missing amount, owner or segment.
- Duplicate accounts or opportunities.

Name the owner of each fix and the date it is due. The forecast is labelled provisional while hygiene failures exceed an agreed share.

## 6. Variance vs plan

Break the gap to plan into its parts, each with the arithmetic:
- **Volume:** fewer deals created.
- **Conversion:** lower win rate.
- **Size:** smaller average deal.
- **Timing:** slipped, not lost.
- **Mix:** segment or product shift.

Rule out noise and denominator changes before naming a cause. Give one piece of evidence per cause, and a confidence in words. List the causes you ruled out. (The diagnosis discipline comes from goose `analyze-performance-diagnose`.)

## 7. Checklist before delivering

- [ ] Coverage is derived from the win rate, or labelled as a rule of thumb.
- [ ] Category exit criteria are applied before the call.
- [ ] Accuracy and slip use the same week-N each quarter.
- [ ] Hygiene counts are given as "N of M", with owners.
- [ ] Variance decomposition sums to the total gap.

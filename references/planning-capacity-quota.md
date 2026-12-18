# Planning: capacity, quota, territory, comp

Replaces gtm-agents `sales-operations` (capacity-modeling, quota-health, territory-optimization, comp-mechanics, roe-governance). Those were 30-line outlines with no formulas. This file has the method.

## 0. The planning chain

Annual planning runs in this order. Each stage has an exit gate, and a stage does not start until the one before it has passed.

| Stage | Output | Exit gate |
|---|---|---|
| Finance Budgets | Bookings/billings target by segment, agreed with Finance | Target signed by Finance owner, with date |
| Finance Phasing | Target split by month or quarter | Phasing method documented; sums to annual target |
| Data Prep | Clean account, rep, ownership and history tables | Row counts reconciled to CRM; exceptions logged |
| Capacity | Heads, ramp, attrition, productivity → capacity vs target | Gap stated in base and downside; hiring decision owned |
| Territory | Account-to-rep assignment | Balance within agreed band; ROE published |
| Quota | Rep quotas that sum to target × over-assignment | Fairness checks pass; Finance and sales leader sign off |

Ask which stage the user is at. Never build quota on a capacity model that hasn't passed its gate.

## 1. Capacity model

Model by month, by role and segment. Fact inputs first; anything missing becomes a labelled assumption.

**Inputs**
- Heads at start, by role and tenure month (ramped vs in-ramp).
- Ramped productivity: median bookings per fully ramped rep over the last 2+ years (state the years). Use the median, not the mean: a few outliers inflate the mean.
- Ramp curve: share of ramped productivity by tenure month. Derive it from the history of past hires. If there is no history, label it as an assumption.
- Attrition: annual rate (voluntary plus involuntary), from the last 2 years.
- Backfill lag: months from a leaver's exit to the replacement's start.
- Planned hires: count and start month.

**Formula, per month m**

```
effective_FTE(m) = Σ over reps of [ ramp(tenure_m) × P(still employed at m) ]
                 + Σ backfills [ ramp(tenure since backfill start) ]
                 + Σ new hires [ ramp(tenure since start) ]
P(still employed at m) = (1 − annual_attrition/12)^m
capacity(m)       = effective_FTE(m) × ramped_productivity / 12
annual_capacity   = Σ capacity(m)
gap               = target − annual_capacity
```

Run it in code (Python or the sheet's formulas), never in your head.

**Scenarios.** At minimum:
- **Downside:** attrition at the worst of the last 3 years, productivity at the 25th percentile of the yearly medians (or −10% if there are under 3 years), hires starting 2 months late.
- **Base:** history as it is.
- **Upside:** attrition at the best year, productivity +10%, hires on time.

Show the gap in each, and how many hires close the downside gap and by when they must start.

**Worked example (illustrative, numbers invented for the method)**
- Target £16.0M. 24 ramped reps, 4 reps in tenure month 5. Ramped productivity £600K a year. Ramp 0/0/25/25/50/50/75/75/100% by tenure month. Attrition 15%. Backfill lag 3 months.
- Base capacity £15.39M, so the gap is £0.61M.
- 4 hires starting in month 1 → £16.79M (covers). The same 4 starting in month 4 → £16.19M (only just covers). So start date matters as much as headcount.
- Downside (25% attrition, £540K productivity): £13.24M, a gap of £2.76M. Even 6 hires in month 1 only reach £15.13M.
- **Downside math line:** "If attrition runs at 25%, we miss by £0.87M even with 6 month-1 hires. Decide now whether to hold a hiring reserve or accept the risk."

**The hire-count trap.** Hires add almost nothing in their first quarter. For any hire plan, state what share of the gap each hire covers in-year, given its start month.

## 2. Quota

**Set the total.** Sum of rep quotas = target × over-assignment.
- Derive over-assignment from history: over-assignment ≈ 1 ÷ expected aggregate attainment. For example, if the org has delivered 88% of summed quota on average, 16.0 ÷ 0.88 = £18.18M of quota for a £16M target.
- Show the downside: if attainment falls 5 points below history, what comes in versus target?
- Over-assignment above about 1.2 is an unsourced rule-of-thumb warning sign. It usually means the capacity gap is being hidden in quotas. Say so.

**Allocate.** Allocate by territory potential, not by last year's bookings plus a percentage. Use a weighted blend (for example 60% potential, 40% history) with the weights written down. Ramping reps get quota × ramp(tenure).

**Phasing.** Phase by the 3-year average share of bookings per month or quarter, excluding named anomalies (a one-off mega-deal, an M&A quarter). Phasing must match Finance's phasing; flag any quarter that differs by more than 5 points of share.

**Fairness checks** (quota health):
- Distribution of attainment last year: share of reps at or above 100%, the median, and the spread (P25 to P75). "Roughly 55 to 70% of reps at quota" is a common unsourced rule of thumb. Compare against the org's own trend instead.
- Gini of attainment. A rising Gini with flat totals means quota or territory is mis-set, not that performance is bad.
- Correlation of quota to territory potential: weak correlation means quota ignores potential.
- Quota change vs territory change per rep: a big quota increase with an unchanged territory needs a written reason.
- Normalise ramping reps before any comparison.

## 3. Territory

1. **Account potential score:** a written formula (for example white space × propensity × size), with inputs and weights listed. Use first-party data before vendor scores.
2. **Balance:** per-rep potential ÷ team median. Agree a band (±10 to 15% is an unsourced starting point) and list every rep outside it with a reason.
3. **Continuity:** count account moves. More moves means more lost relationships. Report "moved N of M accounts, covering £X of current ARR" for each scenario.
4. **Workload:** accounts per rep and travel or time zones, where it matters.
5. **Rules of engagement:** ownership, splits, new-logo vs expansion, partner conflicts, house accounts, effective dates, and the exception path (who decides, within what time, using what data). Keep it short enough that a rep can recall it.

Score 2 to 3 carve-up scenarios against potential balance, continuity and workload in one table, and recommend one with its trade-off.

## 4. Comp mechanics

- **Plan components:** target incentive and pay mix, measures (at most 3), crediting rules, thresholds, accelerators and decelerators, caps, clawbacks, SPIF policy.
- **Cost check:** model payout at P25, P50 and P75 attainment, plus the case where every rep hits upside. Report cost of sales (payout ÷ bookings) in each.
- **Behaviour check:** for each measure, what is the cheapest way to game it, and what stops that?
- **Governance:** approver per element, exception log, plan documents signed before the period starts.

This is design support, not legal or tax advice. Plan documents go to HR and Legal.

## 5. Checklist before delivering

- [ ] Every input is labelled fact or assumption, with source and years.
- [ ] Arithmetic ran in code; totals tie to the target; phasing sums to 100%.
- [ ] Base, downside and upside are shown, with the downside-math sentence.
- [ ] Hire start dates are modelled, not only the head count.
- [ ] Over-assignment is derived from history, with the downside if attainment drops.
- [ ] Fairness checks are run; outliers are listed with reasons.
- [ ] Every action has an owner, a date, and the consequence of slipping.

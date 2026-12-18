# Claims and verification gate

From goose `claims-gate` (15 KB, rebuilt here without the GooseWorks marker and brain mechanics), goose `honest-review`, and onvoyage `audit-content` (link and stat verification). Run it on anything customer-facing or exec-facing before calling it final.

## 1. Classify every claim-like line

- **Plain fact:** product name, what it does, listed features, a current price confirmed in this job. Usable.
- **Puffery:** a feel word that promises no outcome. Usable, but keep it rare.
- **Claim:** anything a test could prove false: a result, a number, a comparison, "fastest", a customer name or logo, a testimonial, an award, "used by X". Needs approval and proof.
- **Regulated:** health, clinical, financial, environmental, anything about children. Use verbatim approved wording only. In healthcare content, treat clinical outcome claims as regulated.

Implied claims count too (a "clinically proven" badge, a before/after, a named logo).

## 2. Verify

For each claim, statistic, link or attribution:
- **Link:** fetch it. Record PASS (resolves and supports the line), BROKEN, MISMATCH (resolves, doesn't support the line) or UNVERIFIABLE (paywall or login).
- **Statistic with a named source but no link:** search for the original. If it can't be found, mark it UNSOURCED.
- **Fabrication patterns:** suspiciously precise round numbers, a famous source with no findable original, a stat cited only by vendors, a year that doesn't match.
- **Internal numbers** (bookings, win rates, pipeline): tie them back to the file or system they came from, and the date it was pulled.
- **Customer names, logos, case results:** usable only with confirmation that the customer agreed to be named. A website or search hit alone is not enough.

## 3. Act

- **Keep:** approved or verified, within scope, with its qualifier.
- **Rewrite:** to a plain fact or a weaker true statement. Never strengthen.
- **Cut:** list it as `line → where → why → what proof or sign-off would restore it`.

When the job needs lines that nobody has approved, put at most 4 load-bearing lines to the approver in one question: the exact wording, the type, the proof on file, and a recommendation. A bare "ok" to a list is not approval. Say once that this is not legal advice.

## 4. Final pass (every deliverable)

- [ ] No number without a source or a "fact/assumption" label.
- [ ] No customer, logo or result without confirmation.
- [ ] Every link resolves and supports its line.
- [ ] Generated images or charts were checked by eye, or labelled "for your review".
- [ ] Downside stated wherever an upside is projected.
- [ ] Owners and dates on every action.
- [ ] Banned vague words removed: align, leverage, synergy, robust, seamless, unlock, empower, journey, landscape, explore.

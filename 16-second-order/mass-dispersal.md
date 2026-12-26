# Mass Dispersal: When the Wealthy Share It Out Among Their Own Circle

**Executive summary.** The design taxes receiving, never giving, so a fortune spread at up to £500,000 per person among enough recipients is never taxed; if the wealthy do this within their own social circle, the fund receives only what that circle cannot absorb. Modelled on the repository's own figures, absorbing everything would take a circle of roughly 11–21% of each generation today and 40–57% at the mid-2040s peak, each member ending with exactly the threshold, and in that case the fund, and so the universal endowment, receives nothing.

## Key findings

- **The circle that could absorb everything is wide.** About 11–21% of each generation on today's flows, 40–57% at the mid-2040s peak, 12–29% in the long run. Without dispersal only 1–4% of people would be above the threshold today.
- **The fund receives the overflow, so its income depends on how far the money travels.** If sharing stays within the top 10% of each generation, the fund still receives most of what the standard arithmetic expects. If it reaches the top 20%, receipts at launch fall to nothing; at the peak they fall to nothing if it reaches the top half.
- **A launch-period buffer delays overflow.** At commencement every living adult has an unused allowance. Older members of a circle can absorb roughly 6–18 years of a top-5% circle's excess, or 12–55 years of a top-10% circle's, before it has to spill.
- **The threshold level is the lever.** It is the one design choice that keeps "no tax on giving" intact and still sets how wide the absorbing circle must be. At £250,000 the circle would have to be 42–45% of each generation today and the whole population at the peak; at £1m, 4–7% today.
- **A fixed endowment cannot be funded from the cap on this behaviour.** The author has therefore kept £500,000 and £50,000 and funded the endowment from general taxation; private sharing raises the taxpayer's bill, to about £40bn a year in the worst case ([`../02-proposal/arithmetic.md`](../02-proposal/arithmetic.md) §7.3).
- **Round-tripping fails.** Money passed back to the giver's heirs lands on the heirs' ledgers ([`../02-proposal/avoidance.md`](../02-proposal/avoidance.md) §1).
- **Every number here is modelled, not measured.** No dataset records how widely people would share under a per-recipient lifetime limit.

## 1. The behaviour

The design taxes what one person receives over a lifetime, not what one person gives. A giver therefore pays nothing however much they give, provided no single recipient ends above the threshold. [`../02-proposal/thresholds.md`](../02-proposal/thresholds.md) §7 presents this as intended: "wide distribution is rewarded; concentration is taxed away."

The hypothesis examined here is the author's: that many of the very rich would rather choose several hundred or several thousand recipients they know (employees, friends, extended family, a home town) than let the excess pass to a fund that pays strangers. It competes with three other uses of the same money that the repository already models: a controlled charitable foundation, lifetime spending, and attempted escape abroad. Which of these dominates is not known. The foundation keeps the family's name and a degree of control, which personal gifts do not; personal gifts buy gratitude and loyalty, which a foundation does not.

## 2. The model

**The rule it rests on.** Each person can receive £500,000 over a lifetime. Every pound transferred lands on someone's ledger and uses up a pound of that person's allowance. New allowance appears only as new people reach adulthood. In a steady state, therefore, a year's transfers must fit inside the allowances of roughly one year-group, or overflow to the fund.

**Baseline: who would receive what with no sharing.** One year-group is ranked by lifetime receipts. The shape is a lognormal body fitted to the Institute for Fiscal Studies' projections for people born in the 1980s (median about £136,000, 90th percentile about £495,000) [5], with a Pareto tail for the top 1%, scaled so the average equals total transfers divided by the number of people. Two versions bracket the uncertainty about the top:

| | Version A (concentrated) | Version B (less concentrated) |
|---|---|---|
| Top 1% of recipients' share of all transfers | 35% | 17% |
| Top 10% share | 56% | 44% |
| Above-threshold amount, today | £31–33bn | £14–16bn |
| Above-threshold amount, mid-2040s peak | £85–92bn | £56–67bn |

Version A reproduces the £31–42bn and £70–92bn gross ranges used in [`../02-proposal/arithmetic.md`](../02-proposal/arithmetic.md) §2.1 and is treated as the main case. Version B is closer to survey measures of wealth concentration: the Office for National Statistics puts the top 1% of households at 10% of household wealth [6], and Advani, Bangham and Leslie show the survey misses about £800bn held at the very top [7]. If B is nearer the truth, the repository's existing gross figures are too high.

**Sharing.** People above the threshold give their excess to the next people down the ranking who still have room, which is what giving within one's own circle amounts to: friends, colleagues and relatives of the wealthy are mostly themselves well-off. Research on tens of millions of friendships in the United States finds exactly this sorting, with cross-class friendship limited both by who people meet and by whom they befriend among those they meet [8]. No UK measure of gifting networks was found.

Inputs: transfers of £104bn a year today and £230bn at the mid-2040s peak; year-groups of 700,000–890,000 today and 735,000 later ([`../02-proposal/arithmetic.md`](../02-proposal/arithmetic.md) §1); the threshold wage-indexed to about £620,000 in today's prices by the mid-2040s (1% real wage growth, illustrative); long-run transfers at 50% or 75% of the peak (judgement, as in `arithmetic.md` §7.2).

## 3. How big is the circle that absorbs everything?

If sharing continues down the ranking until nothing is left over, everyone inside the circle ends with exactly the threshold, everyone outside keeps their own smaller inheritance, and the fund receives nothing.

| | Above the threshold with no sharing | Circle needed to absorb it all (A) | (B) | What the first person outside the circle inherits anyway |
|---|---|---|---|---|
| Today | 1–4% of each generation | 15–21% | 11–16% | about £150,000–230,000 |
| Mid-2040s peak, threshold wage-indexed (about £620,000) | 7–10% | 43% | 40% | about £160,000–225,000 |
| Mid-2040s peak, threshold flat in real terms | 10–15% | 57% | 55% | about £110,000–150,000 |
| Long run, transfers at 50% of peak | 1–3% | 16% | 12% | about £180,000–280,000 |
| Long run, transfers at 75% of peak | 4–6% | 29% | 25% | about £180,000–260,000 |

For comparison, a group that held *all* inherited wealth at the threshold, leaving everyone else with nothing at all, could be no smaller than total transfers ÷ (people × threshold): 23–30% of each generation today and about 50% at the peak. Nothing in the design lets inherited wealth be held by fewer people than that.

So the worst case for the fund is not a narrow elite keeping everything. It is a broad top sixth to top half of each generation capped at the same figure, a middle keeping its own inheritances, and a fund with no income.

## 4. What the fund receives if the circle stops somewhere

Circles are not unlimited. If sharing reaches only as far as the top slice shown, the remainder overflows. Amounts are per 25-year-old, after charity, spending and flight take their usual shares of whatever is not shared privately (the central composition in `arithmetic.md` §2.3 with the dispersal share removed: 47% reaching the fund at launch, 60% at maturity). Version A, with version B in brackets.

| Sharing reaches the top… | Today | Mid-2040s peak | Long run (50% of peak) | Long run (75% of peak) |
|---|---|---|---|---|
| 1% (almost no sharing) | £19,000 (£9,000) | £69,000 (£46,000) | £29,000 (£13,000) | £47,000 (£27,000) |
| 5% | £17,000 (£8,000) | £69,000 (£46,000) | £25,000 (£12,000) | £47,000 (£27,000) |
| 10% | £11,000 (£3,000) | £68,000 (£46,000) | £15,000 (£4,000) | £42,000 (£25,000) |
| 20% | £0 | £54,000 (£38,000) | £0 | £22,000 (£10,000) |
| 30% | £0 | £33,000 (£22,000) | £0 | £0 |
| 50% | £0 | £0 | £0 | £0 |

Three readings. On today's flows the fund is fragile: sharing that reaches the top fifth removes its income altogether. At the mid-2040s peak it is robust: so much is being transferred that even the top fifth cannot hold it. In the long run it is fragile again. If only three-quarters of those above the threshold share, at least a quarter of the no-sharing amount survives in every cell.

**The launch buffer.** The steady-state table assumes allowances are used by each generation in turn. At commencement, every living adult's ledger is empty, including people who inherited before the scheme began. If the wealthy also give to peers of their own age, those 25 older year-groups add allowance of about £500bn for a top-5% circle and £1,000bn for a top-10% circle. That is 6–18 years of a top-5% circle's excess and 12–55 years of a top-10% circle's, on version A, the lower figure at peak flows and the higher at today's. Money given to an older friend returns to the flow when that friend dies and needs allowance again, so the delay is shorter than these figures; they are upper bounds. If people give only to the next generation, there is no buffer.

## 5. The lever that keeps the promise: the threshold

A lower allowance for gifts from outside the family (for example £500,000 from family, £200,000 from anyone else) was considered and rejected: the limit is per recipient, so a giver simply needs more recipients, and it invites disputes over who counts as family. The level of the single threshold does the same job without breaking it.

| Threshold | Circle needed to absorb everything, today | At the mid-2040s peak | Per 25-year-old at the peak if sharing reaches the top 20% |
|---|---|---|---|
| £250,000 | 42–45% | The whole population; some overflow is unavoidable | £78,000–92,000 |
| **£500,000** | **13–17%** | **40–43%** | **£38,000–54,000** |
| £750,000 | 6–10% | 20–24% | £1,000–17,000 |
| £1,000,000 | 4–7% | 12–16% | £0 |

(Today's column uses a year-group of 800,000. Peak thresholds are wage-indexed. Ranges are versions B to A.)

A lower threshold forces private sharing to travel further down the distribution before it can escape the fund, and it makes the fund's income more certain. The cost is the one set out in [`../02-proposal/thresholds.md`](../02-proposal/thresholds.md) §2: £250,000 bites into ordinary family homes in the South East. Two other levers fit the promise. Indexing the threshold to wages only, not to the higher of wages and house prices, stops allowance growing faster than the base. And setting the endowment each year from what the fund actually received makes it impossible to promise more than the overflow delivers.

## 6. Is it a success or a failure?

**For the policy's first aim, a success.** A sixth of a generation capped at £500,000 each, in place of a hundredth holding most of it, is the dispersal the design exists to produce ([`../02-proposal/revenue-model.md`](../02-proposal/revenue-model.md) §8). No dynasty forms, and no tax is collected, in the same way a speed camera that issues no tickets has worked.

**For the universal endowment, a loss.** The fund pays every 25-year-old the same amount regardless of whom they know. Dispersed money goes to people selected by the giver. A society in which large fortunes are dispersed privately is more equal than today's and less equal than one in which they pass through the fund.

**A new risk: patronage.** Half a million pounds is a life-changing gift. A person able to make two thousand of them holds a form of social and political power that a tax bill would have ended: over employees, over a constituency, over anyone hoping to be chosen. Conditional gifts ("stay with the firm", "vote for the scheme's repeal") would in substance be payments for services or settlements with strings, and the existing rules treat them as such: payment for work is income, taxed as income; a gift with a binding condition about its onward use is a settlement, looked through under [`../02-proposal/avoidance.md`](../02-proposal/avoidance.md) §3A. Unconditional generosity that merely produces loyalty is lawful and cannot be policed. It should be watched as an outcome alongside the new elites of [dynasties-and-power.md](dynasties-and-power.md).

## 7. Safeguards already in the design

- **Round-tripping fails by construction.** If a recipient passes the money on to the giver's children, that is a receipt on the children's ledgers and is taxed above their thresholds. Every gift counts against the person who ends up with it ([`../02-proposal/avoidance.md`](../02-proposal/avoidance.md) §1).
- **Nominee holding is a trust.** A recipient who holds the money for the benefit of an heir is a bare trustee; the look-through in [`../02-proposal/avoidance.md`](../02-proposal/avoidance.md) §2 charges the heir.
- **Binding side-arrangements are settlements.** The recharacterisation rule written for spousal transfers in [`../02-proposal/avoidance.md`](../02-proposal/avoidance.md) §3A applies equally to any recipient bound to pass wealth to named persons.
- **Fragmenting a controlled asset among relatives** to create both allowances and valuation discounts meets the related-recipient aggregation rule in [`../07-implementation/valuation.md`](../07-implementation/valuation.md).
- **Each use is real and final.** As [`../07-implementation/hard-cases.md`](../07-implementation/hard-cases.md) §8 puts it, spreading wealth across recipients "works exactly once per genuine recipient".

What no rule can catch is an unenforceable understanding: a recipient who is trusted, not obliged, to look after the giver's family. The money is then genuinely the recipient's, and the giver's family has no claim on it.

## 8. What evidence exists

- **People do shape transfers around thresholds, modestly.** German administrative data show bunching of both gifts and inheritances at the kinks of the tax schedule, with will-planning by testators the main channel, but short-run elasticities below 0.1 [1]. An earlier study on German data found planning for gifts and none for inheritances [2]. Both are at rates far below 100%; [`../04-case-against/model-risk.md`](../04-case-against/model-risk.md) §1 applies.
- **Large voluntary gifts to non-family happen.** When the family-owned manufacturer Fibrebond was sold for $1.7bn in 2025, its chief executive required that 15% of the proceeds, about $240m, go to the firm's 540 employees, roughly $443,000 each, paid over five years [3].
- **Pledged giving has mostly gone to controlled vehicles, and slowly.** An Institute for Policy Studies review of the Giving Pledge after fifteen years found the 32 original US signatories who remain billionaires had become 283% wealthier since signing, and that most pledged money had gone to the signatories' own foundations; the Giving Pledge disputes the method [4]. This suggests the foundation, not personal gifts, is the default route for very large fortunes today, when neither is taxed.
- **Not found.** No study measures dispersal across unrelated recipients under a per-recipient lifetime threshold. Ireland's Capital Acquisitions Tax, with far lower thresholds for non-relatives, is the nearest live regime and remains the natural experiment named in [`../02-proposal/arithmetic.md`](../02-proposal/arithmetic.md) §5. Reports that Japanese families have used adult adoption to add statutory heirs and enlarge the inheritance-tax exemption could not be confirmed to citation standard in this pass (unverified).

## 9. Verdict

Sharing within a circle is lawful, partly intended, and consistent with the promise that nothing is taxed twice. It caps the top of the distribution whether or not any tax is collected. What it removes is the cap's revenue: on today's flows and in the long run, sharing that reaches the top fifth of each generation leaves the cap raising nothing. A lower threshold or an endowment sized to the overflow would each have answered that; the author has instead kept £500,000 and £50,000 and funded the endowment from general taxation, so private sharing costs the taxpayer, not the 25-year-old. The cost, up to about £40bn a year, is set out in [`../02-proposal/arithmetic.md`](../02-proposal/arithmetic.md) §7.3.

## Sources

1. [Glogowsky, U. — "Behavioral Responses to Inheritance and Gift Taxation: Evidence from Germany," CESifo Working Paper 8628 (2020)](https://cesifo.org/en/publikationen/2020/working-paper/behavioral-responses-inheritance-and-gift-taxation-evidence); published in [*Journal of Public Economics* 193 (2021)](https://ideas.repec.org/a/eee/pubeco/v193y2021ics0047272720301730.html) — bunching at schedule kinks; net-of-tax elasticities below 0.1.
2. [Sommer, E. — "Wealth Transfers and Tax Planning: Evidence for the German Bequest Tax," IZA Discussion Paper 11120 (2017)](https://docs.iza.org/dp11120.pdf) — tax planning visible for gifts, no bunching for inheritances.
3. [Fortune — "Fibrebond CEO Graham Walker leaves $443,000 to each employee" (30 December 2025)](https://fortune.com/2025/12/30/fibrebond-ceo-graham-walker-leaves-443000-to-each-employee-240-million), reporting the *Wall Street Journal*; corroborated by [KUTV — "Factory boss gives workers $240 million in bonuses after $1.7B sale of family company"](https://kutv.com/news/nation-world/graham-walker-fibrebond-eaton-boss-gifts-workers-240-million-in-bonuses-after-17-billion-sale-of-family-company-cincinnati-manufacturing-blue-collar-workhorse-society-business-owners-shifts-stock-ownership-campus-non-negotiable-requirement-retirement).
4. [Institute for Policy Studies — "The Giving Pledge at 15" (July 2025)](https://ips-dc.org/release-giving-pledge-at-15/); reported with the Giving Pledge's response in [Fortune (7 August 2025)](https://fortune.com/2025/08/07/bill-gates-warren-buffett-billionaire-giving-pledge-report-wealth-inequality/).
5. [Institute for Fiscal Studies — Bourquin, Joyce and Sturrock, *Inheritances and inequality over the life cycle* (2021)](https://ifs.org.uk/publications/inheritances-and-inequality-over-life-cycle-what-will-they-mean-younger-generations) — projected lifetime inheritances for the 1980s-born; percentiles as used in [`../02-proposal/thresholds.md`](../02-proposal/thresholds.md).
6. [Office for National Statistics — Breakdown of aggregate total wealth by percentiles and components, 2020 to 2022 (FOI-2025-3228)](https://www.ons.gov.uk/aboutus/transparencyandgovernance/freedomofinformationfoi/breakdownofaggregatetotalwealthbypercentilesandcomponents2020to2022) — wealthiest 1% of households hold 10% of household wealth; underlying [bulletin](https://www.ons.gov.uk/peoplepopulationandcommunity/personalandhouseholdfinances/incomeandwealth/bulletins/totalwealthingreatbritain/april2020tomarch2022).
7. [Advani, A., Bangham, G. and Leslie, J. — "The UK's wealth distribution and characteristics of high-wealth households," *Fiscal Studies* 42(3–4), 2021](https://researchonline.lse.ac.uk/id/eprint/112698); [Resolution Foundation version](https://www.resolutionfoundation.org/app/uploads/2020/12/The-UKs-wealth-distribution.pdf) — about £800bn of top-end wealth missing from the survey.
8. [Chetty, R. et al. — "Social capital II: determinants of economic connectedness," *Nature* 608 (2022)](https://link.springer.com/article/10.1038/s41586-022-04997-3); [NBER Working Paper 30314](https://www.nber.org/papers/w30314) — exposure and friending bias each explain about half of the shortfall in cross-class friendship (United States).

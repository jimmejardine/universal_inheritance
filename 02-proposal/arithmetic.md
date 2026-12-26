# The Balance Sheet: What the Endowment Costs and How Much the Cap Pays Towards It

**Executive summary.** The £50,000 endowment is a fixed entitlement paid from general taxation, costing about £40bn a year; receipts from the 100% rate above £500,000 are paid into the National Endowment Fund and reduce what the Treasury has to add. Do those receipts cover the cost? Not at launch, plausibly at maturity: on today's ~£104bn/yr transfer flow the tax nets an illustrative £10–25bn/yr (central ~£13–15bn, pessimistic tail below £10bn) against an endowment cost of £35–45bn/yr, while on the mid-2040s flow (>£230bn/yr) central scenarios reach ~£30–40bn — roughly covering the (smaller-cohort, wage-indexed) cost — and optimistic scenarios ~£60bn with clear surplus. This file is the single owner of the scheme's quantitative logic: every other file's revenue and cost figures reconcile to the tables below, and **every modelled number is illustrative pending the micro-simulation specified in §5**.

## The fund in five numbers

The short answer, before the working. All figures are illustrative, UK, today's prices, and derived from the tables below.

| Question | Answer |
|---|---|
| What does £50,000 for every 25-year-old cost? | **£35–45bn a year** (700,000–890,000 recipients, depending on eligibility rules): about 3% of public sector receipts, about 1.3% of national income |
| Who pays for it? | **General taxation.** The amount is fixed in law. Receipts from the cap go into the fund first; the Treasury adds the rest each year |
| What does the cap bring in? | Central: **£11–15bn a year on today's flows, £30–40bn at the mid-2040s peak**. Pessimistic: £3–8bn, then £10–15bn. Optimistic: £20–25bn, then £55–60bn (§3). Less, possibly nothing, if the wealthy share their excess privately |
| What is left for general taxation? | **£25–40bn a year at launch; £0–18bn at the mid-2040s peak if private sharing stays within the top fifth of each generation; the full cost in the worst case** (table below) |
| Does the cap ever cover the whole cost? | Only around the mid-2040s peak, and only if private sharing stays narrow. Not at launch, and not shown after the first generation (§7) |

**Receipts-backed amount per person** (net receipts ÷ people turning 25):

| Scenario | At launch (700,000–890,000 recipients) | Mid-2040s peak (710,000–760,000 recipients) |
|---|---|---|
| Pessimistic | £3,000–11,000 | £13,000–21,000 |
| **Central** | **£12,000–21,000** | **£40,000–56,000** |
| Optimistic | £22,000–36,000 | £72,000–85,000 |

The mid-2040s cohort is taken as 15–20% smaller than today's 890,000, following §1 (unverified, a §5 input). Because the endowment is wage-indexed, the £50,000 target is itself higher in today's prices by then: about £60,000 if real wages grow 1% a year (illustrative).

**What general taxation has to add each year** (cost of the endowment minus what the cap pays in), by how far down the distribution the wealthy share their excess privately ([`../16-second-order/mass-dispersal.md`](../16-second-order/mass-dispersal.md)):

| Private sharing reaches the top… | At launch (cost about £40bn) | Mid-2040s peak (cost about £46bn) | Long run (cost about £46bn) |
|---|---|---|---|
| No sharing | £25–33bn | £0–12bn | £11–36bn |
| 10% of each generation | £31–37bn | £0–12bn | £15–43bn |
| 20% | £40bn | £6–18bn | £30–46bn |
| 30% | £40bn | £21–30bn | £46bn |
| 50% or more (worst case) | £40bn | £46bn | £46bn |

Today's prices. Launch uses 800,000 recipients. Later columns use 735,000 recipients and an endowment wage-indexed to about £62,000 in today's prices (1% real wage growth, illustrative); national income grows with wages, so the share of national income is roughly unchanged. Ranges span the two concentration assumptions in [`../16-second-order/mass-dispersal.md`](../16-second-order/mass-dispersal.md) §2 and, for the long run, transfers at 50–75% of the peak.

**The worst case in context.** £40bn a year is about 3% of public sector receipts (£1,316bn in 2025–26) and about 1.3% of national income [15]. It is roughly what 5p on the basic rate of income tax raises (1p is worth about £7.9bn in 2026–27 [16]), or about £1,400 a year per household (derived from [15]). The repository does not choose which tax pays; these are sizes, not proposals. Each comparator rests on one official source and has not been cross-checked against a second.

**Two things the annual crossover hides.** First, reaching annual balance is not the same as repaying the bridge. On the central case mature receipts are "roughly at par" with cost (§3), which leaves little or nothing to retire a peak borrowing of £75–125bn (§4); only the optimistic case repays it. Second, the crossover is reached at the top of a one-off demographic and pre-scheme wealth peak. §7 sets out what follows it and costs three alternative rules for setting the amount.

## Key findings

- The verified anchors: UK private wealth ~£13.6tn (stock) [3]; annual inheritance flow ≈£98bn (FYE 2020, 2021/22 prices) plus ≈£6bn/yr lifetime gifts ≈ **£104bn/yr** [1][2]; projected ~2.4× by the mid-2040s — **over £230bn/yr** [1]; ~890,000 residents aged 25 [5].
- Gross above-threshold flow (the 30–40% share inference, §1 note on softness): **~£31–42bn/yr today; ~£70–92bn/yr by the mid-2040s** (illustrative).
- Every above-threshold pound goes to exactly one destination — dispersal, charity, consumption, avoidance, or Treasury — so attrition channels are **composition shares that must sum to 100%**, not independent deductions. Earlier per-channel percentages elsewhere in the repo double-counted when read additively.
- Net receipts (illustrative): **launch decade ~£10–25bn/yr central-to-optimistic (pessimistic ~£3–8bn); mid-2040s maturity ~£25–60bn/yr (central ~£30–40bn, pessimistic ~£10–15bn)**. This supersedes the £40–70bn figure formerly carried in [endowment.md](endowment.md) §7, which mixed decades and omitted attrition.
- Verdict against the £35–45bn/yr cost: **the tax does not fully fund the endowment at launch under any scenario; central scenarios plausibly fund it at maturity (roughly at par to modest surplus), optimistic scenarios fund it with room; the crossover is ~15–20 years after Phase 3 launch** — which is exactly the length of the designed bridge ([`../15-transition/revenue-bridge.md`](../15-transition/revenue-bridge.md)).
- The single largest genuine uncertainty is **dispersal elasticity** — how aggressively estates split across recipients to stay under £500k each. It is also the intended behaviour: high dispersal means fiscal shortfall *and* structural success ([revenue-model.md](revenue-model.md) §8).
- Spousal transfers are untaxed between partners but an aggregate **deferral, not shrinkage** — now by construction: relieved corpus carries a deferred-charge tag ([carveouts.md](carveouts.md) §1) and re-enters the taxable flow at **exit from the marriage chain** (the survivor's death, or later if the survivor remarries — the tag rides along, so remarriage stretches timing without eroding the base). Likewise the 30-year business/farm instalments smooth receipts without reducing them (and add interest at gilts + 1%).

## 1. The stock and the flows: verified anchors

| Quantity | Value | Source / status |
|---|---|---|
| UK private household wealth (stock) | ~£13.6tn | ONS Wealth and Assets Survey, April 2020–March 2022 [3] — context only; the tax base is the flow, <1% of the stock per year |
| Annual inheritance flow (bequests) | ≈£98bn | Reported to HMRC, FYE 2020, in 2021/22 prices (Demos analysis) [1] |
| Annual lifetime gifts | ≈£6bn | Resolution Foundation estimate [2]; adopted here. The IFS puts gifts at ~20% of the inheritance flow (~£20bn) [7] — treated as upside to the base, not the planning figure |
| **Total transfer flow, today** | **≈£104bn/yr** | Sum of the two rows above |
| Projected flow, mid-2040s | **>£230bn/yr** (~2.4× the 2021 level, peaking ~2046) | Resolution Foundation projection via Demos [1] |
| Share of flow above £500k per recipient | **~30–40%** | Inference from IFS distributional work [4], as characterised in [thresholds.md](thresholds.md) §4/§6. **Soft:** no published series measures cumulative lifetime receipts per recipient; this is an order-of-magnitude reading of the shape of the wealth distribution, not a statistic. The micro-simulation (§5) exists to replace it |
| Residents aged 25 | 892,223 (mid-2024) | ONS mid-year estimates [5] |
| **Endowment cost, today** | **£35–45bn/yr** | ~890k × £50k ≈ £45bn; residence-eligibility rules ([endowment-delivery.md](endowment-delivery.md) §5) trim toward the ~700k UK-born cohort ≈ £35bn |
| Endowment cost, mid-2040s | ~£35–50bn/yr (illustrative) | The cohort turning 25 in the mid-2040s was born ~2020, when UK births were materially below today's cohort size (plausibly 15–20% smaller — **unverified here**, a §5 input); wage indexation pushes the per-head amount the other way |
| Current IHT take (comparator) | £7.5bn (2023–24), £8.25bn (2024–25) | HMRC receipts [6] |

## 2. The gross-to-net waterfall

### 2.1 Gross above-threshold flow

30–40% of £104bn ≈ **£31–42bn/yr today**; 30–40% of £230bn+ ≈ **£70–92bn/yr by the mid-2040s**. All downstream numbers inherit the §1 softness of the 30–40% share.

### 2.2 The waterfall, with named assumptions

| Step | Effect | Named assumption | Owner |
|---|---|---|---|
| Gross above-threshold flow | £31–42bn today; £70–92bn mid-2040s | 30–40% share (§1) | [thresholds.md](thresholds.md) §4, §6 |
| − Spousal transfers | **Timing shift only** — thins early-decade receipts by the average first-to-second-death gap (longer where the survivor remarries); no reduction of the mature base | Between partners the transfer is untaxed and consumes no threshold, but carries the deferred-charge tag of [carveouts.md](carveouts.md) §1; the wealth is taxed when it exits the marriage chain to a non-spouse, however many remarriages intervene. *Deferral of the generational base, not exemption from it — by construction* | [carveouts.md](carveouts.md) §1 |
| − Charitable redirection | −15% (opt) / −25% (central) / −30% (pess) of gross | Flow-weighted across the whole above-threshold base. Bequest price-elasticity estimates run from ≈−0.7 (Joulfaian) to ≈−2.1 (Bakija–Gale–Slemrod) [8][9]; at a 100% marginal rate the price of giving hits its floor, so the surge is near-certain in direction. [charitable-giving.md](../16-second-order/charitable-giving.md) §2's central 35–50% applies to the *largest* estates' above-threshold value; the flow-weighted average across all above-threshold receipts is taken lower | [`../16-second-order/charitable-giving.md`](../16-second-order/charitable-giving.md) |
| − Dispersal below threshold | −15% (opt) / −25% (central) / −40% (pess) of gross | **The intended behaviour and the biggest, least-evidenced number in the scheme.** A £2m estate split across four recipients pays nothing; at launch every ledger is empty, so dispersal headroom is at its maximum. No literature measures dispersal elasticity under a per-recipient lifetime threshold — Ireland's CAT is the nearest natural experiment (§5) | [thresholds.md](thresholds.md) §7 |
| − Extra lifetime consumption | −5–10% of gross | Late-life spend-down response | [`../16-second-order/savings-consumption.md`](../16-second-order/savings-consumption.md); [`../09-objections/spend-it-all.md`](../09-objections/spend-it-all.md) |
| − Avoidance / flight residual | −5–12% of gross (**tiered** — see the note below §2.3) | Bounded, not assumed away: migration elasticities are lowest at exactly the binding life-stage (late age, settled family, illiquid assets); the high-elasticity populations are young, internationally famous, thinly attached [10]. At the billionaire/£100m tiers elasticity reasoning is replaced by escape-completion scenarios | [avoidance.md](avoidance.md); [`../08-capital-flight/evidence.md`](../08-capital-flight/evidence.md); [`../08-capital-flight/confiscatory-stakes.md`](../08-capital-flight/confiscatory-stakes.md) §3 |
| − Business/farm deferral | **No level effect** — smooths ~10–20% of receipts across 30 years and *adds* interest at gilts + 1% | Payment deferral, not relief ([carveouts.md](carveouts.md) §5–6); depresses early-decade cash receipts, raises later ones | [carveouts.md](carveouts.md) |
| **= Net receipts** | **See §3 scenario table** | Destination shares must sum to 100% (§2.3) | this file |

### 2.3 Destination shares — the composition constraint

Each above-threshold pound ends in exactly one place. The three scenarios (all illustrative):

| Destination of each above-threshold £1 | Optimistic | Central | Pessimistic |
|---|---|---|---|
| Dispersed to more recipients (below threshold) | 15% | 25% | 40% |
| Charitable redirection | 15% | 20% | 30% |
| Extra lifetime consumption | 5% | 10% | 10% |
| Avoidance / flight residual | 5% | 10% | 12% |
| **Treasury (net receipts)** | **60%** | **35%** | **8%** |

Two horizon adjustments, applied in §3: **at launch**, forestalling (pre-commencement transfers) and empty lifetime ledgers depress retention below these steady-state shares; **at maturity**, filled ledgers (each recipient's £500k headroom is consumed once per lifetime, so dispersal gets progressively less effective), the expired forestalling shadow, and deferral-interest income raise central retention by roughly +10 percentage points.

**Under circle-sharing the dispersal share is an output, not an assumption.** The 15/25/40% dispersal rows above are judgement. If the wealthy share among their own circle as a matter of course, dispersal is limited only by how much unused allowance that circle holds, and can approach 100% of the above-threshold flow when the circle is the top fifth of each generation or wider ([`../16-second-order/mass-dispersal.md`](../16-second-order/mass-dispersal.md) §4).

Note the asymmetry stressed in [revenue-model.md](revenue-model.md) §4: dispersal, charity, and consumption convert forgone revenue into policy-consistent outcomes; only the avoidance/flight residual is a genuine loss, and it is the channel attacked structurally rather than assumed away.

**The avoidance/flight residual is now tiered, not flat.** The undifferentiated 5–12% above conceals a composition claim that [`../08-capital-flight/confiscatory-stakes.md`](../08-capital-flight/confiscatory-stakes.md) §3 makes explicit: for the billionaire and £100m tiers, literature elasticities are rejected and the planning assumption is that most families *attempt* structured escape, with 30/50/70% full-completion scenarios; for the £500k–£10m mass of the base — most of the gross — flight is structurally unavailable and a 3–5%-of-gross avoidance residual applies. Tiered sensitivity (illustrative, from that file): 30% top-tier completion leaves this table's central case unchanged; 50% trims mature net receipts by ~£3–6bn/yr; 70% trims them by ~£5–9bn/yr, moving the mature verdict from "roughly at par" to "persistent gap of ~£5–15bn/yr against the mid-cost line". The flat 5–12% row above corresponds roughly to the 30–50% completion band and is retained as the planning range; the tier decomposition itself is a §5 micro-simulation output.

## 3. The verdict: three scenarios × two horizons

All figures illustrative, constant prices, pending §5 micro-simulation.

| Scenario | Net receipts, today's flow (£31–42bn gross) | Net receipts, mid-2040s flow (£70–92bn gross) | Against the cost (£35–45bn now; ~£35–50bn 2040s) |
|---|---|---|---|
| Pessimistic | ~£3–8bn | ~£10–15bn | Never fiscally self-funding; the policy still achieves its structural aim (dispersal *is* the point), but the endowment then needs a permanent co-funding decision |
| **Central** | **~£11–15bn** | **~£30–40bn** | **Not funded at launch (gap ~£20–30bn/yr); plausibly funded at maturity — roughly at par against the low-to-middle of the wage-indexed, smaller-cohort cost, with modest surplus in good years** |
| Optimistic | ~£20–25bn | ~£55–60bn | Not funded at launch (gap ~£10–20bn/yr); funded with clear surplus at maturity |

**Stated plainly: is the endowment adequately funded by the receipts?** *Not at launch on current flows — under any scenario. Plausibly yes at maturity: the central case roughly covers the mature cost and the optimistic case covers it with room. The crossover year — central estimate ~15–20 years after Phase 3 launch, i.e. the mid-2040s flow peak — is precisely the length of the designed bridge: the phased £35k-start escalator, Phase 2 reserve accumulation, and fund borrowing in* [`../15-transition/revenue-bridge.md`](../15-transition/revenue-bridge.md) *are the engineered answer to exactly this gap, not a patch on it. The honest residual uncertainty is dispersal elasticity, which no existing dataset measures.*

Cross-check: [revenue-bridge.md](../15-transition/revenue-bridge.md)'s 20-year cashflow sketch (receipts £20–30bn in years 6–10 rising to £40–55bn in years 16–20) sits in the **central-to-optimistic** band of this table; on the pessimistic composition the bridge is longer and peak borrowing higher.

## 4. The National Endowment Fund balance sheet across the transition

The stock view of the same arithmetic — the fund architecture, borrowing logic, and year-by-year cashflow live in [`../15-transition/revenue-bridge.md`](../15-transition/revenue-bridge.md) and are cross-referenced, not duplicated.

| | Item | Scale (illustrative) | Notes |
|---|---|---|---|
| **Assets** | Legislated receivable stream | PV of §3 receipts path | The fund's core collateral: hypothecated by statute, demographic (not cyclical) fundamentals |
| | Phase 2 accumulated reserve | £40–60bn at Phase 3 launch | Rising-schedule revenue banked for ~5 years before full endowment outlays begin |
| | State preferred-equity stakes (in-kind) | Grows with business/farm deferrals | Non-voting stakes taken in lieu of cash ([mechanism.md](mechanism.md) §4, [carveouts.md](carveouts.md) §5); held to maturity, plus deferral interest at gilts + 1% |
| **Liabilities** | Bridge borrowing | Peak ~£75–125bn cumulative (central; higher on the pessimistic path) | Superseded by the §7.3 decision: the gap is met by an annual Treasury contribution, not fund borrowing. Figures kept as the size of the cumulative gap |
| | Annual endowment obligation | £43–45bn/yr full-rate (wage-indexed) | Or ~£31bn/yr at the £35k-start escalator variant |
| | Commencement taper (one-off) | ~£70–90bn spread over ~4 cohorts | [endowment-delivery.md](endowment-delivery.md) §6 |

The fund's solvency test is intertemporal, not annual: assets (reserve + receivable + stakes) against liabilities (borrowing + obligations) across the whole transition. On central-to-optimistic assumptions the balance sheet closes — borrowing peaks and self-amortises as mature receipts arrive — but only where mature receipts exceed cost; at the central "roughly at par" the debt is serviced, not retired (§7.3); on pessimistic assumptions it does not close without either the escalator staying at a lower amount or the sunset-dated supplements weighed in [revenue-bridge.md](../15-transition/revenue-bridge.md) (option F).

## 5. What would settle it: the micro-simulation

This is the single named research task that every quantitative flag in the repo resolves to — consolidating the "requires micro-simulation" markers in [thresholds.md](thresholds.md) §2–§4/§6, [revenue-model.md](revenue-model.md) §2, [revenue-bridge.md](../15-transition/revenue-bridge.md), [`../16-second-order/macro.md`](../16-second-order/macro.md) §7, and the [README](README.md) "what still needs doing" list.

**Data required:**

1. **HMRC estate data by estate size × beneficiary counts** — the joint distribution of estate value and number/relationship of recipients, to convert estate-level flow into per-recipient receipts.
2. **ONS Wealth and Assets Survey microdata** — the wealth distribution by age and household type, to project the composition of future estates.
3. **Mortality tables (ONS life tables) plus remarriage rates** — to time the flow: who dies when, and the gap between first death and exit from the marriage chain (the first-to-second-death interval, extended by widow(er) remarriage) that sizes the spousal deferral.
4. **Birth-cohort projections** — the denominator: cohort sizes turning 25 each year through the 2050s (sizes the cost line).
5. **Ireland CAT administrative data (if obtainable)** — the only operating per-recipient lifetime-threshold regime; the natural experiment for dispersal elasticity, the parameter nothing else measures.

**Outputs that replace this file's placeholders** (including a second-generation run for §7 and dispersal behaviour by tier): the share of flow above £500k per recipient (replacing the 30–40% inference); dispersal-elasticity bounds; the full receipts path with sensitivity bands; the crossover year; peak bridge borrowing; threshold-variant sensitivities (£250k/£750k/£1m, and the per-rung yields of the declined descending-ratchet variant in [thresholds.md](thresholds.md) §2); and the **tier decomposition of the above-threshold flow** — how much of the gross originates from >£700m, £100m–£700m, £10m–£100m, and sub-£10m estates, with situs-mobility composition per tier — the input that turns the tiered-flight scenarios of [`../08-capital-flight/confiscatory-stakes.md`](../08-capital-flight/confiscatory-stakes.md) §3 from illustration into estimate.

## 6. Honest limits

- **The 30–40% above-threshold share is the load-bearing soft number.** It is an inference from the shape of the wealth distribution, not a published statistic; everything downstream inherits its uncertainty.
- **Dispersal elasticity is unmeasured anywhere.** The pessimistic–optimistic spread (15–40% of gross) is judgement, not evidence.
- **Whether the £98bn flow nets out inter-spousal transfers is unverified.** If it does not, a slice of the gross base is timing-deferred rather than currently available, thinning early receipts further.
- **The gift base may be understated.** The RF £6bn figure is adopted; the IFS ~20%-of-flow estimate would raise the base ~£14bn/yr [7].
- **The 2040s cost line is doubly uncertain**: smaller cohorts cut it, wage indexation raises it, and residence-eligibility rules move it by ±£10bn/yr today.
- **The second generation is unmodelled.** Every scenario above runs on pre-scheme wealth; §7 bounds the long-run base by judgement only.
- **How far private sharing travels is the new load-bearing unknown.** If it reaches the top fifth of each generation the fund receives nothing at launch or in the long run; if it stops at the top tenth, most receipts survive. Whether people give only to the next generation or also to peers decides how long the launch buffer delays overflow. Neither is measured anywhere ([`../16-second-order/mass-dispersal.md`](../16-second-order/mass-dispersal.md)).
- **All scenario compositions are illustrative pending §5.** They are constrained to sum to 100% and calibrated to be consistent with the per-channel evidence cited, but they are planning numbers, not forecasts.

## 7. Long-run sustainability: after the first generation

**The question.** Every receipts figure above is drawn from wealth accumulated before the scheme existed. The mid-2040s flow of over £230bn a year [1] is the post-war generations' wealth passing on, much of it itself built on earlier inheritance. Once the scheme has run for a generation, nobody starts adult life with more than £500,000 of received wealth plus the endowment. The tax base is then only wealth that one person builds within one lifetime, holds to death, and leaves in amounts their recipients cannot absorb under their thresholds. No file in this repository had modelled that base; this section bounds it.

### 7.1 The assumptions that sustainability rests on

1. **Large fortunes keep being built within a single lifetime.** The scheme leaves lifetime accumulation untaxed precisely so that this continues.
2. **A meaningful share of them reaches the fund.** The central composition in §2.3 already has only 35–45% of each above-threshold pound arriving; dispersal, charity, consumption and flight take the rest. Mass dispersal by the largest fortunes ([`../16-second-order/mass-dispersal.md`](../16-second-order/mass-dispersal.md)) lowers it further.
3. **Asset values grow at least as fast as wages.** The base is asset wealth; the endowment is wage-indexed. If wages outgrow asset values the cost outruns the base.
4. **Cohort sizes stay near projections.** Each 100,000 extra recipients costs £5bn a year.
5. **The bridge debt is repaid out of the peak**, not rolled into the lower-receipts decades that follow it.

### 7.2 How much of the base survives: what the evidence does and does not say

- Alvaredo, Garbinti and Piketty estimate that inherited wealth was about 50–60% of aggregate private wealth in Europe (France, the UK, Germany, Sweden) around 2010 and rising, up from 30–40% in 1950–80; the US pattern is similar but less marked and more uncertain [11]. The older Kotlikoff–Summers versus Modigliani dispute spans roughly 20–80% ([`../16-second-order/macro.md`](../16-second-order/macro.md) §1).
- At the very top, most current fortunes are classed as self-made: 71% of the 2025 Forbes 400 by Forbes's own scoring [12]. That scoring is contested (it counts founders who started with substantial family capital), and it describes the United States.
- **No source measures the quantity needed here**: the share of above-threshold *flow* that would still exist if no one had ever received more than £500,000. It is not the same as either figure above. Compounding over a lifetime means an inherited seed accounts for more of a final estate than its face value; in the other direction, removing heirs' capital leaves more room for new builders.

The range used below is therefore judgement, not a finding: the long-run above-threshold base is taken as **30%, 50% or 75% of its mid-2040s level**. A further, separate effect is that the mid-2040s is a demographic peak in deaths as well as in wealth; that decline is not sized here.

| Long-run base as a share of the mid-2040s base | Central net receipts | Receipts-backed amount per person |
|---|---|---|
| 30% (low) | £9–12bn | £12,000–17,000 |
| **50% (middle)** | **£15–20bn** | **£20,000–28,000** |
| 75% (high) | £22–30bn | £30,000–42,000 |

On the optimistic composition (60% of each above-threshold pound reaching the fund) the middle case gives about £36,000–42,000. **On no combination examined here do long-run receipts cover a fixed, wage-indexed £50,000.** That is a statement about this bounded exercise, not a forecast; the micro-simulation in §5 needs a second-generation run to replace it.

### 7.3 Three ways to set the amount

A stylised receipts path is used to compare them: flat at the launch level for five years, rising in a straight line to the mid-2040s peak by year 20, holding for ten years, declining over twenty years to the long-run level, then constant. Cohort 735,000; opening reserve £50bn (§4); fund assets and debt both at a 3% real rate, the expected real return Norway's fiscal rule assumes for its fund [13]. Constant prices relative to wages (assumption 3 holds). This is an illustration of shape, not a projection.

| | (i) Fixed £50,000 with borrowing (current design) | (ii) Dividend rule, £50,000 as target | (iii) Level amount, peak surplus banked |
|---|---|---|---|
| How the amount is set | Promised in advance | Each year: smoothed net receipts ÷ people turning 25 | One fixed amount the whole receipts path can pay for in perpetuity |
| At launch (central) | £50,000 | £12,000–21,000 | About £30,000–37,000 |
| At the mid-2040s peak (central) | £50,000 | £40,000–56,000 | Same |
| Long run (central, middle case) | £50,000 only with permanent co-funding of roughly £17–22bn a year | £20,000–28,000 | Same |
| Borrowing | £75–125bn at peak (§4); in the stylised path it is never repaid, because central receipts never exceed cost | None | Early borrowing of up to about £20–100bn, repaid from the peak, then a standing fund of £50bn or more |
| Pessimistic scenario | Permanent co-funding from the first year | £3,000–11,000, rising to £13,000–21,000 | About £13,000–15,000 |
| Optimistic scenario | Funded with surplus through the peak; long run about par | £22,000–36,000, rising to £72,000–85,000 | About £49,000–60,000 |
| Main weakness | Depends on money the tax may never raise | People born in different years receive very different amounts, and the amount falls after the peak | The amount must be chosen before the long-run base is known; set too high, it becomes option (i) |

Both rule-based options have working precedents. Alaska's Permanent Fund paid dividends for decades by statutory formula (half of 21% of the fund's net income over the preceding five years), and since 2018 draws a set percentage of the fund's five-year average market value [14]. Norway limits spending to the fund's expected real return, estimated at 3% [13].

**Decision (December 2026).** The author has chosen a version of (i): **£500,000 and £50,000 are both kept, and the £50,000 is funded from general taxation.** The fund does not borrow against receipts that may never arrive. Receipts from the cap are paid in and reduce the Treasury's contribution, which is somewhere between nothing at the mid-2040s peak and the full cost (about £40bn a year, 1.3% of national income) if the wealthy share widely. The table in "The fund in five numbers" gives the range.

What this buys: the amount is the same for every year-group, is known in advance, and does not depend on how the wealthy behave. What it costs: the scheme can no longer be described as paid for by large inheritances. In the worst case it is a tax-funded grant with a cap on inherited wealth attached, and it has to win its place in the budget against other uses of £40bn.

**Considered and rejected.**

| Option | What it would have done | Why not |
|---|---|---|
| Dividend rule (ii) | Pay whatever the cap raised | Pays nothing at launch if sharing reaches the top fifth; people born in different years get very different amounts |
| Level amount (iii) | One amount funded from the peak | Has to be set before the long-run base is known; not simulated under private sharing |
| Lower threshold | Force overflow by leaving less room to share | A guaranteed £50,000 needs a threshold near £100,000 today ([thresholds.md](thresholds.md) §6), which reaches most heirs |
| Two-tier allowance (£500,000 from family, less from others) | Limit sharing outside the family | The limit is per recipient, so a giver only needs more recipients; it also invites disputes over who counts as family |
| Tax on the giver | Close the sharing route directly | Breaks "no tax on giving", the answer to "why should I be taxed twice" |

## Sources

1. [Demos — Goss and Glover, *A New Age of Inheritance* (2023)](https://demos.co.uk/research/a-new-age-of-inheritance-what-does-it-mean-for-the-uk/) — inheritances £98bn in FYE 2020 (2021/22 prices); projected to peak around 2046 at ~2.4× the 2021 value, over £230bn/yr.
2. [Leslie, J. and Shah, K. (2022). *Intergenerational rapport fair?* — Resolution Foundation](https://www.resolutionfoundation.org/app/uploads/2022/02/Intergenerational-rapport-fair.pdf) — ≈£6bn/yr lifetime-gift estimate.
3. [ONS — Privately owned wealth in the UK (Wealth and Assets Survey, April 2020 to March 2022)](https://www.ons.gov.uk/aboutus/transparencyandgovernance/privatelyownedwealthintheuk) — household wealth ~£13.6tn.
4. [IFS — Bourquin, Joyce and Sturrock, *Inheritances and inequality over the life cycle* (2021)](https://ifs.org.uk/publications/inheritances-and-inequality-over-life-cycle-what-will-they-mean-younger-generations) — projected lifetime receipt distributions for the 1980s-born.
5. [ONS — Population estimates for the UK, mid-year](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates) — mid-2024: 892,223 residents aged 25.
6. [HMRC — Inheritance Tax liabilities statistics](https://www.gov.uk/government/statistics/inheritance-tax-liabilities-statistics) — receipts £7.50bn (2023–24), £8.25bn (2024–25).
7. [IFS Green Budget 2023 — Advani and Sturrock, "Reforming inheritance tax"](https://ifs.org.uk/publications/reforming-inheritance-tax) — annual gift flow ≈ 20% of the inheritance flow.
8. [Joulfaian, D. — "Estate Taxes and Charitable Bequests by the Wealthy," NBER Working Paper 7663 (2000)](https://www.nber.org/papers/w7663) — bequest price elasticity ≈ −0.7.
9. [Bakija, J., Gale, W. & Slemrod, J. — "Charitable Bequests and Taxes on Inheritance and Estates," NBER Working Paper 9661 (2003)](https://www.nber.org/papers/w9661) — elasticity ≈ −2.1.
10. [Kleven, H., Landais, C., Muñoz, M. & Stantcheva, S. — "Taxation and Migration: Evidence and Policy Implications," *JEP* 34(2), 2020](https://www.aeaweb.org/articles?id=10.1257/jep.34.2.119) — tax-driven mobility concentrated in specific highly mobile groups.
11. [Alvaredo, F., Garbinti, B. and Piketty, T. — "On the Share of Inheritance in Aggregate Wealth: Europe and the USA, 1900–2010" (working paper 2015; *Economica* 84(334), 2017)](https://assets.publishing.service.gov.uk/media/57a0899940f0b652dd0002e8/60957_AlvaredoGarbintiPiketty2015.pdf) — inheritance share 70–80% to 1910, 30–40% in 1950–80, 50–60% around 2010; summarised by [Garbinti for the Banque de France](https://www.banque-france.fr/en/publications-and-statistics/publications/share-inheritance-aggregate-wealth).
12. [Forbes — The Forbes 400 list of wealthiest Americans: facts and figures (2025)](https://www.forbes.com.au/news/billionaires/inside-forbes-ranking-of-the-richest-us-billionaires/) — 71% self-made on Forbes's scoring, up from 67%; see also [Wikipedia, "Forbes 400"](https://en.wikipedia.org/wiki/Forbes_400) for the scoring method and the Institute for Policy Studies' criticism of it.
13. [Norwegian Ministry of Finance — The Norwegian Fiscal Policy Framework](https://www.regjeringen.no/en/topics/the-economy/norwegian-economy/the-norwegian-fiscal-policy-framework/id418083/) — fund spending to follow the expected real return, estimated at 3% (4% before the 2018 budget); confirmed in the [IMF's 2025 Article IV report on Norway](https://meetings.imf.org/-/media/Files/Publications/CR/2025/English/1norea2025002-source-pdf.ashx).
14. [Alaska Permanent Fund Corporation — Fund structure](https://apfc.org/fund-structure/) — percent-of-market-value draw on the average of the first five of the preceding six fiscal years (AS 37.13.140(b), enacted 2018); statutory dividend formula described in [Anchorage Daily News, "Myths, misconceptions and the history of the Alaska PFD formula in state law" (23 October 2019)](https://adn.com/opinions/2019/10/23/myths-misconceptions-and-the-history-of-the-alaska-pfd-formula-in-state-law).
15. [Office for Budget Responsibility — A brief guide to the public finances](https://obr.uk/forecasts-in-depth/brief-guides-and-explainers/public-finances) — public sector receipts of £1,316bn in 2025–26, 41.4% of national income, about £45,000 per household. Forecast edition not confirmed; see the [October 2026 *Economic and fiscal outlook*](https://obr.uk/efo/economic-and-fiscal-outlook-october-2026/) for current figures.
16. [HM Revenue & Customs — Direct effects of illustrative tax changes bulletin (January 2025)](https://www.gov.uk/government/statistics/direct-effects-of-illustrative-tax-changes/direct-effects-of-illustrative-tax-changes-bulletin-january-2025) — a 1p change in the basic rate of income tax: about £7.9bn in 2026–27. Predates the 2025 and 2026 Budgets; the [current edition](https://www.gov.uk/government/statistics/direct-effects-of-illustrative-tax-changes) was not checked.

# Financial Model — Egyptian Real Estate Matching App

> Reference document for business planning. Not for Claude Code.
>
> These are projections, not promises. Every number here rests on assumptions stated explicitly. When reality diverges from the assumptions (and it will), update the model — don't reinterpret the projection.

---

## 1. Working assumptions

All numbers below depend on these. If any assumption breaks, the model breaks. Review quarterly.

| Variable | Value | Notes |
|---|---|---|
| FX rate | 50 EGP/USD | Snapshot; **biggest single risk to the model** |
| LLM blended cost per query | 0.60 EGP ($0.012) | Haiku 4.5 primary (both query understanding + reasoning) + selective Sonnet 4.6 on ~15% of queries; prompt caching enabled. Drops to ~0.10 EGP if DeepSeek V4 or Gemini 2.5 Flash wins the benchmark. |
| Average queries per active paying user | 100/month | ~5 queries × 20 working days |
| Trial → paid conversion rate | 25% | Mid-range for B2B SaaS with 14-day trial |
| Monthly churn rate | 5% | Realistic for early SaaS in price-sensitive market |
| Plan mix (after Month 6) | 80% monthly, 20% annual | Annual reduces Paymob fees, locks revenue |
| Pilot broker terms | 3 months free, then 50% off (149 EGP) for 12 months | First 5 brokers only |
| Subscription price | 299 EGP/month or 2,990 EGP/year | Single tier at MVP |
| Stack | **Lean** — Cloudflare Pages + Fly.io/Hetzner + Supabase + Haiku 4.5 | Per CLAUDE.md Section 6 |

---

## 2. Cost structure

### 2.1 Fixed monthly OPEX (independent of user count, up to ~200 users)

| Item | USD | EGP |
|---|---|---|
| Supabase Pro | $25 | 1,250 |
| Backend hosting (Fly.io free tier OR Hetzner CPX11 VPS) | $0-5 | 0-250 |
| Frontend hosting (Cloudflare Pages free tier, commercial use OK) | $0 | 0 |
| Embedding API (base) | $2 | 100 |
| Vision API (monthly project updates, ~30 brochures re-verified) | $10 | 500 |
| Domain, monitoring (Sentry + PostHog free tiers), misc | $5 | 250 |
| **Total fixed monthly** | **~$42-47** | **~2,100-2,350 EGP** |

Working number: **2,500 EGP/month** (round up for safety). Scales to ~5,000-7,000 EGP/month at 500+ users (Supabase compute upgrade, paid PostHog).

### 2.2 Variable cost per active user

| Item | Per paying user/month | Per trial user (total trial duration) |
|---|---|---|
| LLM API (100 queries × 0.60 EGP) | 60 EGP | ~15 EGP (avg 20-25 queries) |
| SMS OTP (re-auth, occasional) | 5 EGP | 5 EGP (signup) |
| Paymob fee (2.75% + ~3 EGP per charge) | 11 EGP | 0 |
| **Total variable** | **~76 EGP** | **~20 EGP one-time** |

Note: if the benchmark picks a cheaper model than Haiku 4.5 (DeepSeek V4 Flash or Gemini 2.5 Flash), LLM cost per user can drop to **10-15 EGP/month**, taking total variable per paying user to **~30 EGP**. That would lift contribution margin per user from 212 EGP to ~258 EGP.

### 2.3 One-time setup costs

| Item | EGP |
|---|---|
| Initial brochure ingestion (50 projects via vision model) | ~1,000 |
| Initial embeddings | <50 |
| Domain (1 year) | 500 |
| Sole proprietorship registration in Egypt | 1,000-1,500 |
| Paymob KYC | 0 (time only) |
| **Total** | **~3,000 EGP** |

### 2.4 Hidden / non-cash costs

These don't appear in the P&L but matter for business decisions:

- **Sayed's time:** 30-50 hours/week for first 6 months. If foregone consulting income would be ~30,000-50,000 EGP/month, that's the opportunity cost.
- **Customer support time:** scales linearly with user count. Build templated responses early; expect 10-15 hours/week at 100+ users.
- **VAT registration cost:** ~5,000 EGP in accountant fees when crossing 500K EGP/year revenue threshold (mandatory at that point).

---

## 3. Unit economics per paying user

| Line | EGP/month |
|---|---|
| Gross subscription price | 299 |
| – Paymob fee (~3.7%) | -11 |
| **Net revenue** | **288** |
| – LLM cost | -60 |
| – SMS / other | -5 |
| **Contribution margin per user** | **223** |
| **Margin %** | **~75%** |

The margin is now genuinely strong. The constraint shifts almost entirely to fixed OPEX absorption and trial drag — the per-user math is no longer a bottleneck.

### Annual subscriber economics

| Line | EGP/year |
|---|---|
| Gross price | 2,990 |
| – Paymob fee | -85 |
| **Net revenue per year** | **2,905** |
| – LLM (12 × 60) | -720 |
| – SMS / other | -60 |
| **Contribution margin per annual user** | **2,125 EGP/year** (~177/month equivalent) |

Annual users have slightly lower per-month margin but higher LTV and zero churn risk during their year.

---

## 4. Break-even analysis

### 4.1 Monthly operating break-even

**Formula:** `Fixed OPEX ÷ Contribution per paid user = Break-even users`

`2,500 ÷ 223 = ~11 paid users`

Add trial drag (~20-40 trials at any time, ~20 EGP each over their trial cycle = ~400 EGP/month):

**Realistic monthly break-even: ~13-15 paying users.**

If the LLM benchmark selects a cheaper model than Haiku and contribution rises to ~258 EGP/user, monthly break-even drops further to **~10-12 paid users**.

### 4.2 Cumulative break-even (recouping all losses)

Pre-launch + 6 months of ramp-up burn totals ~13,000-14,000 EGP. To pay this back at ~3,000-5,000 EGP/month operating profit (above break-even), you need ~3-4 more months.

**Cumulative break-even: ~40-50 paid users, around Month 10-11 post-launch.**

### 4.3 Sensitivity analysis — break-even shifts with assumptions

How monthly break-even paid users changes with conversion rate and churn (Lean stack, 223 EGP contribution):

| Trial→Paid | Churn 3%/mo | Churn 5%/mo | Churn 8%/mo |
|---|---|---|---|
| 15% | 16 | 18 | 22 |
| 25% (base) | 12 | 14 | 17 |
| 35% | 10 | 12 | 14 |

How cumulative break-even (months post-launch) shifts:

| Trial→Paid | Churn 3%/mo | Churn 5%/mo | Churn 8%/mo |
|---|---|---|---|
| 15% | ~14 mo | ~17 mo | ~22 mo |
| 25% (base) | ~9 mo | ~11 mo | ~14 mo |
| 35% | ~7 mo | ~9 mo | ~11 mo |

**Reading the table:** even the pessimistic corner (15% conversion + 8% churn) reaches cumulative break-even within ~22 months at this stack — meaningfully more forgiving than the original Sonnet/Vercel stack, which could fail to reach cumulative break-even at all in that scenario.

---

## 5. 18-month trajectory — base case

Conservative growth: 5 pilots in Month 3, organic word-of-mouth from there. 25% conversion, 5% churn, pilots convert to 149 EGP at Month 7. Lean stack (Cloudflare + Haiku + Fly.io + Supabase).

| Month | Phase | Paid users (cumulative) | New trials/mo | Monthly P&L (EGP) | Cumulative cash (EGP) |
|---|---|---|---|---|---|
| 1 | Pre-launch build | 0 | 0 | -1,500 | -1,500 |
| 2 | Pre-launch build (+ setup costs) | 0 | 0 | -4,500 | -6,000 |
| 3 | Pilot launch (5 free) | 0 | 0 | -2,825 | -8,825 |
| 4 | Beta open | 3 | 12 | -2,425 | -11,250 |
| 5 | Word of mouth | 7 | 16 | -1,680 | -12,930 |
| 6 | | 12 | 20 | -720 | -13,650 |
| **7** | **Monthly break-even crossed** — pilots convert at 50% off | **18 + 5 discounted** | 25 | **+1,220** | **-12,430** |
| 8 | | 25 | 28 | +2,665 | -9,765 |
| 9 | | 32 | 30 | +4,110 | -5,655 |
| 10 | | 38 | 32 | +5,360 | -295 |
| **11** | **Cumulative break-even crossed** | **44** | 35 | **+6,610** | **+6,315** |
| 12 | End of Year 1 | 52 | 38 | +8,275 | +14,590 |
| 13 | | 62 | 42 | +10,360 | +24,950 |
| 14 | | 72 | 45 | +12,440 | +37,390 |
| 15 | | 83 | 48 | +14,730 | +52,120 |
| 16 | | 94 | 50 | +17,030 | +69,150 |
| 17 | | 105 | 52 | +19,320 | +88,470 |
| 18 | | 116 | 55 | +21,610 | +110,080 |

**Headline numbers (Lean stack, base case):**
- Maximum cash burn: **~13,700 EGP** (Month 6) — down ~64% from original Sonnet/Vercel projection
- Monthly break-even: **Month 7** (~18 paid users) — 3 months earlier than original
- Cumulative break-even: **Month 11** (~44 paid users) — 6 months earlier than original
- Monthly profit at Month 18: **~21,600 EGP** — roughly 50% higher than original

### 5.1 Pessimistic case (15% conversion, 8% churn)

- Maximum cash burn: ~30,000 EGP (Month 14)
- Monthly break-even: **Month 12-14** (~22 paid users)
- Cumulative break-even: **Month 22-24** (still viable — was borderline-impossible on the heavy stack)

### 5.2 Optimistic case (35% conversion, 3% churn, one brokerage signs 20-person team)

- Maximum cash burn: ~9,000 EGP (Month 5)
- Monthly break-even: **Month 5-6**
- Cumulative break-even: **Month 8-9**
- Year-2 trajectory: 500+ users by Month 24, monthly profit 100K+ EGP

---

## 6. Revenue scaling — what the business looks like

| Paid users | Net revenue (EGP/mo) | Fixed | Variable | **Op. profit EGP/mo** | USD equivalent |
|---|---|---|---|---|---|
| 50 | 14,400 | 2,500 | 3,800 | **8,100** | ~$162 |
| 100 | 28,800 | 2,500 | 7,600 | **18,700** | ~$374 |
| 200 | 57,600 | 5,000 | 15,200 | **37,400** | ~$748 |
| 500 | 144,000 | 7,500 | 38,000 | **98,500** | ~$1,970 |
| 1,000 | 288,000 | 12,000 | 76,000 | **200,000** | ~$4,000 |
| 2,000 | 576,000 | 20,000 | 152,000 | **404,000** | ~$8,080 |

**Reading this:** at 100 paid users you're earning serious side income (~$374/mo). 200 is solid solo business income. 500-1,000 supports a small team comfortably. 2,000+ is a substantial business.

Realistic timeline to these levels (base case growth, Lean stack):
- 50 paid: Month 11-12
- 100 paid: Month 15-16
- 200 paid: Month 20-22
- 500 paid: Month 28-32
- 1,000 paid: Month 36-42 (if growth holds and you've crossed PMF)

---

## 7. Risks & mitigation

### 7.1 EGP devaluation — THE biggest risk

~70% of costs are USD-denominated (Anthropic, Supabase, Cloudflare, Fly.io). 100% of revenue is EGP. A 25% EGP drop wipes out roughly half your margin overnight.

**Mitigation:**
- Raise EGP prices in line with major FX moves. A 25% EGP drop justifies a 15-20% price increase. Brokers will accept it because their commissions are tied to inflated property prices (which also rose).
- Don't be sentimental about 299 EGP. If math demands 349, raise it.
- Once profitable, hold 2-3 months of USD costs in a USD-denominated account (Wise card, USD bank account).
- Lock in annual subscriptions where possible — they bake in current FX rates for 12 months.

### 7.2 LLM cost runaway

A power user doing 500+ Sonnet-heavy queries/month could cost more than they pay (200+ EGP cost vs 288 EGP revenue). A single retrieval bug sending 50K tokens per query to Sonnet can burn 10x normal cost overnight.

**Mitigation:**
- **Daily budget alerts** on Anthropic at $50, $100, $200/day.
- **Fair-use cap in subscription terms** — e.g., 500 queries/month included; overages at 0.5 EGP/query. Don't advertise heavily, just have it as protection.
- Aggressive prompt caching.
- Haiku-primary architecture; Sonnet only when needed.
- Monitor average tokens per query in admin dashboard weekly.

### 7.3 Slow conversion

If trial → paid is 10% instead of 25%, monthly break-even slips from ~14 to ~25 paid users, and cumulative break-even from ~11 months to ~18 months. Still recoverable on the Lean stack — the heavy stack used to break here.

**Mitigation:**
- Treat conversion rate as the **#1 metric** post-launch.
- Iterate on the paywall moment, trial UX, and "wow" moments in the first 90 days.
- A/B test pricing (some users see 249, others 299, others 349) once you have 50+ trial users/month.
- Watch the funnel: signups → first query → 10th query → trial-end → paid. Each step's drop-off rate is a separate problem.

### 7.4 Concentration risk

If 2-3 brokerages drive 60% of users, losing one is catastrophic.

**Mitigation:**
- Actively diversify the first 100 users across different brokerages, neighborhoods, broker tenure levels.
- Track user distribution by company in admin. If any single company exceeds 25% of revenue, deliberately recruit from competitors to dilute.

### 7.5 Time cost (you)

This isn't in the P&L but it's the biggest hidden expense. 30-50 hours/week × 6 months at consulting-equivalent rates = 100,000-300,000 EGP of foregone income.

**Mitigation:**
- Be honest with yourself about runway. If you need to keep doing freelance Meta Ads work to fund living, build slower but build sustainably.
- Don't hire help before Month 12. The margins support one person comfortably at 200+ users; adding a second person before then extends break-even by 8-12 months.

### 7.6 Tax & regulatory

- VAT registration mandatory above 500K EGP/year revenue (~140 paying users). Build the trigger into your dashboard.
- Income tax on profits — sole proprietorship rates in Egypt are tiered, but assume ~22.5% effective on net profit.
- Egyptian Personal Data Protection Law: minimum compliance is privacy policy, lawful basis for processing, user data export/delete on request. Don't ignore — fines exist.

### 7.7 Competitor response

Nawy or another well-capitalized player could ship a competing broker tool. If they price below cost as a wedge, your unit economics get squeezed.

**Mitigation:**
- The moat is **data freshness + broker trust**, not technology. Compete on operational excellence (last_verified_at always accurate, feedback loop active, brokers feel heard).
- Don't engage in price wars. Compete on value and stickiness.

---

## 8. Strategic recommendations

### 8.1 Capital requirements

**Minimum runway to give the business a fair shot (Lean stack):**
- Pre-launch + 6 months of ramp burn: ~14,000 EGP
- Buffer for surprises (50%): ~7,000 EGP
- Personal living expenses during build (if no parallel income): variable, budget yours separately
- **Minimum operating capital: 20,000-25,000 EGP**
- **Recommended operating capital: 35,000-50,000 EGP** to handle the pessimistic case without panic decisions

**This is a 50-60% reduction from the original heavy-stack requirement (50,000 minimum, 75,000-100,000 recommended).** The Lean stack is the difference between needing meaningful savings to start and being able to bootstrap from a side income.

If you have less than 15,000 EGP, you still need either: a co-founder funding it together, parallel income to fund living costs, or a faster monetization path (higher price from day one, B2B pilot pre-sold to a brokerage).

### 8.2 Operational discipline

Three rules to enforce on yourself:

1. **Don't over-engineer infrastructure.** Resist upgrading Supabase, hiring help, or buying premium tools until forced. Every premature 1,000 EGP/month commitment delays break-even by ~5 paid users on the Lean stack.
2. **Convert pilots at Month 6, not Month 9.** Free pilots are pure cost. 50% discount (149 EGP) still gives ~73 EGP positive contribution per pilot. Sentimentality about early supporters costs real money.
3. **Watch LLM cost daily, not monthly.** A bug found on Day 3 costs 3 days of overspend. A bug found on Day 30 can be a month of revenue. Set Anthropic budget alerts at $20, $50, $100/day on the Lean stack (lower than the heavy stack because your normal spend is lower — anomalies stand out faster).

### 8.3 FX hedging strategy

- **<25,000 EGP/month revenue:** ignore FX hedging, just monitor the rate.
- **25,000-75,000 EGP/month revenue:** start holding 1 month of USD costs in a USD-denominated account.
- **>75,000 EGP/month revenue:** hold 2-3 months of USD costs in USD. Consider invoicing some clients (e.g., B2B brokerage deals if they materialize) in USD.

### 8.4 Pricing levers — when to raise

You should raise the EGP price when:
- EGP devalues 15%+ against USD since last price adjustment
- Conversion rate stays above 30% for 3+ months (signal: priced too low)
- Churn stays below 3% for 3+ months (signal: high perceived value)
- A new feature ships that materially expands value (e.g., adding GCC-style instalment matching, mortgage calculator integration, B2B brokerage features)

Don't raise prices when:
- Conversion is below 20% (raising price makes it worse)
- Churn is above 7% (price isn't the problem)
- Major competitor just launched at lower price (wait, observe, don't react)

### 8.5 Hiring guidance

| Trigger | Hire |
|---|---|
| 200 paid users + customer support is eating >15 hr/week | Part-time CS rep (~10,000 EGP/month) |
| 350 paid users + data verification is eating >15 hr/week | Part-time data/ops person (~12,000 EGP/month) |
| 500 paid users + sustained 70K+ EGP/month profit | First full-time engineer or marketer |

Do not hire ahead of revenue. Each premature 10,000 EGP/month commitment delays break-even by ~60 paid users.

---

## 9. KPIs to track weekly

Only these matter in the first 18 months. Everything else is noise.

| KPI | Target | Where to find it |
|---|---|---|
| Paid users (cumulative) | Tracking against plan ±20% | `subscriptions WHERE status IN ('active', 'past_due')` |
| Trial → paid conversion (rolling 30 days) | ≥25% | Compare trial signups to paid conversions, 30-day window |
| Monthly churn rate | ≤5% | `cancelled` + `expired` (voluntary lapse) in month ÷ active users at month start |
| Average queries per active user | 80-150 (sweet spot) | `messages WHERE role='assistant'` grouped by broker |
| LLM cost per query (rolling 7 days) | ≤1.20 EGP | Anthropic billing dashboard ÷ query count |
| Days of runway remaining | ≥6 months | Cash on hand ÷ current monthly burn |
| Cancellation reason distribution | No single reason >40% | `subscriptions WHERE cancellation_reason IS NOT NULL` |

Build a one-page admin dashboard surfacing these. Look at it every Monday.

---

## 10. Pricing roadmap

A staged thinking, not a commitment:

| Stage | When | Price | Notes |
|---|---|---|---|
| Launch | Month 3-12 | 299 EGP/month | Find product-market fit, validate conversion |
| Validated | Month 12-18 (if conversion >30%) | 349 EGP/month | Test with new cohort; grandfather existing users |
| Mature | Month 18-24 | 399-499 EGP/month for new users | Existing users on annual lock-in at 349 |
| Tiered | Month 24+ | Basic 349, Pro 599 (with comparisons, lead tracking) | Only after a Pro feature set actually exists |
| B2B layer | Month 18+ | 199 EGP/seat/month × ≥5 seats for brokerages | Different product positioning |

Don't introduce tiers prematurely. One simple plan beats a confused pricing page every time.

---

## 11. Appendix — formulas used

```
Net revenue per paying user (monthly)
  = Gross price − Paymob fee
  = 299 − (299 × 2.75% + 3) 
  = 288 EGP/month

Contribution margin per user
  = Net revenue − LLM cost − SMS cost
  = 288 − 60 − 5
  = 223 EGP/month

Monthly break-even paid users
  = Fixed OPEX ÷ Contribution per user
  = 2,500 ÷ 223
  = ~11 paying users (before trial drag)

Trial cost contribution
  = Active trials × avg queries × LLM cost/query
  = ~30 trials × 20 queries × 0.60 EGP ÷ 14-day cycle (monthly basis)
  ≈ 400 EGP/month additional

Realistic monthly break-even
  = (Fixed OPEX + Trial drag) ÷ Contribution per user
  = (2,500 + 400) ÷ 223
  ≈ 13-15 paid users

LLM cost per query (Haiku-primary blended)
  Query understanding (Haiku 4.5):
    Cached system prompt: 2K tokens × $0.10/MTok = $0.0002
    Fresh input: 500 tokens × $1/MTok = $0.0005
    Output: 200 tokens × $5/MTok = $0.001
    Subtotal: ~$0.0017
    
  Reasoning (85% Haiku, 15% Sonnet escalation):
    Haiku path: 6K input × $1/MTok + 1K output × $5/MTok = $0.011
    Sonnet path: 6K input × $3/MTok + 1K output × $15/MTok = $0.033
    Blended: 0.85 × 0.011 + 0.15 × 0.033 = $0.014
    
  Total per query: ~$0.012 ≈ 0.60 EGP

If LLM benchmark winner is DeepSeek V4 Flash or Gemini 2.5 Flash:
  Per query: ~$0.002 ≈ 0.10 EGP
  Per-user LLM cost: 100 × 0.10 = 10 EGP/month
  Contribution margin per user: 288 − 10 − 5 = 273 EGP
  Monthly break-even: 2,500 ÷ 273 = ~9 paid users
```

---

## Final word

This model is a planning tool, not a prophecy. Reality will diverge — possibly in good ways, probably in bad ways first.

The two numbers that matter most on the Lean stack: **monthly break-even at ~14 paid users**, and **cash burn maxing around 14,000 EGP** in the base case. If you have 25,000 EGP of runway and you can reach 14 paying users in ~7 months, you have a real business. If you can't, the assumptions need revisiting — not the spreadsheet.

Update this document quarterly. Add a section at the bottom each time recording: actual paid users, actual conversion rate, actual churn, actual fixed costs, actual variable costs per user, and the date. After three quarters you'll know how trustworthy these projections were and what to recalibrate.

*Last updated: 17 May 2026 (Lean stack revision)*
